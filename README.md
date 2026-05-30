# 🤖 Hermes AI Agent en DOCKER: Crea tu propio Agente de IA Autónomo 🚀🧠

Guía para desplegar **Hermes AI Agent** usando Docker Compose, con soporte para Dashboard web, TUI interactivo y bot de Telegram.

## 📋 Requisitos previos

- [Docker](https://docs.docker.com/get-docker/) >= 20.10
- [Docker Compose](https://docs.docker.com/compose/install/) >= 2.0
- Token de bot de Telegram (obtenido desde [@BotFather](https://t.me/BotFather))
- Tu ID de usuario de Telegram (obtenido desde [@userinfobot](https://t.me/userinfobot))

## 🚀 Inicio rápido

### 1. Clonar o crear el archivo `docker-compose.yml`

```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:latest
    container_name: hermes
    restart: unless-stopped
    command: gateway run
    ports:
      - "8642:8642"   # Puerto API / Dashboard
      - "9119:9119"   # Puerto secundario
    volumes:
      - ~/.hermes:/opt/data
    environment:
      - HERMES_DASHBOARD=1
      - HERMES_DASHBOARD_TUI=1
      - GATEWAY_ALLOW_ALL_USERS=false
      - TELEGRAM_ALLOWED_USERS=TU_ID_DE_TELEGRAM
      - TELEGRAM_BOT_TOKEN=TU_TOKEN_DE_BOTFATHER
```

### 2. Configurar las variables de entorno

Edita el `docker-compose.yml` y reemplaza los valores sensibles:

| Variable | Descripción | Ejemplo |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Token obtenido desde [@BotFather](https://t.me/BotFather) | `123456:ABC-DEF...` |
| `TELEGRAM_ALLOWED_USERS` | Tu ID numérico de Telegram ([@userinfobot](https://t.me/userinfobot)) | `987654321` |
| `GATEWAY_ALLOW_ALL_USERS` | Permite acceso a cualquier usuario de Telegram | `true` / `false` |
| `HERMES_DASHBOARD` | Activa el Dashboard web | `1` = activado |
| `HERMES_DASHBOARD_TUI` | Activa el chat interactivo en el Dashboard | `1` = activado |

> ⚠️ **Nunca subas tu `TELEGRAM_BOT_TOKEN` a un repositorio público.** Usa un archivo `.env` (ver sección más abajo).

### 3. Levantar el servicio

```bash
docker compose up -d
```

### 4. Verificar que está corriendo

```bash
docker compose ps
docker compose logs -f hermes
```

## 🔐 Uso recomendado con archivo `.env`

Para evitar exponer credenciales en el `docker-compose.yml`, crea un archivo `.env` en la misma carpeta:

```env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
TELEGRAM_ALLOWED_USERS=987654321
```

Luego actualiza el `docker-compose.yml` para referenciarlos:

```yaml
environment:
  - HERMES_DASHBOARD=1
  - HERMES_DASHBOARD_TUI=1
  - GATEWAY_ALLOW_ALL_USERS=false
  - TELEGRAM_ALLOWED_USERS=${TELEGRAM_ALLOWED_USERS}
  - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
```

Añade `.env` a tu `.gitignore`:

```bash
echo ".env" >> .gitignore
```

## 🌐 Acceso al Dashboard

Una vez en marcha, accede al dashboard desde tu navegador:

```
http://localhost:8642
```

Si el TUI está habilitado (`HERMES_DASHBOARD_TUI=1`), podrás chatear directamente desde el navegador.

## 📂 Persistencia de datos

Los datos del agente se almacenan en `~/.hermes` en tu máquina host, mapeado a `/opt/data` dentro del contenedor. Esto garantiza que la configuración y el estado persistan entre reinicios.

```bash
# Ver los datos almacenados
ls ~/.hermes
```

## 🛑 Gestión del servicio

```bash
# Detener el servicio
docker compose down

# Reiniciar
docker compose restart hermes

# Ver logs en tiempo real
docker compose logs -f hermes

# Actualizar la imagen
docker compose pull
docker compose up -d
```

## 🔧 Puertos

| Puerto | Uso |
|---|---|
| `8642` | Dashboard web y API principal |
| `9119` | Puerto secundario / métricas |

Asegúrate de que estos puertos estén disponibles en tu sistema y, si expones el servicio externamente, protégelos con un proxy inverso (nginx, Caddy, Traefik) y autenticación.
