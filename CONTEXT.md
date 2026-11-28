# GameWork

TypeScript framework for multiplayer browser board games. Play happens entirely
between players' browsers over WebRTC data channels — there is no game server
and no game logic anywhere but the players' devices. State may be replicated
across every device or held by one of them, but that node is always another
browser, never something we run.

This repo is the **library**, the signaling/TURN infrastructure it needs, and
the **demos** that show how to consume it. The seven titles in `examples/` are
**demos**. A **game** is a title that has been promoted out of this repo.

## Language

**Library**:
The published GameWork package — session, engines, types. A consumer depends on
this and nothing else in the repo.
_Avoid_: engine (too narrow — signaling and TURN are part of making it work)

**Demo**:
An in-tree example that exists to show how to consume the library. Not a
dependency of the library; installing GameWork must not pull one in. The
current titles in `examples/` are demos, including ones people actually play.
_Avoid_: example (fine as a folder name, not as the kind of thing)

**Game**:
A title that ships independently of this repo and may depend on the library
(Moniker, Mora Jai Box). Not a Django app.
_Avoid_: project (portfolio's word for a Django app or an external card)

## Relationships

- A **Demo** depends on the **Library**; the **Library** must not depend on a **Demo**
- A **Game** depends on the **Library** the same way a **Demo** does
- Signaling and TURN are infrastructure for the **Library**, not for any one **Demo** or **Game**

## Where a new idea goes

- Uses GameWork (WebRTC session, rooms, roles) → start it as a **Demo** in
  `examples/`. Add a portfolio card with a `url` if it should appear on
  kankawabata.com. Do not add a Django app for it.
- Single-player, Python, or a page with no GameWork session, and it should
  live on kankawabata.com → portfolio Django app (Tilt Breakout, not Tilt Pong).
- Static browser game that does not use GameWork → its own GitHub Pages repo
  plus cards on the games hub and the portfolio (Moniker).

Exception: the Tetris practice tools (`examples/tetris-practice/`) are
single-player with no session, but live here by choice so the drills sit next
to the demos. They import nothing from the library.

Promote a **Demo** to a **Game** (own repo) only when it should ship and
version independently of the library. Until then, keep it here — bloat is the
package seam, not the git tree.

## Example dialogue

> **Dev:** "I have a new multiplayer idea. Portfolio or GameWork?"
> **Domain expert:** "Does it need a GameWork session? If yes, it is a **Demo**
> in this repo. Portfolio can link to it. It does not become a Django app."

## Architecture

- **Library:** TypeScript, no runtime framework; public surface is `src/index.ts`.
  Demo-only deps (`chess.js`, `qrcode`) are `devDependencies`. The published
  package is `dist/` only.
- **Session layer:** `src/session/` — devices hold entities, entities have roles,
  roles are channel read/write permissions. Read `docs/session-modes.md` before
  adding a game or changing how one is wired; a seat is not a primitive here
- **Transport:** WebRTC data channels (`src/engines/WebRTCNetworkEngine.ts`)
- **Signaling:** Node + `ws` on Cloud Run (`server/server.ts`), scaled to zero
- **TURN relay:** coturn on a GCE e2-micro (`infra/turn.tf`)
- **Demos:** GitHub Pages, deployed on push (`.github/workflows/deploy-demo.yml`)
- **Infrastructure:** Terraform in `infra/`
- **Tests:** Jest; `npm test` (roots include `tests/`)

## The networking model

This is the part that is easy to get wrong, and the part that broke in
production. Three separate things are often collapsed into "the server":

| Piece | Lives for | Needed when | Where |
|-------|-----------|-------------|-------|
| Signaling | the lobby, then closed | introducing peers to each other | Cloud Run |
| STUN | one question during setup | discovering a public address | Google's public STUN |
| TURN | the whole session, if used | no direct path exists | our coturn VM |

**Signaling only introduces peers.** It relays offers, answers and ICE
candidates, and nothing else — game messages never touch it. Once seating is
settled it has no remaining job, so games call `Session.lock()` (poker at
`startMatch`, the two-player games once the second seat is filled), which drops
the socket via `WebRTCNetworkEngine.closeSignaling()`. This is deliberate and is
a one-way door: no peer can be dialled or re-dialled afterwards, and nobody can
rejoin. Acceptable only because no demo attempts an ICE restart or reconnect
anyway. If mid-game recovery is ever wanted, this is the decision to revisit
first.

The one exception is the hub of a `star` session, which keeps its socket open —
it is the only node a late joiner could be introduced to. That is the foundation
for late join, but not late join itself: nothing re-seats a device that arrives
after `lock()`.

**A bare socket close is silent; only `LEAVE_ROOM` announces a departure.**
Because dropping signaling after connecting is normal and deliberate (above),
the server cannot read a socket close as "this peer left" — doing so used to
broadcast `PEER_LEFT` and make the other peers tear down a perfectly healthy
connection. So a raw close only reclaims the room slot; the client sends an
explicit `LEAVE_ROOM` (from `destroy()`) when it really means to leave, and only
that emits `PEER_LEFT`. A peer that genuinely drops mid-connection is caught by
the client's own ICE failure, not the server. The cost: a hard crash during the
lobby is no longer announced promptly — the other side waits for ICE to fail —
which is the honest price of not letting the server assert liveness it cannot
observe.

**Only the joiner dials.** On `ROOM_JOINED` the joiner offers to every existing
peer. `PEER_JOINED` tells the members already in the room, but is informational
only — offering back from it would have both sides offering at once.

**Who the joiner dials depends on the connectivity.** `ROOM_JOINED` carries
`hostId`, the room's creator, which the server never reassigns. Under `mesh`
(every demo today) the joiner dials every peer and uses `hostId` only to address
session control messages. Under `star` it dials the hub and nothing else — which
is what bounds TURN exposure to hub↔spoke pairs, and what makes the hub a single
point of failure. See `docs/session-modes.md`.

**Each peer connection carries two data channels, and the default must stay
reliable.** `gamework` is ordered and retransmits until delivered; `gamework-fast`
is unordered and never retransmits, and a game opts specific channels into it
(`unreliable: ['state']`). Specifying `maxRetransmits` at all is what makes an
SCTP channel lossy — the reliable config once capped it at 3, which quietly meant
a message could be abandoned. Nothing in the session layer retries or reconciles,
so that silently hung lobbies and desynced replicated games. See
`docs/session-modes.md`.

**STUN is not a fallback for TURN.** STUN answers "what does my address look
like from outside", then leaves; data never flows through it. TURN is a relay
that stays in the data path for the entire session. They are not tiers of the
same mechanism.

**TURN is last resort but permanent.** ICE prefers local addresses, then
STUN-discovered ones, and only allocates a relay when nothing else connects.
Players on the same Wi-Fi never touch it. But once ICE selects a relay pair,
every packet of that game goes through the VM until the session ends.

### Why TURN is not optional

STUN works when the NAT reuses one public port across destinations, which home
routers typically do. Carrier-grade NAT — every player on cellular data — assigns
a different port per destination, so the address STUN reports is only ever valid
for the STUN server itself. Two players both on cellular therefore have no direct
path at all, and no amount of signaling creates one.

This is a property of the NAT, not the radio: some carriers use portable
mappings, and plenty of corporate Wi-Fi does not. Hostile-to-friendly usually
still connects; it is specifically *both* ends being hostile that is hopeless.

**Two devices on the same Wi-Fi never exercise any of this** — they see each
other's local addresses and connect directly. Local testing cannot tell you
whether NAT traversal works. Test on two phones on cellular, or trust nothing.

### TURN credentials

coturn runs in `use-auth-secret` mode. The signaling server holds the same shared
secret (Secret Manager → Cloud Run env) and mints credentials locally:
`username = <expiry>:<playerId>`, `credential = base64(hmac-sha1(secret, username))`.
No API call to the relay or any vendor. Credentials ship inside
`ROOM_CREATED`/`ROOM_JOINED`, so **nothing long-lived is ever baked into the
public bundle** — the demos are a public static site and could not hold a secret.

The 12h TTL caps a relayed session: the browser refreshes its TURN allocation
periodically and coturn re-checks the credential each time. Since signaling
closes at game start, a client cannot be issued fresh credentials mid-game.

### coturn fails open — verify it, never assume

**coturn treats an unreadable config as no config and starts anyway, with
authentication disabled.** It does not crash and logs nothing obvious. A
permissions mistake is therefore an *open relay*, not an outage.

This has already happened once: `/etc/turnserver.conf` was created 0600 while
coturn drops to the unprivileged `turnserver` user, so it silently ran on
defaults and granted relay allocations to anyone who asked. The config must be
`0640 root:turnserver` — private, but readable by the daemon. The startup script
now refuses to run coturn if the file is unreadable, so it fails closed.

"The service started" proves nothing. After any change to the relay, run:

```
SECRET=$(gcloud --configuration=personal secrets versions access latest \
  --secret=gamework-turn-secret --project=kan-kawabata-2026)
node scripts/verify-turn.js "$(cd infra && terraform output -raw turn_ip)" "$SECRET"
```

It speaks real STUN/TURN and asserts that an *unauthenticated* Allocate is
rejected with 401 — the check that would have caught the open relay — and that a
server-minted credential actually gets a relay.

## Infrastructure and state

Terraform in `infra/` is applied **by hand**, deliberately. Only the app deploys
are automated (demos → Pages, signaling image → Cloud Run). Putting Terraform in
CI would mean granting the deploy service account `compute.admin` and
`secretmanager.admin` — the ability to create VMs and read the TURN secret — to
automate something touched a few times a year. App deploys are frequent and
mechanical; infra is rare and consequential, so a human reading the plan is the
point, not an oversight.

State lives in `gs://kan-kawabata-2026-tfstate` (prefix `gamework`, versioned).
It tracks the relay VM, its static IP and the TURN secret version, so a lost
local file would orphan live infrastructure. The bucket is bootstrap
infrastructure and is intentionally **not** managed by Terraform — it cannot
sanely hold its own state. To recreate it:

```
gcloud --configuration=personal storage buckets create gs://kan-kawabata-2026-tfstate \
  --project=kan-kawabata-2026 --location=us-west1 \
  --uniform-bucket-level-access --public-access-prevention
gcloud --configuration=personal storage buckets update gs://kan-kawabata-2026-tfstate \
  --versioning --project=kan-kawabata-2026
```

Applies need an explicit token (ADC is work-impersonated):

```
GOOGLE_OAUTH_ACCESS_TOKEN=$(gcloud --configuration=personal auth print-access-token) terraform apply
```

`terraform plan` should come back clean. If it does not, a real change is
pending — that property is the point, so keep it true. Two things were needed to
get there, and both are easy to undo by accident:

- Cloud Run reports a **service-level `scaling` block** (distinct from
  `template.scaling`, despite the name) whether or not it is declared. The
  provider treats its fields as optional-not-computed, so omitting it leaves a
  phantom removal pending forever. It is declared to match reality.
- The deploy action stamps `image`, a `commit-sha` label and its own
  `client`/`client_version` on **every** deploy, so those are in
  `ignore_changes`. Terraform cannot win there — `commit-sha` changes per commit
  — and a plan that is never clean is a plan nobody reads.

Known warts:

- Cloud Run's v2 API defaults `cpu_idle` to false (instance-based billing).
  Combined with keepalive that billed ~$5/day for a 1 vCPU box sitting idle.
  Keep `cpu_idle = true`; the deploy action passes `--cpu-throttling` so a
  later image push cannot revert it.
- `google_project_service` returns before an API has actually propagated, so a
  first apply on a fresh project fails with `SERVICE_DISABLED` on the compute
  resources. Retrying works; a `time_sleep` would fix it properly.
- Changing `coturn-startup.sh` **replaces the VM** (~90s with no relay).
- coturn is installed with `apt-get` at boot, so its version is not pinned.

## Diagnosing connection failures

A failed peer-to-peer connection looks *identical to success* in the Cloud Run
logs: both players reach the room, sockets stay healthy, no errors. The server
cannot observe WebRTC outcomes. The client beacons ICE to `/log`, which lands
in the same Cloud Run stdout as `[client-log]`.

Read the candidate types, not just `ice connected`:

- `ice cand →<peer> host udp v4` — LAN. Fine on the same Wi-Fi, useless across NATs.
- `ice cand →<peer> srflx udp v4` — STUN-discovered. Dies on carrier-grade NAT.
- `ice cand →<peer> relay udp v4` — TURN allocated. This is the pair Wi-Fi↔cellular needs.
- `ice gather <peer> complete relay=no` — TURN never allocated; a relay-only redial follows.
- `ice <peer> pair local=relay remote=relay` — ICE actually selected the relay.

A session that only ever logs `host`/`srflx` then `disconnected` is the Sunday
failure: ICE had no working pair and never reached the relay. The engine now
redials once with `iceTransportPolicy: 'relay'` while signaling is still open.

Logs (personal gcloud config — the shell wrapper only exists in interactive shells):

```
gcloud --configuration=personal logging read \
  'resource.type="cloud_run_revision" AND resource.labels.service_name="gamework-signaling"' \
  --project=kan-kawabata-2026 --limit=50 --freshness=1d
```

A WebSocket appears there as a single `GET 101` whose latency is the connection's
whole lifetime, not a short request.

The GitHub repo is public. That does **not** leak `TURN_SECRET` or WIF (Secret
Manager / GitHub secrets). The signaling `wss://` URL is already in the Pages
bundle, so obscurity is not an access control. Room create/join and `POST /log`
are rate-limited per IP, concurrent rooms are capped, and on Cloud Run the
socket must present an Origin of `games.kankawabata.com` or `kkawabat.github.io`.
`/health` returns only `{ status }` so it cannot be used to watch load.

An idle lobby is fatal: after `ROOM_CREATED` the host sends nothing until a
joiner arrives, and a NAT or backgrounded tab will drop that silent socket
(we have seen ~48s, `1006`). The client pings every 20s while the socket is
open, which keeps a *foreground* QR alive. Leaving the tab still dies — JS
timers freeze — and Tilt Pong then replaces the QR with "This room expired."

## Known gaps

Reconnect, late join and host migration are specified in `docs/TODO.md`, in the
order they should be taken and with the open design question each one carries.

- No reconnect and no ICE restart once signaling is closed. A dropped peer is
  gone for the session. While the lobby socket is still open, a first ICE
  attempt that never connects redials once through TURN only.
- No `turns:` (TLS) relay. Fine for cellular; a network blocking both UDP and
  TCP 3478 would need it, which means DNS and a certificate.
- `docs/mermaid_tictactoe.md` predates the signaling rewrite and describes
  message names that no longer exist.
