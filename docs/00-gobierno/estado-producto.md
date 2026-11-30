# Estado del producto

**Estado:** Vigente
**Última revisión:** 30 de noviembre de 2026
**Dueño:** Producto + Ingeniería

Este documento describe lo que existe hoy en el repositorio y en producción. No describe intenciones. Si una feature no está aquí como `EN PRODUCCIÓN`, no se puede prometer al cliente.

## 1. Resumen

Lixus tiene un núcleo multitenant real y un despliegue productivo con HTTPS. El frontend ya consume la API en login, panel, guards y pantalla de menú; el resto de las pantallas siguen estáticas. Autenticación y menú están implementados en `develop` y pendientes de despliegue a `main`. Pedidos, mesas/QR, cobro y página pública siguen parciales o sin iniciar.

**Foco actual (D-151):** el proyecto está en fase MVP y no tiene operación de venta activa. Todo lo relacionado con negocio, soporte y legal es planificación futura; no debe leerse como una actividad en marcha.

## 2. Estado por área

| Área | Estado | Qué existe | Qué falta para considerarla terminada |
|---|---|---|---|
| Producción y HTTPS | EN PRODUCCIÓN | `https://lixus.coderhivex.com`, Nginx, TLS, RDS, Redis, Docker Compose | Alertas y backups verificados |
| Núcleo multitenant | EN PRODUCCIÓN | Schema `platform`, schema por tenant, aprovisionamiento, `search_path` por transacción, prueba de aislamiento | Rol de base de datos con privilegios mínimos y RLS opcional |
| Administración Lixus | PARCIAL | Crear, listar, ver y verificar tenants; planes; clave `X-Platform-Admin-Key` | JWT con rol Lixus, auditoría por usuario, UI conectada |
| Autenticación | PARCIAL | Login, logout, `/me`, `switch-tenant`, recuperación y restablecimiento implementados en `develop`; cookie `httpOnly` y `Secure` en producción; correo con proveedor de log/no-op | Despliegue a `main`, proveedor de correo real, UI de recuperación, registro, revocación y CSRF |
| Menú | PARCIAL | CRUD, publicación por producto, orden y búsqueda por `ILIKE` implementados en `develop`; pantalla conectada | Imágenes, búsqueda con Elasticsearch (RT-27), despliegue a `main` |
| Mesas y QR | PARCIAL | Listar y crear mesas con token | Sesión QR real, solicitudes persistidas, estados de mesa |
| Pedidos | PARCIAL | Crear, listar y ver pedidos | Líneas, snapshot de precio, total en servidor, cambio de estado, cocina |
| Reservas | PARCIAL | Crear y listar reservas | Disponibilidad, solapamientos, estados, no-show |
| Cobro de pedidos y comprobantes | NO INICIADO | Endpoints base de pago | Pasarela por tenant, webhook firmado, liberar mesa, comprobante |
| Página pública | PARCIAL | Configuración por slug, menú publicado y `is_published` implícito al crear la configuración | Publicar/despublicar de forma explícita, enlace de domicilio (D-155), pantalla conectada y secciones configurables |
| Personal | PARCIAL | Listar y pre-registrar perfiles | Usuario global, membresía, invitación, roles y revocación |
| Suscripciones | NO INICIADO | Modelos y catálogo de planes | Cobro, facturación, vencimiento y reactivación |
| IA | NO INICIADO | Decisiones y diseño | Proveedor, permisos, cuotas y medición |
| Frontend | PARCIAL | Cliente HTTP, login, guards, panel y pantalla de menú conectados a la API; middleware con `/r/{slug}` | Mesas, pedidos, caja, reservas, configuración y página pública conectados; estados de carga y error consistentes |
| CI/CD | EN PRODUCCIÓN | Lint, tests, build, imágenes y despliegue desde `main` | Pruebas de frontend y cobertura mínima |
| Calidad | PARCIAL | Pruebas nuevas de autenticación y menú además de las de aislamiento | Cobertura, pruebas de frontend, idempotencia, rate limiting y permisos |
| Documentación | EN PRODUCCIÓN | Árbol documental, decisiones hasta D-162 y especificaciones P0 | Mantener el estado sincronizado con el código y completar los `POR DEFINIR` |

## 3. Lo que no se puede afirmar hoy

- No hay rate limiting implementado.
- La idempotencia solo cubre el alta de tenant; pedidos y pagos no la aplican.
- No hay CSRF ni revocación de sesión.
- El proveedor de correo es de logging/no-op; no hay proveedor real (PD-23).
- No hay pasarela de pagos.
- No hay índice de búsqueda: Elasticsearch está aprobado en D-162 pero no implementado (RT-27).
- No hay IA.
- El frontend solo llama a la API en login, panel, guards y menú; las demás pantallas son estáticas.
- No hay decisiones legales cerradas: jurisdicción, datos, retención y contratos están diferidos.
- El comprobante y la sesión QR son stubs.

## 4. Implicación comercial

Se puede vender una implantación acompañada y un producto en evolución, pero no se puede prometer autoservicio ni cobro automático de pedidos; las pasarelas están pendientes. Hoy, según D-151, **no se vende**: esta sección describe cómo se venderá cuando el MVP funcione. El primer cliente debe entrar con un alcance cerrado, onboarding asistido y una fecha de entrega por escrito.

## 5. Evidencia

- Backend: `backend/app/*`, migraciones en `backend/migrations/`.
- Frontend: `frontend/src/app/*`.
- Producción: `docker-compose.prod.yml`, `nginx/nginx.conf`, `ops/deploy.sh`, `.github/workflows/ci.yml`.
- Deuda detallada: `07-calidad/deuda-tecnica.md`.
