# Client (Nuxt + Tailwind + Pinia)

Frontend base del nuevo APIP con Nuxt y estado global en Pinia.

## Stack

- Nuxt
- TailwindCSS
- Pinia

## Ejecutar

```bash
npm install
npm run dev
```

## Variables de entorno

Crear `.env` a partir de `.env.example`:

```bash
cp .env.example .env
```

- `NUXT_PUBLIC_API_BASE`: URL base del backend Nest.

## Flujo implementado

- Sesion con Pinia y persistencia en `localStorage`.
- Login contra `POST /api/auth/login`.
- Consulta de usuario autenticado con `GET /api/users/me`.
- Middleware de rutas:
	- `auth`: requiere sesion
	- `guest`: bloquea rutas de invitado cuando ya hay sesion
	- `admin`: acceso solo admin
	- `editor`: acceso admin/teacher
- Manejo centralizado de errores API:
	- `401`: limpia sesion y redirige a login
	- `403`: notificacion de permisos insuficientes
- Notificaciones globales (toasts) para operaciones CRUD
- Componente de encabezado reutilizable para paginas

## Vistas iniciales

- `/login`: autenticacion
- `/`: dashboard inicial + healthcheck
- `/history`: listado de historias
- `/status`: consulta de estado por studentId
- `/users`: gestion de usuarios (admin)
- `/scenes`: CRUD de escenas (editor)
- `/tests`: gestion y consulta de tests
- `/planner`: consulta y generacion de planes
- `/uploads`: carga de archivos (editor)

## QA

- Guia de validacion por rol y seguridad: `../QA_CHECKLIST.md`
