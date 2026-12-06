# Centro Médico San Gabriel — sitio, backend y recepción

Aplicación Node.js + PostgreSQL con sitio público, recepción privada y almacenamiento cifrado de preconsultas.

## Incluye

- Sitio web responsive con diseño glass.
- Formulario público conectado a `POST /api/preconsultas`.
- PostgreSQL y cifrado AES-256-GCM de los datos personales y de salud antes de guardarlos.
- Panel privado de recepción en `/admin`.
- Inicio/cierre de sesión con cookie HttpOnly, SameSite Strict y vencimiento de 8 horas.
- Búsqueda por nombre, DNI, teléfono, correo o profesional.
- Filtros y estados: nueva, en revisión, contactado y cerrada.
- Límite de intentos de inicio de sesión, rate limit general y cabeceras de seguridad.

## Requisitos

- Node.js 20 o superior.
- PostgreSQL.

## Ejecutar localmente

```bash
cp .env.example .env
npm install
```

Generá claves seguras:

```bash
openssl rand -hex 32
openssl rand -base64 48
```

- Primer resultado: `DATA_ENCRYPTION_KEY` (64 caracteres hexadecimales).
- Segundo resultado: `SESSION_SECRET`.
- Definí `ADMIN_PASSWORD` con una contraseña única de al menos 14 caracteres.
- Completá `DATABASE_URL`.

Iniciá el sistema:

```bash
npm run dev
```

Sitio público: `http://localhost:3000`
Panel de recepción: `http://localhost:3000/admin`

La tabla y la columna de estado se crean/actualizan al iniciar el servidor.

## API

- `POST /api/preconsultas`: crea una preconsulta; requiere consentimiento.
- `POST /api/admin/login`: inicia sesión de recepción.
- `GET /api/admin/session`: verifica sesión.
- `POST /api/admin/logout`: cierra sesión.
- `GET /api/admin/preconsultas`: lista solicitudes con sesión válida.
- `PATCH /api/admin/preconsultas/:id`: actualiza estado con sesión válida.
- `GET /api/health`: estado técnico del servidor.

## Despliegue

En Render:
- Build command: `npm install`.
- Start command: `npm start`.
- Crear una base PostgreSQL y configurar `DATABASE_URL`.
- Configurar `NODE_ENV=production`, `DATA_ENCRYPTION_KEY`, `SESSION_SECRET`, `ADMIN_PASSWORD` y `ALLOWED_ORIGINS` como variables privadas.
- Configurar `DATABASE_SSL=true` y `TRUST_PROXY=true` si el proveedor lo requiere.
- Activar HTTPS y copias de seguridad cifradas en PostgreSQL.

## Seguridad y privacidad

Este proyecto es una base técnica, no una certificación de cumplimiento legal ni una historia clínica electrónica. Los datos de salud son sensibles. Antes de recibir pacientes reales, validar consentimiento y política de privacidad, responsables y permisos de acceso, conservación/eliminación, copias de seguridad y respuesta ante incidentes. No usar el formulario para urgencias.

No subir `.env`, contraseñas, claves, credenciales ni datos reales de pacientes. La clave de cifrado debe guardarse separada de la base de datos: perderla impide descifrar solicitudes existentes.

## Datos del sitio a verificar

El frontend recibido muestra teléfono `0345 429-2881`, dirección `Ramírez 132, Concordia` y horarios de lunes a viernes de 10 a 12 y de 17 a 19. Confirmar que estén vigentes, al igual que matrículas, profesionales y textos, antes de publicar.
