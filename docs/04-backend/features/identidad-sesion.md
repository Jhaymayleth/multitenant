# Feature: identidad y sesión

**Estado:** PARCIAL (API completa en `develop`; UI de recuperación pendiente)
**Dueño:** Ingeniería
**Decisiones:** D-105, D-106
**Documento frontend:** `05-frontend/features/identidad-sesion.md`
**Especificación de la feature:** [`05-frontend/identidad-api.md`](../../05-frontend/identidad-api.md) (BL-02)

## 1. Objetivo

Dar acceso seguro al panel del restaurante y a la administración de Lixus, con sesión en cookie `httpOnly` y tenant resuelto en el servidor.

## 2. Alcance

- Login con correo y contraseña.
- Logout.
- Consulta del usuario actual.
- Cambio de tenant.
- Recuperación y restablecimiento de contraseña por código de un solo uso.
- Registro de cliente (pendiente).
- Verificación de correo para empleados (pendiente).
- Google para clientes (previsto).

## 3. Reglas de negocio

| ID | Regla |
|---|---|
| RN-111 | El login falla con mensaje genérico. |
| RN-112 | El tenant y la membresía se revalidan en cada petición. |
| RN-113 | Un empleado desactivado no puede operar. |
| RN-114 | Cambiar de tenant emite un token nuevo. |
| RN-115 | El token no se guarda en `localStorage`. |
| RN-116 | La cookie es `httpOnly` y `Secure` en producción. |

## 4. API

| Método | Ruta | Estado |
|---|---|---|
| POST | `/auth/login` | Implementado |
| POST | `/auth/logout` | Implementado |
| GET | `/auth/me` | Implementado (nombre, tenant, rol y permisos) |
| POST | `/auth/switch-tenant` | Implementado |
| POST | `/auth/register` | No existe |
| POST | `/auth/forgot-password` | Implementado |
| POST | `/auth/reset-password` | Implementado |

## 5. Datos

- `platform.users`: identidad global, hash y estado.
- `platform.tenant_memberships`: rol y estado.
- `platform.verification_codes`: códigos de un solo uso.
- Redis: revocación y rate limiting (pendiente).

## 6. Criterios de aceptación

- [ ] Login correcto emite cookie y permite acceder al panel.
- [ ] Login incorrecto no revela si el correo existe.
- [ ] Sin cookie, una ruta privada responde 401.
- [ ] Con cookie de A, una ruta de B responde 403.
- [ ] Logout invalida la sesión de verdad.
- [ ] Un empleado desactivado pierde acceso.
- [ ] Cambio de tenant emite cookie nueva y valida membresía.
- [ ] Recuperación de contraseña funciona por correo.

## 7. Brechas actuales

- Sin CSRF.
- Sin revocación de JWT.
- Sin registro de clientes ni verificación de correo para empleados.
- Proveedor de correo real pendiente (PD-23); hoy envía por log o no-op.
- Sin despliegue de estos cambios a `main`.

## 8. Dependencias

- Correo transaccional.
- Rate limiting.
- Auditoría.
