# AGENTS.md — orientation for this repo

VPN deployment stack: **Ansible** renders Jinja templates onto remote hosts and runs a
**docker compose** bundle (sing-box, xray, caddy, hysteria, a Python `cfgapp`, exporters).
This file explains *what is where and how it fits together*. For step-by-step operations see
the runbooks in [`doc/`](doc/).

> ⚠️ The real layout is **flat** — `deploy_vpn.yml` at the root + templates under `vpn/`.
> (Older notes mention `playbooks/`/`roles/` — those do not exist.)

## Repo layout

| Path | What it is |
|---|---|
| `Makefile` | Entry point. `make deploy`, `make install-docker`, `make passwords`, `make cfgapp-dev`, `make render-template-test`. |
| `deploy_vpn.yml` | The **only** deploy playbook. Renders templates → `docker compose build` → `up --force-recreate`. |
| `vpn/*.j2` | Server config **templates** (Jinja2), rendered per host: `sing-box.json.j2`, `xray.json.j2`, `caddy.json.j2`, `docker-compose.yml.j2`, `hysteria.yaml.j2`. |
| `vpn/cfgapp/` | Python (FastAPI) service that builds **client subscription** configs (Clash/Shadowrocket/etc.) and does NETSET/IP compaction. Deployed as the `cfgapp` container. Has its own `.venv`, tests. |
| `vpn/static/` | Decoy website + error pages served by caddy. |
| `config*.json` | **Data**: user list + subscription groups (`subs`) + which hosts are relays (`proxy`). |
| `.env*` | **Secrets/ports**: `SALT`, `OBFS_PASSWORD`, `METRICS_PWD`, reality/xray keys, port numbers. |
| `servers*.cfg` | Ansible inventory (group `vpn`). |
| `doc/` | Docs + runbooks (see below). |

### Deploy profiles (pick one triple)

Everything is parameterised, so there are multiple independent deployments sharing the same
templates. Pick a matching `ENV_FILE` / `CONFIG_FILE` / `SERVERS_FILE`:

| Profile | ENV_FILE | CONFIG_FILE | SERVERS_FILE | ansible_user | HYSTERIA2_PORT |
|---|---|---|---|---|---|
| work | `.env.work` | `config.work.json` | `servers.work.cfg` | `ubuntu` (+sudo) | 47024 |
| personal | `.env` (default) | `config.json` | `servers.cfg` | `root` | 47012 |

> **Select a profile by its `ENV_FILE` and let that carry the rest** — `.env.work` already sets
> `CONFIG_FILE`, `SERVERS_FILE`, `BASE_URL` and the work ports/secrets, so `make deploy ENV_FILE=.env.work`
> is the whole command ("остальное подхватится"). **Never hand-pass `CONFIG_FILE=`/`SERVERS_FILE=` from
> one row while leaving `ENV_FILE` on another row's value** — that ships one profile's secrets/ports onto
> the other profile's servers. See [Operating the deploy safely](#operating-the-deploy-safely-dont-shoot-your-own-foot).

> **`config*.json`, `.env*`, `servers*.cfg` are gitignored** (local only). Only the templates,
> playbook, Makefile, and `cfgapp` code are tracked. A fix that lives only in `config.json` is
> **not** in git — it lives on the operator's machine and is applied via deploy.

## How deploy works

