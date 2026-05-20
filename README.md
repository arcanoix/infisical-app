# Infisical - Docker Compose

Ejecución local de [Infisical](https://infisical.com/) utilizando Docker Compose con PostgreSQL, Redis y volúmenes persistentes.

---

## Requisitos

- [Docker Engine](https://docs.docker.com/engine/install/) 20.10+
- [Docker Compose](https://docs.docker.com/compose/install/) v2+

---

## Estructura del Proyecto

```
.
├── docker-compose.yml   # Orquestación de servicios
├── .env.example         # Plantilla de variables de entorno
└── README.md            # Este archivo
```

---

## Servicios

| Servicio   | Imagen                  | Puerto expuesto | Descripción                  |
|------------|-------------------------|-----------------|------------------------------|
| `infisical`| `infisical/infisical:latest` | `8080`       | Aplicación principal         |
| `db`       | `postgres:15-alpine`    | — (interno)    | Base de datos PostgreSQL     |
| `redis`    | `redis:7-alpine`        | — (interno)    | Caché y colas                |

### Volúmenes Persistentes

| Volumen         | Servicio    | Ruta dentro del contenedor         |
|-----------------|-------------|------------------------------------|
| `postgres_data` | PostgreSQL  | `/var/lib/postgresql/data`         |
| `redis_data`    | Redis       | `/data`                            |

---

## Inicio Rápido

### 1. Configurar variables de entorno

```bash
cp .env.example .env
```

Edita el archivo `.env` y ajusta los valores, especialmente las **claves de seguridad**.

### 2. Generar nuevas claves de seguridad (recomendado)

```bash
# Generar ENCRYPTION_KEY (32 bytes hex)
openssl rand -hex 16

# Generar AUTH_SECRET (32 bytes base64)
openssl rand -base64 32
```

Copia los valores generados en tu archivo `.env`.

### 3. Iniciar los servicios

```bash
docker compose up -d
```

Docker Compose descargará las imágenes, creará los volúmenes y levantará los contenedores en segundo plano.

### 4. Verificar estado

```bash
docker compose ps
```

Todos los servicios deben mostrar el estado `healthy` o `running`.

### 5. Acceder a Infisical

Abre tu navegador y visita:

```
http://localhost:8080
```

> Si cambiaste `INFISICAL_PORT` en el `.env`, usa ese puerto en su lugar.

---

## Variables de Entorno

| Variable           | Descripción                              | Valor por defecto                |
|--------------------|------------------------------------------|----------------------------------|
| `POSTGRES_USER`    | Usuario de la base de datos              | `infisical`                      |
| `POSTGRES_PASSWORD`| Contraseña de la base de datos           | `change_me_strong_password`      |
| `POSTGRES_DB`      | Nombre de la base de datos               | `infisical`                      |
| `INFISICAL_PORT`   | Puerto expuesto en el host               | `8080`                           |
| `SITE_URL`         | URL pública de la aplicación             | `http://localhost:8080`          |
| `ENCRYPTION_KEY`   | Clave de cifrado (hex, 32 bytes)         | *(ver .env.example)*             |
| `AUTH_SECRET`      | Secreto para autenticación (base64, 32 bytes) | *(ver .env.example)*        |

> **⚠️ Importante:** Nunca uses los valores por defecto de `ENCRYPTION_KEY` ni `AUTH_SECRET` en producción.

---

## Comandos Útiles

### Ver logs

```bash
# Todos los servicios
docker compose logs -f

# Solo Infisical
docker compose logs -f infisical

# Solo base de datos
docker compose logs -f db
```

### Detener los servicios

```bash
docker compose down
```

### Detener y eliminar volúmenes (¡pierdes todos los datos!)

```bash
docker compose down -v
```

### Reiniciar un servicio específico

```bash
docker compose restart infisical
```

### Actualizar a la última versión de Infisical

```bash
docker compose pull infisical
docker compose up -d
```

---

## Solución de Problemas

### Los contenedores no inician

Verifica los logs para identificar el error:

```bash
docker compose logs
```

### Error de conexión a la base de datos

Asegúrate de que las variables `POSTGRES_USER`, `POSTGRES_PASSWORD` y `POSTGRES_DB` coincidan en el `.env`. Infisical construye automáticamente la URI de conexión a partir de ellas.

### Puerto 8080 ocupado

Cambia `INFISICAL_PORT` en el `.env`, por ejemplo:

```env
INFISICAL_PORT=3000
```

Luego reinicia:

```bash
docker compose up -d
```

---

## Referencia Docker Run

Si prefieres usar `docker run` en lugar de Docker Compose, el equivalente sería:

```bash
docker run -p 80:8080 \
  -e ENCRYPTION_KEY=f40c9178624764ad85a6830b37ce239a \
  -e AUTH_SECRET="q6LRi7c717a3DQ8JUxlWYkZpMhG4+RHLoFUVt3Bvo2U=" \
  -e DB_CONNECTION_URI="<...>" \
  -e REDIS_URL="<...>" \
  -e SITE_URL="<...>" \
  infisical/infisical:<version>
```

> Se recomienda Docker Compose para gestionar múltiples servicios y volúmenes de forma declarativa.

---

## Documentación Oficial

- [Infisical Docs](https://infisical.com/docs)
- [Infisical Docker Deployment](https://infisical.com/docs/self-hosting/deployment-options/docker-compose)
