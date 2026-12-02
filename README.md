# Estela-Deploy

Despliegue Docker de la solución Estela (backend + frontend + base de datos).

## Estructura esperada

Coloca este repo junto a `Estela-Core` y `Estela-Store`, o clónalos dentro/adyacente según prefieras. El `docker-compose.yml` usa:

```text
./Estela-Core
./Estela-Store
```

Ejemplo:

```text
Estela/
  Estela-Deploy/
    docker-compose.yml
    .env.example
    README.md
  Estela-Core/
  Estela-Store/
```

## Ejecución

Desde `Estela-Deploy/`:

```powershell
Copy-Item .env.example .env
docker compose up -d --build
```

## Verificación

- Frontend: http://localhost:8081
- API health: http://localhost:8080/actuator/health
- API productos: http://localhost:8080/api/products

## Notas

- Las credenciales en `.env.example` son solo para demo local. Cámbialas antes de cualquier despliegue real.
- El seed demo se controla con `APP_SEED_ENABLED` y se desactiva automáticamente con perfil `prod` en la API.
- CORS se configura con `APP_CORS_ALLOWED_ORIGINS`.
- Si cambias `CORE_PORT`, revisa `Estela-Store/assets/app.js` (`API`) y CORS.
