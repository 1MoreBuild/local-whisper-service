# API Contract

## GET /health

Response example:

```json
{
  "ok": true,
  "service": "mlx-whisper-hot-service",
  "model": "mlx-community/whisper-small-mlx",
  "warmed": true,
  "uptime_sec": 1.234
}
```

## POST /transcribe

Form fields:

- `file` (required, audio upload)
- `language` (optional): `auto|zh|en` (default `auto`)

Response example:

```json
{
  "text": "...",
  "language": "zh",
  "requested_language": "auto",
  "elapsed_ms": 312.45,
  "segments": [],
  "model": "mlx-community/whisper-small-mlx"
}
```

Error:

- HTTP 400 when `language` is not in `auto|zh|en`.
