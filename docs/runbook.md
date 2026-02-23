# Runbook

## Prerequisites

- macOS on Apple Silicon
- Python 3.10+
- Network access to Hugging Face for first model pull

## Start (recommended)

```bash
cd /Users/haitianliu/Projects/local-whisper-service
./run.sh
```

## Manual start

```bash
cd /Users/haitianliu/Projects/local-whisper-service
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
python mlx_hot_service.py
```

## Environment Variables

- `MLX_WHISPER_MODEL` (default: `mlx-community/whisper-small-mlx`)
- `HOST` (default: `127.0.0.1`)
- `PORT` (default: `8099`)
- `WARMUP_SECONDS` (default: `0.6`)
- `INITIAL_PROMPT` (domain hint terms)
- `MOCK_TRANSCRIBE` (default: `0`; set `1` for CI-style mock transcription)

## Quick self-check

```bash
curl http://127.0.0.1:8099/health
```
