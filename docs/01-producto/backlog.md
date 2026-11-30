# Backlog priorizado

**Estado:** Vigente
**Última revisión:** 27 de noviembre de 2026
**Dueño:** Producto

Prioridad: **P0** bloquea al primer cliente que paga; **P1** necesario para operar con comodidad; **P2** mejora o expansión.

Estados: **IMPLEMENTADO** = código terminado en `develop`, pendiente de despliegue a `main`; **PARCIAL** = parte del alcance resuelta; **NO INICIADO** = sin código.

## P0 — Primer cliente que paga

| ID | Feature | Resultado esperado | Estado | Depende de |
|---|---|---|---|---|
| BL-01 | Frontend conectado | Login, panel, guards y cliente HTTP; ver [especificación](../05-frontend/cliente-api.md) | IMPLEMENTADO | — |
| BL-02 | Identidad y sesión | Login, logout, guards y recuperación; ver [especificación](../05-frontend/identidad-api.md) | PARCIAL · API y guards listos; falta UI de recuperación/verificación | BL-01 |
| BL-03 | Menú | CRUD completo y publicación; ver [especificación](../05-frontend/menu-api.md) | IMPLEMENTADO · faltan imágenes y búsqueda ES | BL-01 |
| BL-04 | Pedidos | Líneas, total en servidor y estados; ver [especificación](../05-frontend/pedidos-api.md) | NO INICIADO · especificación lista | BL-03 |
| BL-05 | Mesas y QR | Panel con colores y etiquetas, sesión y solicitudes; ver [especificación](../05-frontend/mesas-qr-api.md) | NO INICIADO · especificación lista | BL-03 |
| BL-06 | Página pública | Menú, información y publicación; ver [especificación](../05-frontend/sitio-publico-api.md) | PARCIAL · configuración y menú público listos; falta publicación explícita | BL-03 |
| BL-07 | Onboarding | Alta verificada y acceso del CEO | PARCIAL | BL-02 |
| BL-08 | Aislamiento | Pruebas negativas entre tenants; ver [especificación](../07-calidad/aislamiento.md) | PARCIAL · especificación lista | — |
| BL-09 | Errores y validación | Mensajes comprensibles y request_id | PARCIAL · el cliente normaliza errores; falta `request_id` en backend | BL-01 |
| BL-10 | Backups | Copia y restauración probadas | PARCIAL | — |

## P1 — Operación diaria

| ID | Feature | Resultado esperado | Estado | Depende de |
|---|---|---|---|---|
| BL-11 | Reservas | Disponibilidad, solapamiento y no-show | PARCIAL | BL-05 |
| BL-12 | Cobro de pedidos | Pasarela del restaurante, cierre de mesa y comprobante | NO INICIADO | BL-04 |
| BL-13 | Personal y roles | Invitación, permisos y revocación | PARCIAL | BL-02 |
| BL-14 | Correo transaccional | Invitaciones, códigos y avisos | NO INICIADO | BL-02 |
| BL-15 | Resumen del CEO | Estado del día y pendientes | NO INICIADO | BL-04, BL-12 |
| BL-16 | Rate limiting | Límites en login y escrituras | NO INICIADO | — |
| BL-17 | Idempotencia | Pedidos y cobros sin duplicados | PARCIAL | BL-04, BL-12 |
| BL-18 | CSRF y revocación | Sesión segura y cierre real | NO INICIADO | BL-02 |
| BL-19 | Auditoría | Registro de acciones administrativas | NO INICIADO | BL-02 |
| BL-20 | Soporte | Horario, canal y registro de casos | NO INICIADO | — |

## P2 — Crecimiento

| ID | Feature | Resultado esperado | Estado | Depende de |
|---|---|---|---|---|
| BL-21 | Suscripción y facturación | Cobro mensual y estados de cuenta | NO INICIADO | PD-07, PD-08 |
| BL-22 | Pasarelas de cobro | Suscripción (D-140) y pedidos (D-145), sin mezclar dinero | NO INICIADO | PD-08 |
| BL-23 | Reportes | Ventas, productos y ocupación | NO INICIADO | BL-12 |
| BL-24 | Notificaciones | Avisos automáticos por correo o WhatsApp | NO INICIADO | BL-14 |
| BL-25 | Multi-sucursal | Varias sedes por tenant | NO INICIADO | PD-25 |
| BL-26 | IA | Descripciones y asistencia con permisos | NO INICIADO | PD-26 |
| BL-27 | API e integraciones | Acceso para terceros | NO INICIADO | BL-21 |
| BL-28 | Segundo idioma | Interfaz en inglés | NO INICIADO | PD-19 |

## Cómo se prioriza

1. ¿Desbloquea el primer cliente que paga? → P0.
2. ¿Evita perder un cliente activo? → P0 o P1.
3. ¿Reduce costo de soporte o riesgo operativo? → P1.
4. ¿Abre ingresos nuevos? → P2, salvo que un cliente lo pague.
5. ¿Es “fácil” pero no cambia nada? → no entra.

## Próximas diez acciones

1. Desplegar `develop` a `main` para que login, menú y recuperación estén disponibles.
2. Implementar pedidos con líneas, total en servidor y estados (BL-04).
3. Implementar sesión QR y solicitudes persistidas (BL-05).
4. Completar publicación explícita y enlace de domicilio de la página (BL-06, D-155).
5. Añadir imágenes al menú y proveedor de correo real (BL-03, BL-14).
6. Crear la UI de recuperación y verificación (BL-02).
7. Cerrar rate limiting, CSRF e idempotencia de pedidos y cobros (BL-16, BL-18, BL-17).
8. Verificar backup y restauración (BL-10).
9. Implementar el índice de búsqueda de Elasticsearch (RT-27, D-162).
10. Completar las pruebas de aislamiento y permisos (BL-08).
