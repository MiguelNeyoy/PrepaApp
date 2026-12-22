# GitHub

## Primer push

El repo se debe publicar sin dependencias, builds ni secretos. El `.gitignore` excluye:

- `node_modules/`
- `dist/`
- `src-tauri/target/`
- `.env*` excepto `.env.example`
- `keys`

Flujo recomendado:

```bash
git init
git add .
git commit -m "Initial project import"
gh repo create app-titulacion --private --source=. --remote=origin --push
```

## Trabajo diario

```bash
git status
git add .
git commit -m "Describe el cambio"
git push
```

## Mantener activo el proyecto de Supabase

El workflow [`.github/workflows/keepalive.yml`](../.github/workflows/keepalive.yml) realiza una lectura mínima del catálogo `preparatorias` cada dos días (`23 13 */2 * *`, en un minuto fuera de hora pico en UTC). No escribe ni expone datos personales y usa la llave pública del proyecto (`SUPABASE_PUBLISHABLE_KEY` o `SUPABASE_ANON_KEY`), nunca `SUPABASE_SERVICE_ROLE_KEY`.

Después de subir este cambio a la rama predeterminada (`main`), configura estos *Actions secrets* en GitHub: **Settings → Secrets and variables → Actions → New repository secret**.

| Secreto | Valor |
| --- | --- |
| `SUPABASE_URL` | La URL del proyecto, por ejemplo `https://tu-proyecto.supabase.co` |
| `SUPABASE_PUBLISHABLE_KEY` | El mismo valor que `VITE_SUPABASE_PUBLISHABLE_KEY` de tu `.env.local` (también se acepta `SUPABASE_ANON_KEY` como respaldo) |

Para comprobarlo de inmediato, abre **Actions → Supabase Keepalive → Run workflow**.

Notas importantes:
- Si faltan los secretos o Supabase responde con un código distinto de `HTTP 200`, el workflow falla explícitamente (`exit 1`) para que GitHub envíe la notificación por correo (verifica **Settings → Notifications → Actions → Email** → *Send notifications for failed workflows only*).
- En repositorios públicos, GitHub desactiva automáticamente los workflows programados (`schedule`) tras **60 días sin actividad** en el repositorio sin enviar correo de error; para evitarlo, mantén actividad periódica o complementa con un monitor externo gratuito (por ejemplo `cron-job.org` o `Healthchecks.io`).

## Antes de hacer publico el repo

- Confirmar que los archivos SQL no contienen datos personales.
- Confirmar que los Excel incluidos son plantillas institucionales sin datos reales.
- Revisar historiales de Git si alguna vez se agrego `.env.local`.
- Mantener `SUPABASE_SERVICE_ROLE_KEY` fuera del cliente y fuera de Git.
