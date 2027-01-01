# Seedr Cloud Bot

Automated Python worker that monitors a Seedr cloud account, streams completed files to Google Drive via a webhook using resumable uploads, and cleans up processed items — packaged with Docker and a lightweight Flask health endpoint.

## Features

- **Automated Folder Polling** — Periodically checks Seedr folders on a configurable interval (`CHECK_INTERVAL`).
- **Resumable Streaming Uploads** — Streams files directly to Google Drive via a webhook (`GDRIVE_WEBHOOK_URL`) without filling local disk.
- **Automatic Cleanup** — Removes files and folders from Seedr after successful upload.
- **Health Check Endpoints** — Exposes `/` and `/health` via Flask for container / cloud deployment monitoring.
- **Docker Ready** — Ships with a minimal `python:3.11-slim` Dockerfile exposing port `8080`.

## Project Structure

```text
seedr-cloud-bot/
├── main.py             # Seedr watcher, streaming uploader & Flask health server
├── requirements.txt    # Python dependencies (requests, flask, gunicorn)
├── Dockerfile          # Container image definition
├── .env.example        # Sample environment configuration
└── .gitignore          # Python cache ignores
```

## Configuration

Set the following environment variables before running the service (see `.env.example`):

| Variable | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `SEEDR_EMAIL` | Yes | — | Seedr account email address |
| `SEEDR_PASS` | Yes | — | Seedr account password |
| `GDRIVE_WEBHOOK_URL` | Yes | — | Google Apps Script / Drive upload webhook endpoint |
| `CHECK_INTERVAL` | No | `15` | Polling interval in seconds |
| `PORT` | No | `8080` | Port for the Flask health server |

> **Security Note:** Always supply credentials via environment variables or your hosting platform's secret manager. Never commit real passwords or webhook URLs to source control.

## Running Locally

```bash
pip install -r requirements.txt

export SEEDR_EMAIL="your-email@example.com"
export SEEDR_PASS="your-password"
export GDRIVE_WEBHOOK_URL="https://script.google.com/macros/s/YOUR_DEPLOY_ID/exec"
export CHECK_INTERVAL=15
export PORT=8080

python main.py
```

## Running with Docker

```bash
docker build -t seedr-cloud-bot .

docker run -d \
  --name seedr-cloud-bot \
  -p 8080:8080 \
  -e SEEDR_EMAIL="your-email@example.com" \
  -e SEEDR_PASS="your-password" \
  -e GDRIVE_WEBHOOK_URL="https://script.google.com/macros/s/YOUR_DEPLOY_ID/exec" \
  -e CHECK_INTERVAL=15 \
  seedr-cloud-bot
```

Check health:

```bash
curl http://localhost:8080/health
```

## Maintained By

**SB Technolagia** — [@sbtechnolagia-pixel](https://github.com/sbtechnolagia-pixel) · [sbtechnolagia@gmail.com](mailto:sbtechnolagia@gmail.com)
