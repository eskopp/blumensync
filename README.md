# blumensync

> [!IMPORTANT]
> This project is still in active use but no longer developed. The repository is archived.

Fake/dev-only sync endpoint. Simulates a streaming `/sync` endpoint: emits
progress in 10% steps at fixed intervals, so a successful run takes 3 minutes, succeeds ~80% of runs,
fails ~20% with an error line partway through. Not connected to any real
CDN or image pipeline.

No authentication required. `/sync` is rate-limited per IP (5 requests /
60s); requests over the limit get HTTP 429 with a `Retry-After` header.

## Run

```
docker run --rm -p 127.0.0.1:8086:8000 ghcr.io/eskopp/blumensync
curl -N http://127.0.0.1:8086/sync
```