```
make deploy ENV_FILE=.env.work [TEST_ONLY=<host>]     # work: .env.work carries CONFIG_FILE + SERVERS_FILE
make deploy                     [TEST_ONLY=<host>]     # personal: bare defaults (.env / config.json / servers.cfg)
```
1. `check-env` validates required vars are set in the ENV_FILE.
2. `ansible-playbook -i <SERVERS_FILE> deploy_vpn.yml -e "<vars from ENV_FILE>"`.
3. Per host: ensure `vpn/` dir + self-signed cert, rsync `cfgapp/` + `static/`, **render every
   `vpn/*.j2` template**, decide the docker daemon's egress (see
   [ghcr.io is unreachable from RU hosts](#ghcrio-is-unreachable-from-ru-hosts-images-are-mirrored-to-docker-hub)),
   then `docker compose build` + `up --pull always --force-recreate -d`.
- `TEST_ONLY=<host>` → `--limit <host>` (deploy to a single host). **Without it, the whole `vpn`
  inventory group is recreated.**
- **Consequence:** any hand-edit made directly on a server is **overwritten on the next deploy**.
  Persistent changes must go into the templates and/or `config*.json`.

### The deploy toolchain lives on the operator's laptop

`ansible-playbook` runs **locally**, and as of 2026-08-17 there was **no ansible installed at all** —
nothing in homebrew, pipx or `~/Library/Python` (most likely lost in the upgrade to Python 3.14).
`make deploy` cannot run until it's reinstalled, and the error is a bare `command not found: ansible`,
which is easy to misread as a PATH problem. What a working install needs:

- **`ansible-core` *plus* the `ansible.posix` collection.** `deploy_vpn.yml` calls
  `ansible.builtin.synchronize`, which actually lives in `ansible.posix`; with plain `ansible-core` the
  playbook fails already at `--syntax-check`:
  `couldn't resolve module/action 'ansible.builtin.synchronize'`.
- **`passlib`**, and **`bcrypt` pinned `<4.1`.** `vpn/caddy.json.j2` renders
  `metrics_pwd | password_hash('bcrypt')` and `METRICS_PWD` is longer than 72 bytes; bcrypt ≥ 4.1
  *raises* `password cannot be longer than 72 bytes` instead of truncating, so the deploy dies on the
  `caddy.json` item of the template loop.

**That bcrypt failure is nastier than it looks.** The template task is a `loop`, and `sing-box.json` +
`docker-compose.yml` are rendered onto the host **before** `caddy.json`, while `docker compose build` /
`up` come **after** it. So the run aborts leaving **new config files on disk with the old containers
still running** — not dangerous (rendered files are inert until the next `up`, see the safety window
below), but nothing has taken effect and a half-applied deploy is easy to mistake for a successful one.
Fix the pin and re-run.

As of 2026-08-23 the toolchain is reinstalled into a **repo-local venv, `./.venv-ansible`**
(gitignored), and deploys run with it on PATH:

```bash
python3 -m venv .venv-ansible
.venv-ansible/bin/pip install ansible-core 'bcrypt<4.1' passlib jinja2
export PATH="$PWD/.venv-ansible/bin:$PATH"
ansible-galaxy collection install ansible.posix      # then: make deploy …
```

Note `ansible-core` 2.21 no longer redirects `ansible.builtin.synchronize` to its `ansible.posix`
home on its own; the collection install above is what makes `deploy_vpn.yml` resolve at all.

- **Never `ps aux` an in-flight `ansible-playbook`** — its `-e` arguments carry `SALT`, the reality
  private keys and `METRICS_PWD` in plaintext in argv.

## Operating the deploy safely (don't shoot your own foot)

The Makefile has **two knobs that must agree**: the *secrets/ports* (from `ENV_FILE`) and the
*config + inventory* (`CONFIG_FILE` + `SERVERS_FILE`). Each profile above is a matched set. `make`
does **not** warn if you cross them, and the classic self-inflicted wound is deploying **one
profile's secrets onto another profile's servers.**

**Golden rule — the three knobs must come from the same profile row.** Two safe forms:
- pass only `ENV_FILE=.env.work` (it already supplies `CONFIG_FILE`+`SERVERS_FILE`) — simplest for work; or
- set all three explicitly as one matched triple (the `ENVF/CFG/SRV` vars in [`doc/RUNBOOK_deploy.md`](doc/RUNBOOK_deploy.md)).

**The footgun is specifying *some but not all*** — e.g. `make deploy CONFIG_FILE=config.work.json
SERVERS_FILE=servers.work.cfg` **without** `ENV_FILE`. That silently pairs the work servers with the
*default* `.env`'s salt/ports (the personal profile). If you're typing `CONFIG_FILE=`/`SERVERS_FILE=`,
you **must** also set the matching `ENV_FILE=` — or just drop them and use `ENV_FILE=` alone.

**Why a mismatch is destructive** (all silent — no error, the deploy "succeeds"):
- **Wrong `SALT`** → every credential is `sha256("<user>.<SALT>")`, so all hy2 passwords / vless UUIDs
  change at once. Existing client subscriptions stop authenticating ⇒ **fleet-wide outage** until every
  user re-fetches. This is the worst one.
- **Wrong `HYSTERIA2_PORT` / `HYSTERIA2_V2_PORT`** → sing-box binds ports the clients don't dial ⇒ hy2 dead.
- **Wrong `OBFS_PASSWORD`** → salamander obfs mismatch ⇒ connections rejected.

**Pre-flight, every time:**
1. **Read the first banner line** the deploy prints — it echoes the ports:
   `Using ports - … Hysteria2: 47024, Hysteria2-v2: 47031` ⇒ **work**; `47012 / 47013` ⇒ **personal**.
   Wrong number for the fleet you're targeting = wrong `ENV_FILE` ⇒ **abort immediately.**
2. For a risky or first-of-its-kind change, scope to one host with `TEST_ONLY=<host>` before the fleet.
3. Run it in the background and watch to the end — `up --force-recreate` restarts every container, i.e. a
   brief connectivity blip for all users on each host.

**There is a safety window — use it.** The playbook runs strictly in this order: rsync code → **render
all `vpn/*.j2` templates to disk** → `docker compose build` → `docker compose up --force-recreate`.
Only that last task swaps the *running* services. Therefore:
- Catch a mistake **before** the `Build docker-compose apps` / `Run Docker Compose` tasks → **stop the run**
  (TaskStop / Ctrl-C). The mis-rendered files sit on disk but are **inert**; the live containers keep their
  previous good config. **No user impact.** (Files rendered onto hosts are only picked up on the *next*
  `up`.)
- **Recovery is just: re-run with the correct `ENV_FILE`.** It re-renders every template (overwriting the
  bad files) and force-recreates the containers correctly. Nothing else to clean up on the hosts.
- If the recreate step already ran with the wrong profile, the breakage is live — recover the same way,
  immediately: re-deploy the correct profile.

**Two more foot-guns:**
- `config*.json` / `.env*` / `servers*.cfg` are **gitignored** — a fix living only there is not in git,
  it's on the operator's laptop. Back up the salts; losing them logs everyone out.
- Never edit configs directly on a server — the next deploy wipes them. Change the template / `config*.json`.

## How a host's role is decided (relay vs leaf)

The same `sing-box.json.j2` produces different configs based on `config.proxy[<ansible_host>]`:

- **Leaf / exit node** (no `proxy` entry): outbounds = just `direct-out`; it only serves its own
  inbounds (vless-reality on `VLESS_PORT`, hysteria2 on `HYSTERIA2_PORT`) behind caddy.
- **Relay / entry node** (`proxy.<host>.features.forward-nonru = "<subs-group>"`): the template
  builds a `urltest` outbound named `auto` from every member of that subs group, renders one
  outbound per member, and sets `route.final = auto`. `forward-il` → a second pool `auto-il`.
  Per-member `protocol` decides the outbound type:
  - `hy2` / `hy2-v2` → **hysteria2** outbound (`server:HYSTERIA2_PORT`, salamander obfs, alpn h3).
  - `vless-v2` → **vless-reality** outbound (`server:HTTPS_PORT`, utls chrome, reality).

So "change a relay's upstream transport" = **edit `protocol` in `config*.json`** (no template change).

## DNS resolution on relays (aligned with routing)

Relays resolve DNS the same way they route traffic, so direct-routed names keep working when the
tunnel is down and the DPI can't poison lookups (`vpn/sing-box.json.j2`, all relay-gated on the
`relay` flag). The split is **traffic vs. dialing**, not per-destination:

- **traffic → resolve through the tunnel.** The `dns.rules` fall through to `quad9-doh` (a DoH
  server with `detour: "auto"`) and `final` is `quad9-doh`. Destination domains resolve unpoisoned
  at the exit → correct IPs → route to the tunnel. (Plaintext 9.9.9.9 from Russia is DPI-disrupted;
  without this, foreign domains got mis-resolved and misrouted to `direct-out`, failing with
  `unexpected EOF`.) RU traffic is the exception: the `domain-ru` DNS rule uses `local-dns`, so it
  resolves from the RU perspective and works with a dead tunnel.
