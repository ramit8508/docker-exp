# Full-Stack React + Node.js (Dockerized)

Production-ready full-stack starter with:
- React (Vite) frontend
- Express API backend
- Docker multi-stage builds for optimized images
- Nginx reverse proxy for SPA + `/api` routing

## Folder structure

```
.
├─ apps/
│  ├─ web/                # React frontend
│  │  ├─ src/
│  │  ├─ Dockerfile
│  │  ├─ nginx.conf
│  │  └─ package.json
│  └─ api/                # Node/Express backend
│     ├─ src/
│     │  ├─ routes/
│     │  └─ index.js
│     ├─ Dockerfile
│     ├─ .env.example
│     └─ package.json
├─ docker-compose.yml      # Production stack
├─ docker-compose.dev.yml  # Dev stack with hot reload
└─ README.md
```

## Run in production mode

```bash
docker compose up --build
```

- App: http://localhost
- API health: http://localhost/api/health

## Run in development mode

```bash
docker compose -f docker-compose.dev.yml up
```

- Web (Vite): http://localhost:5173
- API: http://localhost:4000

## Build images only

```bash
docker compose build
```

## Stop containers

```bash
docker compose down
```
