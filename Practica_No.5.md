# Práctica No.5

1. Basado en el desarrollo de [fantasy library](https://github.com/alvarolinarescabre/fantasy-library-fastapi), hacer un **Docker Compose** dónde tenga una **MongoDB** y se comunique con la app.

2. Creamos un `docker-compose.yaml` con lo siguiente:

```yaml
services:
  # Application service
  web:
    build:
      context: ./fantasy-library-fastapi/.
      args:
        requirements_file: requirements.txt
    stdin_open: true
    tty: true
    ports:
      - "8000:8000"
    environment:
      DB_URL: mongodb://root:root@mongodb/fantasy_library?authSource=admin
    depends_on:
      - mongodb
    restart: always
    networks:
      - app-network
    healthcheck: 
      test: ["CMD", "curl", "-f", "http://localhost:8000/"] 
      interval: 10s 
      timeout: 5s 
      retries: 5 
      start_period: 5s

  # MongoDB Database
  mongodb:
    image: mongo:latest
    ports:
      - '27017:27017'
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: root
      MONGO_INITDB_DATABASE: fantasy_library
    volumes:
      - mongo_data:/data/db
      - ./fantasy-library-fastapi/mongo-entrypoint:/docker-entrypoint-initdb.d
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mongo_data:
```

3. Ejecutamos `docker compose up`

4. Navegamos en `http://localhost:8000/docs` y revisamos que funciona el API

5. Cree dos libros que quiera con el método **POST** 

6. Consulte todos los libros creados

7. Consulte un libro creado

8. Elimine uno de los libros creados

9. Detenemos el **Docker Compose** `docker compose down`

**NOTA**: Información del Login de la API:

- User: `chamo`
- Password: `chamo`

