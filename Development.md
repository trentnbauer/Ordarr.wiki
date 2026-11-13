# Development

Requires Go 1.25 or newer, a C compiler (CGO SQLite), and Make. No Node, Redis, or
external database is required to run or build the application.

```sh
go mod download
make check test build
./bin/ordarr
```

Native defaults: `127.0.0.1:8080`, database `./data/ordarr.db`.
The cloud toolchain is activated with:

```sh
export PATH=/workspace/.ordarr-tools/go1.27.4/bin:$PATH
export GOPATH=/workspace/.ordarr-tools/gopath
export GOCACHE=/workspace/.ordarr-tools/go-build
```


## Checks and browser tests

```sh
make check test build
python3 scripts/smoke.py
# Build image first; uses a disposable Compose project and deletes only its own volume:
python3 scripts/smoke.py --compose
```

The smoke test verifies setup, authenticated settings, and persistence of administrator,
session, mixed collection order and repeated entries after process/container replacement,
plus private credential-key persistence/permissions, logout, revoked-cookie rejection,
login, and clean shutdown. Go tests cover migration rollback, future-schema rejection,
concurrent administrator creation, authentication expiry, input limits, CSRF, escaping,
security flags, rate limiting and health failures. Collection tests additionally cover
range/season expansion, stable IDs, fork independence, optimistic conflicts, forced-write
rollback, pagination, limits, and upgrading an existing foundation database.

Optional browser checks require Playwright installed outside application dependencies:
`node scripts/browser-smoke.cjs`. The additional
`node scripts/plex-browser-smoke.cjs` exercises real application requests against a
disposable local Plex-shaped fixture, including encrypted-token restart and failed
recheck retention. This is not live Plex verification. Set `CHROMIUM_PATH` to a system Chromium executable,
or let Playwright use its downloaded browser. CI runs the Go checks and Compose smoke;
the workflow itself has not been inspected on GitHub. The optional account browser
suite runs the real application against test-only account/PMS transports:

```sh
ORDARR_ACCOUNT_BROWSER=1 CHROMIUM_PATH=/usr/bin/chromium \
  go test -race -count=1 -run '^TestBrowserPlexAccountFlow$' -v ./internal/app
```

The account browser case is skipped in the ordinary Go run and exercised separately
when enabled. It never opens a real Plex sign-in page or uses real credentials.

In a managed cloud build requiring a proxy CA:

```sh
docker build --secret id=proxy_ca,src="$CODEX_PROXY_CERT" -t ordarr:0.4.0-dev .
```

The optional BuildKit secret supplies trust during dependency download without placing
session certificates into image layers. TLS and Go module checksum verification stay enabled.

## Contribution guidelines

Read AGENTS.md, DESIGN.md and TODO.md before changing the application. Implement MVP
phases in order and keep each milestone runnable. Preserve deliberate repeats and
missing entries when implementing collection ordering. Production adapters must use
real service APIs; keep fixture-backed and live-server verification distinct.

Use Go 1.25+, a C compiler and Make. Run `make check test build` and the native smoke
test before submitting changes. Docker/deployment changes also require building the
image and running `python3 scripts/smoke.py --compose`. Add focused tests for behavior,
update documentation, and check off only work that was implemented and verified.

SQL migrations live in `internal/store/migrations` with sequential, zero-padded
filenames. Add migrations rather than editing already released ones. Keep SQL
transactional and test upgrade, failure and persistence behavior.

Never commit credentials, local `.env`, database files or generated binaries. Do not
log tokens, passwords, request bodies or session cookies. The repository owner has
not selected a distribution licence; do not assume an open-source licence grant.
