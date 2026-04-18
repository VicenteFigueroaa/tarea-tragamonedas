# Dashboard Reportería Inventario

Dashboard de gestion FinOps multi-nube (Azure/GCP) con:

- Frontend y backend en Next.js (App Router)
- Modelo Prisma (referencia de esquema)

## Arquitectura del proyecto

```text
DashboardReportesInventario/
  docs/
  prisma/
  public/
  src/
    app/
    components/
    lib/
    middleware.ts
  .env.example
  package.json
  package-lock.json
  tailwind.config.ts
  tsconfig.json
```
## Stack tecnico

- Node.js + npm
- Next.js `16.1.6`
- ⚠️ React `18.3.1` (ver nota de compatibilidad abajo)
- TypeScript
- Tailwind + Tremor
- Prisma (schema y cliente)

## ⚠️ Nota de compatibilidad React / Tremor

El proyecto utiliza Tremor, que actualmente solo es compatible con React 18.

Aunque el `package.json` puede indicar versiones mas nuevas, si se instala con React 19 se producira un error de dependencias (`ERESOLVE`).

Esto ocurre porque en algunos entornos originales habia dependencias ya instaladas y no se resolvieron nuevamente desde cero.

👉 Por lo tanto, para asegurar una instalacion limpia y consistente, se debe instalar React 18 explicitamente.

## Requisitos previos

1. Node.js `>= 20.9.0` (por dependencia de Next.js 16)
2. npm `>= 10`


## Instalacion

Desde la raiz del proyecto clonado (`DashboardReportesInventario`) ejecuta:

```bash
npm install react@18.3.1 react-dom@18.3.1
npm install
```

Esto asegura compatibilidad con Tremor y evita errores de resolucion de dependencias.

## Variables de entorno

La app usa estas variables:

| Variable | Requerida | Uso |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Si | URL del proyecto Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Si | Key anon para consultas y auth |
| `DATABASE_URL` | Solo si usas Prisma/migraciones | Conexion Postgres |
| `NODE_TLS_REJECT_UNAUTHORIZED` | No (solo local) | Si vale `0`, desactiva validacion TLS (no usar en prod) |

### Archivo recomendado (`.env.local`)

Partiendo desde plantilla:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://TU-PROYECTO.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=TU_SUPABASE_ANON_KEY

# Opcional:
# NODE_TLS_REJECT_UNAUTHORIZED=0
```

## Ejecucion

Para iniciar el proyecto en local:

```bash
npm run dev
```

Abrir en `http://localhost:3000`.

## Flujo de autenticacion

- Login en `/login` via `POST /api/login`
- Se guarda cookie `auth_token` (httpOnly)
- `middleware.ts` protege todas las rutas excepto login, api y assets
- Logout via `POST /api/logout`

## Rutas principales

- `/` Dashboard general
- `/tendencias` Analitica historica
- `/historico` Tabla con filtros + descarga de reportes
- `/gestion` Estado operativo por cliente
- `/cliente/[id]` Vista detallada por cliente (actual o historica por `reporteId`)
- `/inventario` Explorador de VMs/Discos
- `/login` Acceso

## Base de datos y notas importantes

La app consulta Supabase directamente (no Prisma) para tablas:

- `Proveedor`
- `Cliente`
- `Proyecto`
- `Reporte`
- `DetalleVM`
- `DetalleDisco`
- `DetalleCompromiso`

Nota: `prisma/schema.prisma` sirve como base de referencia, pero la app usa columnas adicionales en runtime (ej. `archivoUrl`, metricas de respaldo).

## Estructura relevante

```text
DashboardReportesInventario/
  prisma/schema.prisma
  src/
    app/
      api/login/route.ts
      api/logout/route.ts
      cliente/[id]/page.tsx
      gestion/page.tsx
      historico/page.tsx
      inventario/page.tsx
      login/page.tsx
      page.tsx
      tendencias/page.tsx
    components/
    lib/supabase.ts
    middleware.ts
```

## Troubleshooting rapido

- Error `Faltan las variables de entorno de Supabase`:
  - Revisa `.env.local` y reinicia `npm run dev`.
- Login falla siempre:
  - Verifica usuario/password en Supabase Auth.
- Historico sin datos:
  - Revisa que existan registros en `Reporte`.
- Errores SSL/TLS en entorno corporativo:
  - Solo en local, prueba `NODE_TLS_REJECT_UNAUTHORIZED=0`.
  - No usar eso en produccion.

## Recomendaciones de seguridad

- No subir secretos reales a git (`.env*` ya esta ignorado).
- Evitar keys hardcodeadas en scripts; usar variables de entorno o secretos del runtime.
- Usar HTTPS y `secure cookies` en produccion.
