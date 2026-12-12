# Proyecto Docker

## Objetivo

Se ha generado una arquitectura completa basada en Docker para una API de calculadora conectada a una base de datos PostgreSQL, aplicando buenas prácticas de seguridad, optimización de caché y versiones fijas.

## Descripción

Este proyecto se ejecuta dentro de un contenedor Docker para mantener un entorno
reproducible y facilitar su ejecución en otros equipos.

## Librerías y dependencias

- No se identificaron librerías concretas en la descripción. Revise `requirements.txt` o los archivos de dependencias del proyecto.

> La lista anterior incluye únicamente librerías reconocidas en la descripción
> proporcionada. Confirme las dependencias y sus versiones en el archivo
> `requirements.txt`, `pyproject.toml` o equivalente.

## Requisitos previos

- Docker Desktop instalado y en ejecución.
- Los archivos `Dockerfile` y `docker-compose.yml` incluidos en este paquete.
- Si la aplicación requiere variables de entorno, configurar sus valores antes
  de iniciar el contenedor. No incluir contraseñas ni claves directamente en la imagen.

## Ejecución con Docker

1. Descomprima el paquete.
2. Abra una terminal en la carpeta que contiene el `Dockerfile`.
3. Construya la imagen:

   ```bash
   docker build -t mi-aplicacion .
   ```
4. Ejecute el contenedor. Ajuste el puerto y las variables de entorno según la aplicación:

   ```bash
   docker run --rm -p 7860:7860 --name mi-contenedor mi-aplicacion
   ```
5. Abra `http://localhost:7860` si la aplicación expone una interfaz web en ese puerto.

## Ejecución con Docker Compose

Desde la carpeta del proyecto ejecute:

```bash
docker compose up --build
```

Para ejecutarlo en segundo plano:

```bash
docker compose up --build -d
```

Para detener y retirar los contenedores:

```bash
docker compose down
```

## Comandos adicionales

**Construye la imagen de Docker para la API de la calculadora.**

```bash
docker build -t calculadora-api .
```

**Levanta tanto la base de datos como la API utilizando Docker Compose y el archivo .env.**

```bash
docker compose up --build
```

**Muestra los contenedores que se encuentran corriendo actualmente.**

```bash
docker ps
```

**Permite visualizar los registros de ejecución de la aplicación.**

```bash
docker logs <nombre_o_id_del_contenedor>
```

## Configuración Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      - db
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "5432:5432"
```

## Archivos incluidos

- `Dockerfile`: instrucciones para construir la imagen.
- `.dockerignore`: archivos excluidos del contexto de construcción.
- `docker-compose.yml`: configuración para ejecutar los servicios.
- `README.md`: documentación de propósito, dependencias y ejecución.
