# Setup Guide (Dev & Deployment)

This page describes how to set up the project locally or deploy it to a production server.

---

## Prerequisites

* Python 3.10+
* Docker & Docker Compose
* AWS Account with:

  * Bedrock access (Claude Sonnet)
  * S3 bucket (read/write enabled)

---

## Local Development

```bash
git clone https://github.com/Nidhish-Balasubramanya/AI-Powered-Pharmacovigilance-via-Literature-Monitoring
cd pharmacovigilance-app

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run backend locally:

```bash
cd 5_rest_api
uvicorn main:app --reload --port 8000
```

Run frontend locally:

```bash
cd 6_streamlit
streamlit run app.py
```

---

## Dockerized Deployment

```bash
docker-compose up --build -d
```

This brings up:

* Streamlit app (frontend)
* FastAPI app (backend)
* NGINX reverse proxy (with optional HTTPS)

---

## Environment Variables

Set in `.env` or Docker config:

* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `AWS_DEFAULT_REGION`
* `S3_BUCKET`

---

## Certificates (HTTPS)

Place your `.pem` and `.key` files in `nginx/certs/`
Then update `nginx.conf` to enable `listen 443 ssl;`

---

## Logs & Monitoring

To see logs:

```bash
docker compose logs -f
```