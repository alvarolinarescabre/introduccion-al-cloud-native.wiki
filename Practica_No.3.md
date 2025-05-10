# Práctica No. 3

1. Basado en la [**Counter HREF 10 Sites API - Go Develop**](https://github.com/alvarolinarescabre/huma-counter-href-10-sites)

2. Crear un **Docker Compose** que levante la aplicación en el puerto **8888**

```yaml
services:
  nginx:
    image: chamo-api
    ports:
      - 8888:8888
```

3. Probar la API `http://localhost:8888/docs`

3. Detener el **Docker Compose**. 