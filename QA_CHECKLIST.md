# QA Checklist - new_app

## 1) Arranque del entorno

### Backend
- Ir a `new_app/server`
- Configurar `.env` con:
  - `MONGODB_URI`
  - `JWT_SECRET`
  - `JWT_EXPIRES_IN`
  - `PORT` (opcional)
- Ejecutar:
  - `npm install`
  - `npm run start:dev`
- Verificar health:
  - `GET http://localhost:3000/api/health`

### Frontend
- Ir a `new_app/client`
- Configurar `.env` con:
  - `NUXT_PUBLIC_API_BASE=http://localhost:3000`
- Ejecutar:
  - `npm install`
  - `npm run dev`
- Abrir `http://localhost:3001` (o puerto reportado por Nuxt)

## 2) Matriz de pruebas por rol

## Admin
- Login correcto con credenciales admin.
- Menu visible: Historias, Estado, Escenas, Tests, Planner, Upload, Usuarios.
- Usuarios:
  - Crear usuario nuevo.
  - Eliminar usuario existente.
  - Confirmar toast de exito/error.
- Escenas:
  - Crear, editar y eliminar escena.
- Tests:
  - Crear test y luego eliminarlo.
- Planner:
  - Generar plan para estudiante valido.
- Upload:
  - Subir archivo y validar respuesta JSON.

## Teacher
- Login correcto con credenciales teacher.
- Menu visible: Historias, Estado, Escenas, Tests, Planner, Upload.
- Menu NO visible: Usuarios.
- Escenas:
  - Crear/editar/eliminar permitido.
- Tests:
  - Crear y consultar tests permitidos.
- Upload:
  - Subir archivo permitido.

## Student
- Login correcto con credenciales student.
- Menu visible: Historias, Estado, Tests, Planner.
- Menu NO visible: Escenas, Upload, Usuarios.
- Tests:
  - Solo consultar (sin acciones de creacion/eliminacion).
- Planner:
  - Consultar plan propio.

## 3) Casos de seguridad

- Intentar abrir rutas restringidas por URL:
  - `/users` con teacher/student -> redireccion o denegacion.
  - `/uploads` con student -> denegacion.
- Forzar 401 (token invalido o expirado):
  - Debe limpiar sesion.
  - Debe redirigir a `/login`.
  - Debe mostrar toast de sesion expirada.
- Forzar 403 (rol insuficiente):
  - Debe mostrar toast de permisos insuficientes.

## 4) Casos de regresion funcional

- Histories lista y refresco funcionan.
- Status consulta por `studentId` funciona.
- Navegacion principal conserva estado de sesion al recargar.
- Logout limpia token y datos de usuario.

## 5) Criterios de salida

- Build backend y cliente en verde.
- Tests backend (`test` y `test:e2e`) en verde.
- Flujos criticos por rol ejecutados sin bloqueos.
- Manejo de errores 401/403 verificado en UI.