- **dialing → resolve locally, never through the tunnel.** `route.default_domain_resolver`, every
  exit outbound's `domain_resolver`, `quad9-doh.domain_resolver` and `direct-out` all use
  `local-dns` (`type: local`, the box's system resolver). Anything needed to *bring the tunnel up*
  — the exit's own hostname, the DoH server's hostname — plus the vless inbound's REALITY
  handshake dest must not depend on the tunnel, or the relay deadlocks: with
  `default_domain_resolver: quad9-doh` a dead tunnel also killed `lookup ok.ru` and the relay
  stopped accepting clients entirely (outage 2026-08-17..23, see
  [`doc/RUNBOOK_dpi_failover.md`](doc/RUNBOOK_dpi_failover.md)). Plaintext `9.9.9.9` is no longer
  used for this either — one relay's network blocks it outright (since 2026-08-17).
- **`local-dns` is poisoned on RU relays** (a relay's own resolver answers `linkedin/meduza/torproject/facebook`
  with `77.94.164.71`). Harmless while it is dial-only, but it makes DNS changes here easy to get
  wrong: after touching this, fetch a poisoned domain **through** the relay and confirm real
  content rather than a 200-with-block-page.

sing-box has **no on-failure DNS failover**; this destination-split is the robust equivalent.
`unexpected EOF` for `direct-out` lookups in the first ~70 s after a restart is a benign cold-start
artifact (remote geoip/geosite rule-sets still downloading).

## cfgapp's own egress on relays (origin fetches go through the tunnel)

`cfgapp` is not just a config renderer — for every request it fetches the origin
(`CONFIG_HOST`, e.g. `subs.example.net`) twice: the bare path, then `<path>.tpl` when the
first is a 404. The origin is a GitHub Pages site, and **GH Pages' anycast IPs are partially
blocked from RU networks** (2026-08-17: only `185.199.110.153` of the four answered from both
RU relays, which sit on different providers; the other three had their SYN dropped). DNS round-robin then makes
each fetch a coin flip and two fetches per request compound it — `~6%` success, which reads as a
flapping host, not a blocked origin.

So on relays cfgapp does **not** go out directly:

- `sing-box.json.j2` adds a `mixed` inbound `cfgapp-in` on `172.29.77.1:1080`, password-protected
  with `sha256("cfgapp-proxy." + SALT)`, plus a `route.rules` entry pinning that inbound to `auto`.
- `docker-compose.yml.j2` creates a dedicated bridge `vpn-tunnel` with a **pinned** subnet
  (`172.29.77.0/29`) so the gateway address sing-box binds is deterministic, attaches only
  `cfgapp` to it, and sets `HTTP_PROXY`/`HTTPS_PROXY` to that inbound (httpx honours them via
  `trust_env`). `NO_PROXY=localhost,127.0.0.1`.
- Both are gated on `forward_group` — leaf/exit hosts render exactly as before, no inbound, no
  network, no proxy env.

This also fixes the rule-set/netset fetches the template processor makes (`raw.githubusercontent.com`
is blocked from RU too). Verify with `docker logs vpn-sing-box-1 | grep cfgapp-in` — you should see
`inbound/mixed[cfgapp-in] → outbound/hysteria2[<exit>]`.

`forward_request` in `vpn/cfgapp/src/main.py` uses a **3 s** timeout with **3 attempts** (each a
fresh connection, so a direct-route retry also re-resolves and lands on a different address).
Don't raise it back to a single 30 s attempt: a stalled origin then holds the request past the
monitoring timeout and the whole host looks down.

## ghcr.io is unreachable from RU hosts (images are mirrored to Docker Hub)

**ghcr.io is blocked from Russian networks.** Only the `xray` image came from there (the rest are
Docker Hub, which is reachable), and going direct the deploy's last task —
`docker compose up --pull always …` — cannot succeed on a RU host:

```
Error response from daemon: Head "https://ghcr.io/v2/xtls/xray-core/manifests/26.2.6": EOF
```

(also seen as `… TLS handshake timeout`.) 2026-08-17: it hit `ru-2.example.net` on every
deploy; `ru-0.example.net` only got through because it had the manifest cached.

**Fix: the image is mirrored, so nothing the deploy pulls lives on a blocked registry.**
`vpn/docker-compose.yml.j2` uses `dimonb/xray-core:<tag>` — a copy of `ghcr.io/xtls/xray-core`
with the *same digest* (the full multi-platform index). `make mirror-images` re-runs
the copy from the `MIRROR_IMAGES` list in the Makefile; it uses `crane` (registry→registry, no
docker daemon) and prints both digests so you can see they match. **After bumping the xray version
in `docker-compose.yml.j2`, bump it in `MIRROR_IMAGES` and run `make mirror-images` — otherwise RU
hosts pull a tag that does not exist yet.**

**Belt and braces: when a relay's tunnel is up, dockerd pulls through it anyway.** `deploy_vpn.yml`
renders `vpn/docker-http-proxy.conf.j2` → `/etc/systemd/system/docker.service.d/http-proxy.conf`
(mode `0600`, root — it carries the proxy password), setting `HTTP_PROXY`/`HTTPS_PROXY` to
`http://cfgapp:<sha256("cfgapp-proxy."+SALT)>@172.29.77.1:1080`, i.e. the `mixed` inbound
`cfgapp-in` that a `route.rules` entry pins to `auto` (hysteria2 → EU exit). `NO_PROXY` keeps
loopback, this host's own names/IP and all RFC1918 + link-local direct (docker bridges incl.
`vpn-tunnel`, the LAN, cloud metadata `169.254.169.254`). That keeps a path open if Docker Hub ever
joins the blocklist, without making the tunnel a prerequisite for deploying.

- **Relay-gated exactly like the templates** (`proxy.<ansible_host>.features.forward-nonru` present
  *and* its subs group exists — the same `lookup('file', config_file) | from_json` dance as
  `docker-compose.yml.j2`). Leaf/exit hosts have working direct egress: the drop-in is **removed**
  there, never installed.
- **And port-gated.** The play probes `172.29.77.1:1080` (`wait_for`, 5 s, `ignore_errors`) and only
  installs the drop-in if something answers; otherwise it *removes* it, so pulls fall back to direct
  egress instead of dying on a dead proxy. This is what makes a **first** deploy to a new RU relay
  possible at all: the `vpn-tunnel` bridge does not exist until the first `docker compose up`
  creates it, so the probe on a fresh host is guaranteed to fail. Use `ignore_errors`, **not**
  `failed_when: false` — the latter forces `failed=False` and leaves nothing to branch on.
