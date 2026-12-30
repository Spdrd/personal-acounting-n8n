# personal-acounting-n8n

Automatizaciones en n8n para el proyecto de contabilidad personal.

## Arrancar

Requiere Docker.

1. Si no existe `.env`, copia `.env.example` como `.env` y define `N8N_ENCRYPTION_KEY`.
2. Ejecuta `docker compose up -d`.
3. Abre http://localhost:5678 y crea el usuario administrador.

Para detenerlo: `docker compose down`. No uses `-v`: borra todos los datos de n8n.

## Guardar los workflows en git

n8n guarda los workflows en su base de datos, no en esta carpeta. Para versionarlos:

```
docker compose exec n8n n8n export:workflow --backup --output=/workflows/
```

Para importarlos:

```
docker compose exec n8n n8n import:workflow --separate --input=/workflows/
```

Antes de hacer commit, revisa los JSON: los datos fijados (pinned data) y los
valores escritos a mano en los nodos también se exportan. No subas credenciales.
