# Fit Edge Lab · sitio para médicos

Sitio estático en `public/`. Cada push a `main` se publica en Cloudflare Pages (proyecto `fitedgelab`) con `.github/workflows/deploy.yml`.

## Configuración (una sola vez)
1. En Cloudflare: crea un API token con permiso **Cloudflare Pages: Edit** y copia tu **Account ID**.
2. En GitHub: Settings → Secrets and variables → Actions → agrega `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`.
3. El workflow crea el proyecto `fitedgelab` en Pages si todavía no existe.
