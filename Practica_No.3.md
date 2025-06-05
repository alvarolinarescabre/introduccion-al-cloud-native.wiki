# Práctica No. 3

1. Basado en la [**Counter HREF 10 Sites API - JavaScript Develop**](https://github.com/alvarolinarescabre/fastify-counter-href-10-sites)

2. Crear la imagen **Docker**

3. Crear un **Docker Compose** que levante la aplicación en el puerto **8080**

```yaml
services:
  chamo-api:
    build: 
      context: ./app/
    image: chamo-api
    ports:
      - 8080:8080
```

4. Probar la API `http://localhost:8080/docs`

5. Detener el **Docker Compose**. 

