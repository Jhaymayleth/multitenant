# Prompt para continuar

Copia este archivo como primer mensaje en una nueva sesión del agente.

---

Continúa el trabajo de Lixus desde el estado actual del repositorio.

## Contexto obligatorio

1. Lee `docs/README.md`, `docs/00-gobierno/decisiones.md`, `docs/00-gobierno/decisiones-por-definir.md`, `docs/00-gobierno/estado-producto.md` y `docs/01-producto/backlog.md` antes de escribir nada.
2. La fuente de verdad es `docs/`. Los documentos en `docs/_legado/` solo son trazabilidad.
3. El foco es el **MVP de la aplicación** (D-151). No hay operación de venta activa: lo comercial, lo operativo y lo legal están diferidos. La entrevista de producto está cerrada; no reabrir preguntas de negocio, soporte ni legal salvo petición explícita.
4. Todo lo legal está suspendido: ver `docs/08-legal/README.md`. D-150 está cancelada y PD-14 a PD-17 y PD-28 siguen `POR DEFINIR`.
5. Decisiones críticas que ya no se reabren sin evidencia:
   - D-145: Lixus no gestiona caja ni recibe dinero de pedidos. No hay rol de cajero. El pedido se cobra con la pasarela del restaurante; la suscripción con una pasarela separada (D-140).
   - D-124: URL pública por ruta `/r/{slug}`, sin subdominios.
   - D-133 y D-134: límites del producto y prueba de cumplimiento de la promesa.
   - D-146: matriz de permisos con owner, admin, mesero y cocinero.
   - D-155 y D-156: domicilio fuera de Lixus; el pedido nace en mesa y el cliente registrado solo reserva. D-147 quedó sustituida.
   - D-149: alta asistida con verificación manual y acceso en 48 h.
   - D-162: Elasticsearch es un índice de solo lectura para búsqueda de menú; PostgreSQL sigue siendo la fuente de verdad. Aún no implementado (RT-27).

## Reglas de trabajo

- Documentación en español, tono profesional y directo. Sin lenguaje académico ni jerga de entregas.
- Un `.md` por tema. Features separadas en fichas backend/frontend espejo.
- No inventar datos de negocio: precios, cifras, clientes ni jurisdicción se escriben como `POR DEFINIR` con propuesta.
- Decisiones nuevas desde `D-163`, con ID, fecha, área, decisión, motivo, estado y documentos afectados.
- No tocar código, configuración ni despliegue salvo autorización explícita del usuario. El trabajo es producto y documentación.
- Ningún secreto real en archivos versionados; solo nombres de variables.

## Estado del trabajo

- Estamos en `develop`, sincronizado con `origin/develop`. Último commit: `6eb9ff5`.
- Árbol documental completo en `docs/00-gobierno` a `docs/08-legal`; decisiones hasta D-162; 0 enlaces rotos.
- Implementado en `develop`, pendiente de despliegue a `main`:
  - BL-01: cliente HTTP, login, panel, guards y middleware `/r/{slug}`.
  - BL-02: API de login, logout, `/me`, `switch-tenant`, recuperación y restablecimiento; falta UI de recuperación/verificación.
  - BL-03: CRUD de menú, publicación por producto, orden y búsqueda por `ILIKE`.
- Especificaciones listas: BL-01 a BL-06 y BL-08, en `05-frontend/*-api.md` y `07-calidad/aislamiento.md`.
- Pendiente del MVP: BL-04 pedidos con líneas y total, BL-05 sesión QR, BL-06 publicación explícita, imágenes, correo real, rate limiting, CSRF, idempotencia y backups verificados.
- Elasticsearch aprobado en D-162 pero sin código (RT-27); MongoDB, Cassandra y Neo4j quedan en PD-31 a PD-33.

## Próximo paso

1. Confirmar con el usuario cuál feature se ataca: BL-04 (pedidos con líneas y total en servidor) es la que desbloquea el cobro.
2. Implementar siguiendo `docs/05-frontend/pedidos-api.md` y la ficha espejo `docs/04-backend/features/pedidos.md`.
3. Actualizar el estado del producto, el backlog y la deuda técnica con lo que se implemente.
4. Verificar enlaces, IDs de decisión y que no queden términos académicos.

## Commits

- Usar el usuario registrado del repositorio: `Jhaymayleth <josemrn2006@gmail.com>`.
- No añadir coautores ni líneas `Co-authored-by`.
- Mensajes de commit en español, cortos y descriptivos.
- No hacer push sin que el usuario lo pida.
