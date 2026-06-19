# APIP New App

Estructura base modernizada con capas separadas:

- `client`: Nuxt 3/4 + Tailwind + Pinia
- `server`: NestJS + MongoDB Atlas

## Estructura

- `client`
  - `app`: entrada UI
  - `stores`: estado global con Pinia
  - `assets/css`: estilos con Tailwind
- `server/src`
  - `domain`: tipos y reglas de dominio
  - `application`: casos de uso
  - `presentation`: controladores HTTP
  - `infrastructure`: configuración e integraciones externas

## Ejecutar

### Cliente

```bash
cd client
npm install
npm run dev
```

### Servidor

```bash
cd server
cp .env.example .env
npm install
npm run start:dev
```

## Variables necesarias

- `MONGODB_URI`: cadena de conexión MongoDB Atlas
- `PORT`: puerto API (por defecto 3001)
