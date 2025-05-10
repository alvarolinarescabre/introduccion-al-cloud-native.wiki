# Práctica No.4

### Ahora vamos a crear un **Docker Compose** que construya nuestra imagen, basada en el desarrollo anterior de **Chamo API**.

1. Crear un `docker-compose.yaml` según lo siguiente:

```yaml
services:
  chamo-api:
    build:
      context: ./chamo_api/.
    image: chamo-api
    ports:
      - 8888:8888
```

2. Levantar el **Docker Compose**: `docker compose run`

3. Hacer pruebas en el navegador al `http://localhost:8888`

4. Detener el **Docker Compose** `docker compose down`
