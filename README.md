# Cache server (local test rig)

Local stand-in for the **Flokinet (VPS) Cache Server** role from the
architecture diagram: an nginx container with `proxy_cache`, sitting in front
of the storage origin. It's deliberately standalone — it does **not** bundle
the storage server. That's a separate service (`../storage-server`), matching
the real deployment where each is its own VPS.

Run `../storage-server` first — this has nothing to cache without it.

## Run it

```bash
cd cacheserver
cp .env.example .env
docker compose up -d
```

The cache server listens on `http://localhost:8080` and forwards to whatever
`STORAGE_ORIGIN` in `.env` points at (defaults to `../storage-server`'s MinIO,
reached via `host.docker.internal:9000`).

`docker compose ps` shows `(healthy)` once the container's own check passes
(`nginx -t` plus one local `GET /`, which the template answers 403 itself —
nothing is forwarded to the storage origin). Docker marks a failing container
unhealthy but does not restart it for that; the 5 × 50 MB log cap was already
here. See `../backend/DOCKER.md`, "Health checks, start order and log
rotation".

`.env` needs two more values than it used to (see `.env.example`):
`STREAM_SIGNING_SECRET`, which must be byte-for-byte the backend's
`STREAM_SIGNING_SECRET`, and `LEGACY_UNSIGNED_MEDIA` (`allow` / `deny`).
Without the secret nginx refuses to start — deliberately.

## How access control works here

This cache **is** the access-control point for media. Every playback link the
backend hands out looks like

```
http://<cache>:8080/s/<expires>/<signature>/movies/videos/<movie-id>/hls/master.m3u8
```

and `signature = base64url(md5("<expires> <scope> <secret>"))`, where the
scope is the folder the token unlocks:

Movie URLs also carry a `480p` or `1080p` segment before `movies/`. To sign
a movie link, the backend appends the selected tier to the scope with a colon
(for example, `videos/<id>/hls:480p`).

| scope | unlocks |
|---|---|
| `videos/<id>/hls` | one title's whole playback package — master, every rendition, and the generated subtitle tracks under `subs/` |
| `audio/<id>/hls` | the same for audio (reserved — nothing is stored there yet) |
| `videos/<movieId>/subtitles` | one title’s uploaded subtitle source files |
| `subtitles/<movieId>` | legacy uploaded subtitle source files |
| `books/<b>/<e>/<c>/pages` | one chapter's generated reader pages |
| `ads/<adId>` | one ad’s video versions |

Those strings are not written by hand: they are generated from
`backend/src/common/storage/media-taxonomy.ts` and pasted into both signed
locations of `nginx/templates/default.conf.template`, and the backend's
`nginx-scopes.spec.ts` fails when that template drifts from the registry. See
`../docs/media-storage-layout.md` for the full key layout, and
`cd ../backend && npx ts-node scripts/print-stream-scopes.ts` to print the
alternation.

nginx's `secure_link` module checks the signature on every request, cache HIT
or MISS, before anything is served: bad signature → **403**, good signature
but past `<expires>` → **410**. The token sits in the *path* because a
playlist's segment URIs are relative — the player inherits the prefix for
every segment without knowing the scheme exists. The query string is still
ignored.

### What the logs hold

The **access log** (every request, nginx stdout) never holds a usable token:
`nginx.conf` logs the path with the signature segment masked
(`/s/<expires>/-/...`). The query string is still logged, as before; the only
other difference from the old `"$request"` line is that a request line nginx
could not parse at all (status 400) now logs blank instead of its raw bytes.
The `Server` header carries no nginx version (`server_tokens off`).

nginx's own **error log** (stderr, `warn` level) is the one place a live token
can still appear: when the storage origin fails or times out, the `[error]`
line nginx writes has no masking hook and includes the raw request line
(`request: "GET /s/<expires>/<signature>/..."`). Successful requests never
reach it, so this is only ever a handful of lines, only during an origin
outage. It is accepted rather than silenced: the `crit` level would hide
exactly the upstream failures this log exists to show, and whoever can read
`docker logs` on the cache VPS is root there, where the signing secret
already sits in the rendered `/etc/nginx/conf.d/default.conf` (see below), so
the error log gives them nothing new. It matters only when logs *travel*:
ship or paste **stdout only**, or scrub `request: "` lines, before sending
cache logs anywhere.

What is checked is "a live token for this title", not "this viewer": anyone
holding a link can play that one title until the link expires (12 h by
default, minted on hour boundaries — so 11–12 h). That is the price of one
shared cache entry per segment; per-viewer links would need a backend round
trip per segment. Revoking a subscription bites at the next stream lookup.

Paths without a token: `/movies/images/**` (posters, covers, avatars) stay
plain and public — that is what makes the catalogue browsable to a signed-out
visitor, and it is why nothing private is ever filed under `images/`.

Nothing else token-less leaves the cache (since 2026-10-09, SEC-022): MinIO's
own endpoints (`/minio/health/*`, `/minio/admin/*`), the bucket root, any
other bucket and any unknown folder of `movies/` are answered **403** by nginx
itself and never forwarded, in both legacy modes. Before, every unmatched path
was proxied and `/minio/health/live` answered 200 through the public cache.

Refused (**403**) token-less in BOTH legacy modes — the `allow` switch below
does not reach them:

- `/movies/videos/<id>/original.*`, `/movies/audio/<id>/original.*` — archived
  masters. The backend refuses to sign these too, so there is no URL that
  serves them at all; they are read only server-side with an access key.
