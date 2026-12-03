# Tiny HTTP service

Requires Docker with the Compose plugin. From this folder, start it with.:

```sh
docker compose up --build -d
```

The service listens at <http://localhost:8000>. Check health with:

```sh
curl http://localhost:8000/health
```

You should get `{"status": "ok"}`. The root endpoint at <http://localhost:8000/> returns a hello message. Compose restarts the container automatically if it exits; inspect status with `docker compose ps` and stop it with `docker compose down`.
