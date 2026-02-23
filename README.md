# local-whisper-service

Local always-on speech-to-text (STT) service based on `mlx-whisper`, optimized for Apple Silicon.

## Current behavior

- Default model: `mlx-community/whisper-small-mlx`
- Warmup on startup (default 0.6s silence)
- `POST /transcribe` defaults to `language=auto`
- Supported language values: `auto|zh|en`
- Service title: `mlx-whisper-hot-service`
- Optional test mode: `MOCK_TRANSCRIBE=1` (for CI/smoke only)

## Files

- `mlx_hot_service.py`: FastAPI service
- `run.sh`: venv bootstrap + start
- `benchmark_latency.py`: local latency benchmark
- `check_term_normalization.py`: normalization sanity check
- `requirements.txt`: Python dependencies

## Quick Start

```bash
cd /Users/haitianliu/Projects/local-whisper-service
./run.sh
```

## API Examples

```bash
curl http://127.0.0.1:8099/health

curl -X POST "http://127.0.0.1:8099/transcribe" \
  -F "file=@/path/to/sample.wav" \
  -F "language=auto"
```

## Docs

- [Runbook](docs/runbook.md)
- [API contract](docs/api.md)
- [macOS LaunchAgent deployment](docs/deploy-macos-launchagent.md)
