# Práctica No.4

> Ahora vamos a crear un **Docker Compose** que construya nuestra imagen, basada en el desarrollo anterior de **Chamo API**.

1. Eliminamos el `build` anterior: `docker rmi -f chamo-api:latest`

2. Crear un `docker-compose.yaml` según lo siguiente:

```yaml
services:
  chamo-api:
    build:
      context: ./chamo_api/.
    image: chamo-api
    ports:
      - 8888:8888
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8888/healthcheck"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 5s
```

3. Levantar el **Docker Compose**: `docker compose run`

4. Hacer pruebas en el navegador al `http://localhost:8888`

5. Detener el **Docker Compose** `docker compose down`
