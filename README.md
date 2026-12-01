# SafeAIproj
 Write a tiny HTTP service with a health endpoint and one other endpoint. Then package it so a stranger can run it. 

#File Details:
app.py :This is a starter file for a small Flask web service. It installs cleanly on python:3.12-slim and matches the /health endpoint and port 8000

requirements.txt: It fulfills the pkg for running the flask application using gunicorn pkg.

## Run with Docker

Start: `make up` (or `docker compose up -d --build`)

Check health:
- `docker compose ps` should show the service as `healthy`
- `curl http://localhost:8000/health` should return HTTP 200

Stop: `make down`