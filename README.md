# It Works On My Container 🐳

Thirteen small, copy-paste guides for setting up real projects from scratch. Every one runs with a single `docker compose up --build`, every file is shown in full, and each step tells you exactly what to copy where. No frameworks you don't need, no walls of text.

Each guide lives in its own repo, so you can clone just the one you want.

## The guides

| Guide | What you build |
|---|---|
| [fastapi-postgres](https://github.com/7thQuark/fastapi-postgres) | A small task API (list, add, delete) in FastAPI, with request validation and free interactive docs at `/docs`. (Python · FastAPI · PostgreSQL) |
| [go-postgres](https://github.com/7thQuark/go-postgres) | The same task API with no framework, just Go's standard library router, built into a tiny multi-stage image. (Go · net/http · PostgreSQL) |
| [node-express-mongodb](https://github.com/7thQuark/node-express-mongodb) | The same task API in JavaScript, storing tasks as documents instead of table rows. (Node · Express · MongoDB) |
| [nginx-reverse-proxy](https://github.com/7thQuark/nginx-reverse-proxy) | Put Nginx in front of an app so it's served on a clean port, with the app itself hidden from the outside. |
| [flask-mariadb](https://github.com/7thQuark/flask-mariadb) | The same task API in Flask, with a real database wired in through Docker Compose. (Python · Flask · MariaDB) |
| [redis-job-queue](https://github.com/7thQuark/redis-job-queue) | A web endpoint that queues slow jobs in Redis and a separate worker that processes them. The pattern behind most background-job systems. |
| [websocket-chat](https://github.com/7thQuark/websocket-chat) | A live chat room in one small Node server and one HTML page. Open two tabs and talk to yourself. |
| [static-site-nginx](https://github.com/7thQuark/static-site-nginx) | A plain HTML/CSS site served by Nginx, with compression, caching and a custom 404 page. |
| [python-cron-job](https://github.com/7thQuark/python-cron-job) | A script that runs on a schedule inside a container and saves its results to SQLite. |
| [discord-bot-python](https://github.com/7thQuark/discord-bot-python) | A Discord bot with a couple of commands, from creating it in the developer portal to running it. |
| [github-actions-ci](https://github.com/7thQuark/github-actions-ci) | Tests for a small app, plus a GitHub Actions workflow that runs them and builds the image on every push. |
| [jwt-auth-api](https://github.com/7thQuark/jwt-auth-api) | Sign-up, login and protected routes with hashed passwords and JWT tokens. |
| [uptime-monitor](https://github.com/7thQuark/uptime-monitor) | Uptime Kuma in Docker to watch your sites and servers, with tips for machines on a Tailscale network. |

## What you need

- [Docker](https://docs.docker.com/get-docker/) with Compose (`docker compose version` should work)
- A terminal and a text editor

## How each guide works

1. Make the folder.
2. Copy each file in, step by step. Every step says what the file does.
3. Run the one command.
4. Try it with the test commands at the end.
5. Clean up with `docker compose down -v`.

Or skip the typing: clone the guide's repo, and every file is already there.