- `/movies/documents/**` — book chapter source PDFs, same story: denied and
  unsignable.
- `/movies/temp/**` — object-store staging, denied and unsignable.
- `/movies/videos/<id>/subtitles/**` and legacy `/movies/subtitles/**` —
  uploaded subtitle sources. Both require a signed subtitle link.

Movie playlists and segments always require a signed tier. The legacy
unsigned setting applies only to audio and book playback.

## Smoke test (signed links)

The running `nginx:alpine` image ships `secure_link`; confirm once:

```bash
docker compose exec cache nginx -V 2>&1 | tr ' ' '\n' | grep secure_link
# --with-http_secure_link_module
```

Use a published free movie with 480p and 1080p renditions. Open
`GET /api/videos/<id>/stream` as both a free viewer and a subscribed viewer.

- Open the Free Auto URL and confirm the playlist lists 480p and lower.
- Open a 1080p segment with the Premium link twice and check for a cache hit.
  Request the same path using the Free URL prefix and confirm it returns 403.
- Open the subtitle renditions advertised in each master and confirm they load.
- Check that unsigned movie HLS requests return 403 and previously issued
  untiered movie links return 410 so older clients refresh their links.


## Changing `nginx.conf` or the template

`nginx.conf` is bind-mounted as a single file. Docker Desktop caches that
file's *size* from when the container was created, so after editing it the
running container can see the new text cut off at the old length — `docker
compose restart cache` would then start nginx on a truncated file and fail.
Always **recreate**, and test the real file first with a throwaway copy:

```bash
docker exec -i cacheserver-cache-1 sh -c 'cat > /tmp/t.conf && nginx -t -c /tmp/t.conf; rm -f /tmp/t.conf' < nginx/nginx.conf
# nginx: configuration file /tmp/t.conf test is successful
docker compose up -d --force-recreate cache
docker compose logs --tail 20 cache        # no [emerg] line
curl -sI localhost:8080/ | grep -i '^server:'   # Server: nginx  (no version)
# after one signed request (smoke test below) the newest log line reads
# "GET /s/<expires>/-/movies/videos/<id>/hls/master.m3u8 HTTP/1.1" — the
# signature segment is a dash
```

The template is filled in (envsubst) again on **every start** of the
container, but with the environment values the container was **created**
with: `STORAGE_ORIGIN`, `STREAM_SIGNING_SECRET` and `LEGACY_UNSIGNED_MEDIA`.
Never add a NEW `${...}` value to the template without recreating the
container in the same step: a container created before that variable existed
does not have it, so on its next start (`docker compose restart`, a Docker
Desktop restart, a reboot, or its own `unless-stopped` restart) nginx reads
the literal text, refuses to start, and nothing plays. That is why the cache
size (`max_size=5g` in the template) is a plain number: on the real cache VPS
edit it to about 70-80% of the free disk and recreate the container. Both
files are bind-mounted, so a running container already sees the version on
disk and picks it up on its next start. To
test a template change before recreating, render it with the same values
into a temp folder and run `nginx -t` in a throwaway `nginx:alpine`
container with both files mounted read-only.

Optional, once, on the first deploy of this version: older versions stored a
separate cache copy of the same file per website address (`Origin`) and per
browser encoding list (`Accept-Encoding`). The new config no longer uses
those copies; nginx deletes them by itself after 7 days unused, and until
then they only use part of the cache's `max_size` space. To clear them at once,
recreate the cache with an empty volume (it refills from the storage origin
as people watch, so the first plays afterwards are cache misses):

```bash
docker compose down -v      # removes the cache container and ONLY this project's cache-data volume
docker compose up -d cache
docker compose logs --tail 20 cache        # no [emerg] line
```

## Rollout runbook (production)

1. Keep the storage origin on a private network. Its anonymous read policy
   must allow only the cache server addresses. The upload proxy must reject
   media downloads.
2. Build the new backend image, then run
   `docker compose run --rm --no-deps backend node dist/videos/backfill-free-playlists.js`.
   Address any existing free titles reported without a supported rendition.
3. Redeploy the backend and every cache server together with the same
   `STREAM_SIGNING_SECRET`. New movie URLs sign the tier as part of the
   scope. The cache returns 410 for the old, valid untiered movie URLs.
4. Run the smoke test above with both viewer types before opening traffic.

The secret ends up in the rendered `/etc/nginx/conf.d/default.conf` inside
the container — root-readable on the cache VPS, the same exposure class as
the backend's `.env`. Rotate by changing it on both sides and recreating
both; links signed with the old secret die immediately (403), so do it at a
quiet hour or accept one round of client-side recovery.

## Moving to a real VPS

Set `STORAGE_ORIGIN` in `.env` to the Movie Storage Server VPS's real
address, set the two token variables as above, and deploy this same
image/config to the cache VPS. The second cache server named in the
deployment plan needs exactly the same `.env` (same secret) and its address
added to the storage bucket policy and firewall.

On the backend side, a cache with its own address also needs
`STREAM_PUBLIC_BASE_URL=https://<cache-host>` **and**
`STREAM_PUBLIC_BASE_URL_IS_PUBLIC=true` in `backend/.env`. Without the flag
the backend keeps only the port of that base and swaps in the API's host, so
every playback link and poster would point at the API VPS, where no cache
runs. With `NODE_ENV=production` the backend refuses to start while the flag
is empty and the base is a public address (see `backend/DOCKER.md`, "Moving
to the real VPS").