- dockerd reads its proxy from the environment **at start**, so the play does `daemon-reload` +
  `systemctl restart docker` — **only when the drop-in actually changed** (registered result, not a
  blind restart). That restart bounces *every* container on the box, VPN and non-VPN alike (on ru-0
  that's `freeswitch`, `shadowbox`, `watchtower` too), which is why it must stay change-gated. The
  play then `wait_for`s `172.29.77.1:1080` (180 s) so the tunnel it just pointed dockerd at is back
  after the bounce — and **if it does not come back, the drop-in is removed and docker restarted
  again**, i.e. the deploy backs itself out to direct pulls rather than failing.
- **Ordering matters and is deliberate**: the drop-in tasks sit *after* the template render loop and
  *before* `docker compose build` / `up --pull always`, so the proxy is in effect for the pull.
- When the pull does cross the tunnel it crosses a DPI-ridden path, and compose aborts the *whole*
  pull on the first error — e.g. `remote error: … lookup auth.docker.io: unexpected EOF`, the exit's
  DNS hiccuping (seen once on ru-2, right after the docker restart; the very same pull succeeded on
  retry). So `Run Docker Compose` has `until rc == 0` / `retries: 2` / `delay: 20`.
- Verify: `systemctl show docker --property=Environment` shows the proxy (or doesn't, when the
  tunnel was down), and `docker logs vpn-sing-box-1 | grep -E 'registry|docker\.io'` shows
  `inbound/mixed[cfgapp-in] … outbound/hysteria2[<exit>]` — i.e. the pull left via the tunnel.

**Consequences worth remembering:**
- **Never run `docker system prune` / `docker image prune -a` on a RU host.** Less lethal now that
  the images sit on Docker Hub, but the stack needs them to start at all and RU egress is fragile.
- A new upstream image added to the compose file must be checked against RU reachability; if it
  isn't on Docker Hub, mirror it (add it to `MIRROR_IMAGES`) rather than relying on the tunnel.

Same family of problem as GH Pages / `raw.githubusercontent.com` being partly blocked from RU — see
[cfgapp's own egress on relays](#cfgapps-own-egress-on-relays-origin-fetches-go-through-the-tunnel).

## RULE-SET / NETSET lists are cached on disk (and served stale on failure)

**2026-08-17, second incident of the day.** `raw.githubusercontent.com` started answering `429 Too
Many Requests` — globally, not to us specifically (reproduced from the laptop and from ie-0, on an
unrelated repo; `github.com` itself was fine, `x-served-by: cache-…-DUB`, i.e. Fastly). Every list
fetch failed, and since the strict contract turns a failed list into a hard error, both RU relays
served `502` for a template path and the uptime check paged.

The contract was right; the architecture around it was not. cfgapp re-fetched **every** list on
**every** request — 5 URLs (`lord-alfred/ipranges` amazon+apple v4/v6, `HybridNetworks/whatsapp-cidr`)
× ~183 requests/hour on ru-0 alone ≈ 900 GitHub hits/hour per host, for files that change once a day.
Both relays exit through the same ie-0 address, so upstream saw ~1800/hour from one IP.

**Fix: `src/listcache.py`, a content-addressed on-disk cache** (sha256 of the URL → `<digest>.body`),
wired into `TemplateProcessor.fetch_list_text()`:

| state of the cached copy | behaviour |
|---|---|
| younger than `list_cache_fresh_seconds` (24 h) | serve it, **no network request at all** |
| older | re-fetch, store the new body |
| re-fetch failed, copy < `list_cache_max_age_seconds` (30 d) | **serve the stale copy**, log a warning |
| nothing usable on disk | raise `ListFetchError` → 502/504, as before |

- **The file's mtime is the timestamp.** No sidecar metadata to drift out of sync, and `ls -l` in the
  volume tells you the whole story.
- **Lives in a named volume** `vpn-cfgapp-cache` → `/cache`, so it survives the deploy's
  `--force-recreate`. It must be a *named* volume, not a bind mount: cfgapp runs as the unprivileged
  `app` user (uid 1000) and could not write a host directory docker created as root — the volume
  inherits ownership from `/cache` in the image instead (`Dockerfile`: `mkdir -p /cache/lists &&
  chown -R app:app /cache`).
- **Every filesystem error is swallowed and logged.** A broken cache degrades to "fetch every time",
  never to a failed request. Writes go through a temp file + `fsync` + `os.replace`, so neither a
  crash nor a power loss can leave a half-written list that then looks valid for a month. Because
  every error is silent, `lifespan` probes the directory once at startup and logs `ERROR` if it is
  not writable — otherwise a cache that never stores anything looks exactly like one that works.
- **Single-flight**: a module-level lock per cache key, so a TTL expiry sends *one* request upstream
  instead of one per concurrent client. Waiters re-read the cache after the lock and get what the
  leader wrote.
- **Failure backoff** (`LIST_FAILURE_BACKOFF`, 60 s): after a failure, requests skip the network
  entirely for a minute — serving the stale copy, or raising with the *remembered* reason (so the
  504-vs-502 split survives) when there is nothing on disk. The check runs **both before and inside
  the single-flight lock**, and the in-lock one is the load-bearing half: everyone who queued up
  while the leader was inside its `LIST_ATTEMPTS × LIST_TIMEOUT` = 45 s failure would otherwise run
  that same cycle again, one after another — 45 s / 90 s / 135 s … against a ~48 s Gatus timeout,
  and unbounded queue growth with an empty cache. Pinned by
  `test_queued_requests_do_not_each_retry_a_failing_list` and its empty-cache twin; do not "simplify"
  either check away.
- **Only a complete `200` is cached.** `raise_for_status` alone is not enough: `204`, `206 Partial
  Content` (plausible from a proxy — relay list fetches go through sing-box's mixed inbound) and a
  zero-length `200` all pass it, and caching one would pin the truncation for a day *and* keep it as
  the fallback for a month. `_raise_for_list_status` rejects anything that is not a non-empty `200`,
  which routes it into the normal stale-fallback path.
- **Our own lists get a 60 s window, not 24 h** (`LIST_CACHE_OWN_HOSTS`, default `lists.example.net`, plus
  `CONFIG_HOST`/`API_HOST`). The `.list` files under `lists.example.net/lists/` are hand-edited by the
  per-site routing workflow and must reach clients in minutes; only the "don't even ask" window is
  short — they still get the full 30-day outage fallback.
- The same-host branch of `smart_fetch` (RULE-SETs proxied via `API_HOST`, our own origin) is
  **deliberately uncached** — the response varies with the caller's headers. `API_HOST` is unset in
  production, so that branch is dormant and the `LIST_CACHE_OWN_HOSTS` window is what actually
  applies to our lists.
- **A stale copy older than 3 days logs `ERROR`**, not `WARNING`. Serving from cache is a fallback;
  days of it means the URL is permanently broken (repo renamed, file moved) and the endpoint has been
  answering 200 while nobody noticed — the strict-502 contract used to page for exactly this.
- A cache entry stamped **in the future** (clock stepped back: bad boot clock, hypervisor migration)
  is distrusted rather than clamped to age 0 — otherwise it would be fresh forever *and* unprunable.
- Tunables, all env-overridable: `LIST_CACHE_DIR`, `LIST_CACHE_FRESH_SECONDS`,
  `LIST_CACHE_MAX_AGE_SECONDS`, `LIST_CACHE_OWN_HOSTS`, `LIST_CACHE_OWN_FRESH_SECONDS`. Inspect with
  `docker run --rm -v vpn-cfgapp-cache:/c alpine ls -l /c/lists`.
- Tests isolate the cache per-test via `tests/conftest.py` (autouse, points `list_cache_dir` at
  `tmp_path`). **Without it a body cached by one test satisfies the next test's fetch**, the mocked
  client goes uncalled, and assertions fail for no visible reason — remember this when adding tests.

The 502-instead-of-truncation contract itself is unchanged; see
[cfgapp's own egress on relays](#cfgapps-own-egress-on-relays-origin-fetches-go-through-the-tunnel).

## sing-box dies if it cannot download its rule-sets (restarts are not free)

**A failed remote rule-set download at startup is FATAL to sing-box**, and the node's whole data
plane goes with it:

```
FATAL start service: (initialize rule-set[0]: initial rule-set: geoip-ru:
  unexpected status: 429 Too Many Requests | ... context canceled)
```

`vpn/sing-box.json.j2` declares six `"type": "remote"` rule-sets (geoip-ru/il,
geosite-google/telegram/facebook/instagram). They are downloaded on **every start**, over
`direct-out`, and one failure aborts the process — which then crash-loops. On 2026-08-17 a routine
deploy of ru-0 during the raw.githubusercontent.com 429 turned a config-endpoint outage into a
**full node outage**: sing-box gone → the `cfgapp-in` tunnel gone → cfgapp could not even reach its
origin → the relay was dead until the URLs were changed.

- **They now point at jsDelivr** (`cdn.jsdelivr.net/gh/SagerNet/sing-geoip@rule-set/…`), which
  mirrors the same repos, is reachable from RU, and was up while raw was not. The bases are Jinja
  vars (`geoip_rule_set_base` / `geosite_rule_set_base`) so a future move is a one-line override.
- **The dependency is not gone, only moved.** jsDelivr fetches from GitHub too — during the same
  incident it answered `Failed to fetch lord-alfred/ipranges@main from GitHub` for a repo it had not
  cached. What saved ru-0 was that the SagerNet rule-sets were already at jsDelivr's edge.
- **Therefore: do not deploy (or otherwise restart sing-box on) a healthy RU host while GitHub is
  having an incident.** A running sing-box holds its rule-sets in memory and does not care; a
  restarted one may not come back. Check
  `curl -o /dev/null -w '%{http_code}' https://cdn.jsdelivr.net/gh/SagerNet/sing-geoip@rule-set/geoip-ru.srs`
  first.
- Still open: making this survivable rather than merely less likely — either `experimental.cache_file`
  (sing-box keeps downloaded rule-sets across restarts, but needs one good download to seed) or
  shipping the `.srs` files with the deploy as `"type": "local"`, which removes the startup network
  dependency outright. The latter is the same move as mirroring the xray image.

## Per-site routing (send a domain direct / to a specific exit)

Single source of truth is the inline `domain-ru` rule_set — both the DNS rule
(`{"rule_set":"domain-ru","server":"local-dns"}`) and the route rule (`domain-ru → direct-out`) use it.

- **RU site on a reachable RU IP**: add it to `config.routing.direct_domains` → the template puts it in
  the `domain-ru` rule_set, so it resolves local + routes direct (fast; avoids the RU→EU→RU detour).
- **Censored-in-RU + Cloudflare-fronted site**: direct is impossible (DPI drops the TLS ClientHello by
  SNI) so it must go through a tunnel; Cloudflare then serves a JS challenge a real browser passes but a
  datacenter exit IP may get challenge-looped. Pin it to whichever exit works: `config.routing.pin`
  (`{"<domain>": "<exit host>"}`) renders a `route.rules` entry, emitted only while that exit is actually
  in the relay's forward group. A residential/mobile RU-region exit would avoid the challenge entirely.

Both lists are per-profile data, so they live in `config*.json`, not in the template.

## Credentials & keys (all derived, keep consistent per profile)

- **Per-user secret** = `sha256("<user>.<SALT>")`.
  - hysteria2 **password** = the full hex digest.
  - vless **uuid** = first 32 hex chars formatted `8-4-4-4-12`.
  - The `system` user is what relays use to authenticate to upstreams.
- **Reality**: `REALITY_PRIVATE_KEY`/`REALITY_PUBLIC_KEY` (x25519; public is derivable from private
  via `xray x25519 -i <priv>` or an X25519 computation), `REALITY_SHORT_ID`. Client `public_key`
  must match the server's `private_key` — mismatch ⇒ handshake `EOF`. See `generate_reality_keys.py`.
- **obfs**: salamander password = `OBFS_PASSWORD`. **metrics**: basic-auth `METRICS_PWD` (bcrypt in
  caddy, re-salted every render — the two changed hashes in a caddy.json diff are benign).

## Traffic path

```
client ──443──▶ caddy (layer4, routes by TLS SNI)
                 ├─ SNI ok.ru            → 127.0.0.1:VLESS_PORT   (sing-box vless-in, reality)
                 ├─ SNI www.icloud.com   → 127.0.0.1:28443        (xray reality)
                 └─ default              → 127.0.0.1:4443         (decoy site / cfgapp)
client ──UDP HYSTERIA2_PORT──▶ sing-box hysteria2-in (salamander obfs)

on a RELAY: inbound ─▶ route rules ─▶ auto(urltest) ─▶ hy2/vless outbound ─▶ EXIT node ─▶ internet
            (geoip-ru / domain-ru / private IPs ─▶ direct-out)
            (DNS on relays is split traffic-vs-dialing: destination lookups → DoH via the tunnel
             (RU domains → local), dialing/REALITY dest → local resolver — see "DNS resolution on
             relays")

XHTTP (when XHTTP_PATH is set):
client ──443, SNI = the host's own name──▶ caddy l4 default ─▶ :4443 (LE certificate)
          └─ path /<XHTTP_PATH>/* ─▶ h2c 127.0.0.1:XHTTP_PORT (xray xhttp-in)
             ├─ relay entry: id = sha256("<user>.<exit>.<SALT>") ─▶ to-<exit>
             │     (VLESS + REALITY www.icloud.com, account `system`) ─▶ EXIT ─▶ internet
             │     RU destinations ─▶ direct here; an id with no exit ─▶ blocked
             └─ otherwise: id = sha256("<user>.<SALT>") ─▶ direct (this host is the exit)
```

**Xray clients on a relay take the relay's routing.** On a host with a forward group, Xray's
REALITY users (all but `system`) and exit-less XHTTP users go out through the `relay` socks
outbound into sing-box `xray-in` (`<tunnel gateway>:1081`; xray joins the `tunnel` network), so
they get the same treatment as `vless-in`: RU destinations direct, the rest via `auto`. That rule
comes first in Xray's routing, so Xray never resolves those names with the relay's (possibly
poisoned) resolver. `system` keeps leaving directly — it is the account other relays use when this
host is their exit. Before this, REALITY clients of a relay left from the RU address itself: sites
throttled in Russia (YouTube) hung with ~6 KB per connection while sing-box clients were fine.

**Xray access log.** `XRAY_ACCESS_LOG=on` in the ENV_FILE writes one line per connection
(`accepted tcp:<dest> [inbound-8443 -> relay] email: <user>`) to `docker logs vpn-xray-1`; the
compose file then caps that log at 3 × 20 MB. Off by default (`access: none`).

**IPv6 egress on an exit.** Telegram dials hard-coded IPv6 DCs; an exit without IPv6 answers
"network is unreachable" and the client retries over IPv4 after an extra round trip through the
relay. Give the host IPv6 at the cloud (below), then set `ipv6=true` on its inventory line: the
compose default network gets `enable_ipv6` (Docker picks a ULA subnet and NATs it out), so Xray's
REALITY/XHTTP clients — bridged, unlike sing-box/hysteria on the host network — get it too. Set it
only on hosts that really have IPv6 egress. A `vpn_default` network created by an old Compose has no
config-hash label and is not recreated by `up`; the deploy drops such a network (and the bridged
containers on it) itself. Check: `curl -6 https://api64.ipify.org` on the host, and from xray's
netns `nsenter -t $(docker inspect vpn-xray-1 -f '{{.State.Pid}}') -n bash -c '</dev/tcp/<v6>/443'`.

- OCI: `vcn add-ipv6-vcn-cidr --is-oracle-gua-allocation-enabled true` → `subnet
  add-ipv6-subnet-cidr` (/64) → `route-table update` with `::/0` → internet gateway (the update
  *replaces* every rule: resend the IPv4 default, `--force`) → NSG egress `::/0` (+ ICMPv6 in for
  PMTU) → `network ipv6 create --vnic-id`.
- AWS EC2: `associate-vpc-cidr-block --amazon-provided-ipv6-cidr-block` → `associate-subnet-cidr-block`
  → `create-route --destination-ipv6-cidr-block ::/0 --gateway-id <igw>` → `assign-ipv6-addresses`.
  Lightsail: instance `ipAddressType=dualstack`.
- Ubuntu takes the address and default route from RA/DHCPv6 by itself (can take ~30 s).

## XHTTP entry and the mihomo subscription

Off unless `XHTTP_PATH` is set in the ENV_FILE; without it every template renders exactly as before.

**XHTTP is an extra entry, not a replacement.** Nothing of the existing stack changes: sing-box
(REALITY `ok.ru`, hy2), the hysteria server, Xray REALITY `www.icloud.com` with every user, the
relay tunnel proxy (`cfgapp-in` on sing-box) and `/hy2/metrics` stay as they are, so existing
subscriptions keep working and users move over at their own pace. With `XHTTP_PATH` set:

- only hosts that are the `host` of an `xhttp` subscription entry get the `xhttp-in` inbound, the
  caddy route for `/<XHTTP_PATH>/*` and the published `127.0.0.1:XHTTP_PORT`; others are unchanged;
- on such a host, an entry **with** `exit` adds a `to-<exit>` outbound (VLESS + REALITY
  `www.icloud.com`, account `system`, the exits' existing inbound) and per-user-per-exit ids; an
  entry **without** `exit` makes this host the exit for the user's own id;
- `/hy2/metrics` additionally carries `xray_user_{uplink,downlink}_bytes_total{user="<user>[@<exit>]"}`
  from Xray's `/debug/vars` (published on `127.0.0.1:11111` only on XHTTP hosts).

Xray stays in its bridge network (a proxied request for 127.0.0.1 lands in the container, not on the
host's loopback services) and **on 26.7.28**, the newest REALITY server sing-box clients still pass
(relays using `vless-v2`, sing-box-based apps). Since 26.7.11 an empty `minClientVer` means a default
minimum of 26.3.27 that sing-box does not report, so the template sets `"0.0.0"` explicitly. Since
26.9.9 the server rejects any ClientHello without an X25519MLKEM768 key share; sing-box strips it
(mihomo sends it only with `reality-opts.support-x25519mlkem768: true`), so 26.9+ cuts them off.
Two of those are handled here: the hosts run sing-box with `vpn/sing-box/reality-mlkem.patch`
(`make sing-box-image`, which drops that filter), and cfgapp sets the mihomo flag on `vless-v2`
entries. Before moving Xray past 26.7.x, check the remaining clients: sing-box-based apps
(SFI/SFA/Hiddify) still strip the key share; Shadowrocket and Xray-core apps send it.

**Why an entry in Russia, and why its own name.** Measured 2026-11 from a Russian home ISP: TLS to
addresses of large cloud providers (several regions) *freezes after 16 KB* when the SNI is
not on the DPI's allow-list — the handshake and small pages pass, then the flow stalls (exactly
16384 bytes of a 300 KB response, 3/3). REALITY with a big-brand SNI (`www.icloud.com`) avoids the
freeze but has 1–3 of 3 handshakes dropped (SNI/IP mismatch filtering). A host on a Russian network
under its **own name** with a real certificate passes full-size responses 3/3. So users enter on the
Russian host with XHTTP under its own name, and the exits are reached datacenter-to-datacenter over
the existing REALITY inbound. **Test a new host with a response larger than 16 KB** (a TLS handshake
or `/health` proves nothing): e.g. `curl --interface <phys-if> --resolve <host>:443:<ip>
https://<host>/<a template path>` must return the full body.

**Configuration.** Regions are subscription entries; the entry derives everything from them:

```json
"subs": { "regions": {
  "🇩🇪 Germany": {"protocol": "xhttp", "host": "<entry host>", "exit": "<exit host>"}
} }
```

- On `<entry host>` (`ansible_host` equal to `host`), `xray.json.j2` renders one `xhttp-in` client per
  user per exit (email `<user>@<exit>`), one `to-<exit>` outbound per exit, and routing by user. RU
  destinations and `config.routing.direct_domains` leave the entry directly, `config.routing.pin`
  sends a domain to its pinned exit (if this entry relays to it); anything unmatched is blocked,
  never sent out from the entry.
- `cfgapp` renders the same entries for mihomo (`protocol: xhttp` → `type: vless`, `network: xhttp`,
  `servername` = the entry host, the per-exit id), so the server and the subscription cannot drift.
- An `xhttp` entry **without** `exit` is a direct exit on its own host (per-user id).
- The exits need nothing new: their REALITY inbound and the `system` account already exist.

**Subscription.** One mihomo YAML per user from a `#CLASH,AUTH` template (in the template repo, e.g.
`<name>.yaml.tpl`): `https://<entry host>/<name>.yaml?u=<user>&hash=<sha256("<user>.<SALT>")>&sub=regions`.
`PROFILE_UPDATE_INTERVAL` sends `profile-update-interval` (hours; mihomo clients refresh on it —
Clash Mi only when "prefer the profile's interval" is on), `PROFILE_TITLE` the profile name.

**Transports.** hy2 does not suit this path: from some Russian networks UDP *flows* to foreign
clouds are cut after a few KB, and hy2 on the entry would leave from the entry, not the chosen
exit. Users reach the entry over XHTTP (TCP, the host's own name); the entry reaches exits over
REALITY (TCP, `www.icloud.com`), which passes where hy2 does not.

**Share links.** Besides the mihomo YAML, every `xhttp` entry is also emitted as a standard
`vless://…?type=xhttp&security=tls…` link in the URL subscriptions (v2rayN / Hiddify / Happ /
Shadowrocket), with the same per-exit id.

**Testing without production credentials** (how this was verified): render with throwaway values,
run the rendered xray on a spare host next to the live one (`xray_reality_port`/`xhttp_port`
overrides avoid clashes), point the relay at a *mock exit* (a second xray with a REALITY inbound,
throwaway keys, account `system`, `https_port` override) and check: each region id reaches the
exit, a plain per-user id is refused (`invalid request user id`), RU names go direct. Check the
rendered file with `xray run -test`. Then feed cfgapp's YAML to mihomo
(`mihomo -t`, then select each region via the API and fetch through it).

### XHTTP through a CDN

An `xhttp` entry may put a CDN in front of its entry host:

```json
"cdn": {
  "<entry name>": {"protocol": "xhttp", "host": "<cdn name>", "origin": "<entry host>",
                   "exit": "<exit host>", "mode": "packet-up"}
}
```

- `host` is the CDN name clients connect to (SNI, Host); `origin` is the VPN host the CDN pulls
  from — the templates serve the entry there (`(origin or host) == ansible_host`). With `exit`
  the origin relays to that exit as above. Without it a relay origin hands the traffic to its own
  sing-box (Xray's `relay` socks outbound → sing-box `xray-in`, `<tunnel gateway>:1081`, xray
  joins the `tunnel` network), so CDN users get the relay's normal routing (domestic direct,
  the rest via the forward group); a leaf origin sends it out directly.
- **VLESS Encryption.** The CDN terminates TLS and would otherwise read the VLESS headers
  (destinations). On an origin `xhttp-in` gets `decryption = XHTTP_VLESS_DECRYPTION` (from
  `xray vlessenc`), and cfgapp adds `encryption = XHTTP_VLESS_ENCRYPTION` to *every* xhttp entry
  served there — the inbound decrypts for all its clients, so a plain entry on the same host needs
  it too. Without the string such entries are left out of subscriptions, never sent bare.
- **CDNs without POST** (some CDNs proxy only GET/HEAD): the origin's `xhttp-in` is
  `packet-up` with `uplinkHTTPMethod: GET`, `uplinkDataPlacement: header`; cfgapp puts the same in
  the share link's `extra`. Uploads are slow (3 KB per request); downloads stream. mihomo has no
  such options — use Xray-core clients (Happ, v2rayN) for CDN entries.
- **CDNs that drop `X-Data-<n>` headers** (where packet-up puts the upload chunks — the session
  then dies at the VLESS Encryption handshake with `EOF`): set `"uplink_data_key": "<Header>"` on
  the CDN entry; the origin's `xhttp-in` and every client of that origin get `uplinkDataKey`. A CDN
  with a small request-header limit answers `431` to large chunks — not handled here yet (would
  need `scMaxEachPostBytes` on both sides).
- **The CDN name's own site.** caddy on the origin serves `vpn/game/astray` (a public-domain WebGL
  game) for `Host: <cdn name>` and everything outside the secret path, and answers the CDN's
  handshake for that name with its own certificate (`fallback_sni`) — enough for a CDN that does
  not verify the origin's name. Disable the CDN's cache; XHTTP responses are `no-store` anyway.

## Happ JSON subscriptions (ordered failover)

A template whose first line is `#HAPP,JSON[,AUTH]` makes cfgapp answer with a JSON array of full
Xray client configs (`src/xray_json.py`), which Happ hands to its core unchanged — the only way to
get automatic failover in Happ (share-link subscriptions never switch servers by themselves).

- `#key: value` lines after the tag are Happ directives, sent as response headers (non-ASCII
  values as `base64:…`); the rest is the config skeleton.
- The `sub=` group's servers replace `"PROXY_OUTBOUNDS"`; rules with `balancerTag`/`outboundTag`
  `"PROXY"` route to them. First config = all servers in **group order**: a chain of one-member
  `leastPing` balancers, each falling back (`fallbackTag` → `loopback` outbound) to the next; the
  last one falls back to the **first** server, and `burstObservatory` probes them all. So while
  no probe has passed yet (connect time — Happ's own connectivity check) or where the probes
  fail on the client's network, traffic uses the first server rather than the last (typically
  the CDN entry). Then one config per server.
- Group order is the priority — keep the group a JSON object in the intended order. Only VLESS
  entries (REALITY, XHTTP) have Xray outbounds; others are skipped with a warning.
- List-based routing: a rule may carry `"ruleSet": [<list url>, …]` (`src/xray_rules.py`). The
  lists are fetched like RULE-SETs (cache, NETSET) and the rule becomes one `domain` rule and one
  `ip` rule (Xray ANDs matchers inside a rule), other fields copied to both. `IP-ASN` and other
  types with no Xray equivalent are dropped with a warning; a failed fetch fails the request.
  Unmatched traffic goes to the **first outbound** (the proxies), so a list-routed skeleton needs
  a final catch-all `direct` rule.
- Geo rules (`geoip:`/`geosite:`) in a JSON config match **nothing** unless the subscription also
  sends a Happ routing profile (`#routing: happ://routing/onadd/<base64 profile JSON>`): Happ then
  downloads the profile's `Geoipurl`/`Geositeurl` and applies its `DirectIp`/`DirectSites` on top
  of the skeleton's rules (the failover chain survives). A geo file without a referenced tag stops
  the core (`section RU is missing`) — check the file has every tag the profile names. Keep plain
  domain/CIDR rules in the skeleton as a fallback for when the geo files cannot be fetched.
- Test a config before shipping: run it in `xray run -c` with the socks inbound published (TCP
  *and* UDP), break the first server (port 9) and check the log for `fallback to [...]`; probe UDP
  with a SOCKS5 UDP ASSOCIATE (DNS / STUN) from inside the container's network namespace —
  Docker Desktop's port mapping does not carry the relayed UDP back.

## Adding a host on Oracle Cloud

Driven with the `oci` CLI (API signing key; a repo-local venv keeps it off the system PATH).
Four things OCI does differently from every other provider used here:

- **No public IP by default.** A new instance only gets a private address; assign one with
  `oci network public-ip create --lifetime EPHEMERAL --private-ip-id <primary-private-ip-ocid>`
  (get it from `oci compute instance list-vnics` → `oci network private-ip list`).
- **Two firewalls.** The VCN security list / NSG allows only 22 — add ingress for 80,443/tcp and
  47012,47013/udp (`oci network nsg rules add` is additive; a security-list update replaces the
  whole rule set, so prefer the NSG). *And* the image's own iptables ends in
  `REJECT --reject-with icmp-host-prohibited`, so insert the same ports before that rule and
  `netfilter-persistent save`.
- **The Ubuntu image is *Minimal*.** It ships without `rsync`, which `deploy_vpn.yml` needs for
  the cfgapp sync (`install_docker.yml` now installs it). Default user is `ubuntu`; the personal
  inventory connects as `root`, so copy `authorized_keys` to `/root/.ssh` and set
  `PermitRootLogin prohibit-password`.
- **1 GB RAM on the free E2.1.Micro shape** → add the fleet-standard 4 GB `/swapfile` + fstab
  entry (`ie-0` is the same size and does the same). All stack images have arm64 variants too, so
  an Ampere A1 shape works if capacity allows.

DNS for the fleet's zone and the uptime checks are managed **outside this repo** (see the operator's
local notes for where). Two rules regardless of the tooling: the A record must resolve *before* the
first deploy, because caddy takes an ACME certificate on the host name; and a host nobody monitors
is a host whose death you learn about from users.

## Gotchas

- **`ssh` is aliased to kitty's ssh-kitten** in this environment → use **`/usr/bin/ssh`** / `/usr/bin/scp` for non-interactive commands.
- **Per-profile SSH users differ**: one profile connects as `root` (dir `/root/vpn`), the other as **`ubuntu@` + `sudo`** (dir `/home/ubuntu/vpn`, root-owned `drwx------`, so `sudo bash -c 'cd /home/ubuntu/vpn && …'`). Individual hosts can override it in the inventory line (`ansible_user=`, `ansible_ssh_private_key_file=`, `ansible_ssh_common_args='-o IdentitiesOnly=yes'`) — check the inventory before assuming.
- **`ru-2.example.net` also runs FreeSWITCH**; its VPN dir is `/root/vpn`. Deploy only touches the docker-compose stack there — FreeSWITCH is separate.
- **Mainline sing-box (`itdoginfo/sing-box:v1.12.12`) has no `tls_fragment`** — that field is rejected.
- Validate a rendered config with sing-box's own checker (needs the cert mounted):
  `docker run --rm --entrypoint sing-box -v /path/sing-box.json:/c.json -v /path/cert:/etc/xray/certs itdoginfo/sing-box:v1.12.12 check -c /c.json`
- The `error reading bcrypt version` traceback during `make deploy` (passlib/bcrypt on macOS) is **non-fatal** — the caddy template still renders. A *fatal* `password cannot be longer than 72 bytes` from the same area means bcrypt ≥ 4.1 — see [The deploy toolchain lives on the operator's laptop](#the-deploy-toolchain-lives-on-the-operators-laptop).
- **Never `docker system prune` / `docker image prune -a` on a RU host** — RU egress to registries is fragile and the stack cannot start without its images: [ghcr.io is unreachable from RU hosts](#ghcrio-is-unreachable-from-ru-hosts-images-are-mirrored-to-docker-hub).
- **`Error opening terminal: xterm-ghostty`** on a host = its terminfo db predates Ghostty. Fix per
  host: `infocmp -x xterm-ghostty | ssh <host> 'sudo tic -x -o /usr/share/terminfo -'` (installed
  fleet-wide 2026-08-24). If `tic` silently does nothing, check `df -h /` — a full disk fails
  quietly here.
- **Bumping the xray version means two edits**: the tag in `vpn/docker-compose.yml.j2` *and* `MIRROR_IMAGES` in the Makefile, then `make mirror-images` — RU hosts pull the mirror, not ghcr.io.

## Common tasks → runbooks

- **Deploy / validate / render locally / add-remove user** → [`doc/RUNBOOK_deploy.md`](doc/RUNBOOK_deploy.md)
- **VPN "stopped working" from Russia (DPI blocking) → Hysteria2 failover** → [`doc/RUNBOOK_dpi_failover.md`](doc/RUNBOOK_dpi_failover.md)
- Reality key setup → [`doc/REALITY_SETUP.md`](doc/REALITY_SETUP.md)
- cfgapp / NetworkCompactor → [`doc/README_COMPACTOR.md`](doc/README_COMPACTOR.md), [`doc/INTEGRATION_SUMMARY.md`](doc/INTEGRATION_SUMMARY.md)
