

Contexto: freeze jueves 22/10 18:00, regresión viernes 23, release v0.5.0 + Entrega 5 sábado 24/10 23:59.

## Estado de #207 (workflow n8n de ingesta)
- Correcciones pusheadas (commit 3059bbd), re-review solicitada a Lean (vuelve ~14 hs).
- Evidencia de prueba en dev ya subida como comentario al PR (3 capturas).
- Workflow en n8n: queda el ORIGINAL con la versión de la rama 171, sin publicar. Existe una "copy" con la versión vieja como respaldo.

## Hasta que Lean apruebe #207
- [ ] Borrar el archivo ingesta-listas-207.json del repo local (hecho).
- [x] crontab del VPS confirmado: monitor-memory.sh cada 5 min (se invoca con /bin/bash).
- [ ] Rotar secretos expuestos al pegar el .env en el chat: webhooks de Discord (2), password IMAP (también en la credencial de n8n) e INTERNAL_WEBHOOK_SECRET. Dejar para después del release: POSTGRES_PASSWORD y CLERK_SECRET_KEY. No rotar N8N_ENCRYPTION_KEY sin plan (rompe las credenciales guardadas). Verificar que el puerto 5435 de Postgres no esté expuesto.
- [ ] Con OK del usuario: reasignar #181 a Fede y crear la issue de release T-REL-1 para Darío.
- [ ] Con OK del usuario: crear issue Sprint 5 "Rediseño del mail de resumen de ingesta" (contenido accionable, no listar NOT_FOUND como error, "1 fila/N filas", estilos de MargenX, plantilla compartida con alertas-margen).
- [ ] Confirmar con Fede si empezó #203; si no, la toma Darío.

## Después de que Lean apruebe #207
1. Mergear #207.
2. VPS: aplicar compose y recrear n8n con DISCORD_WEBHOOK_URL.
3. Confirmar que el workflow en n8n coincide con el JSON de develop y queda sin publicar.
4. Marcar como leídos los mails de prueba en la casilla de ingesta.
5. Borrar la copy del workflow cuando todo ande.

## Devolución de Romina (Entrega 4, nota 8) y qué implica para la Entrega 5
- Credenciales: no pueden ser las de producción real. Usar cuentas de demo dedicadas con datos ficticios y rotarlas al cerrar la cursada. IMPORTANTE: la demo en vivo NO debe hacerse sobre Panadería Central ni Química GyJ (son comercios piloto reales). Esto corrige la idea de apuntar el mail del dueño de Panadería Central en prod a un mail personal. Crear una cuenta de demo dedicada (por ejemplo "Demo MargenX") en margenx_prod con mail del equipo y datos ficticios, y actualizar seed.ts para que la cree.
- Rotar al cerrar la cursada las credenciales que hayan figurado en entregas anteriores.
- Nombre de archivo: MargenX_Entrega5.pdf (sin sufijo "_copia").
- Template propio, igual en todas las entregas, con 7 puntos en orden: 1) Sprint, fechas e integrantes; 2) Comprometido vs. completado, con link al tablero; 3) Demo: qué se ve funcionando y en qué URL; 4) Commits del período con link al compare de GitHub; 5) Impedimentos y qué necesitan de la cátedra; 6) Horas por integrante (total del sprint, no semanales); 7) Compromiso del próximo período.
- Proveedores: documentar explícitamente qué pasa cuando el proveedor no entrega precios en formato integrable y cómo se carga ese dato a mano sin romper el cálculo de margen. Pedido desde la Entrega 2. Se puede apoyar en lo implementado en el Sprint 4 (cuarentena, descartados con motivo, resumen por mail al dueño). Asignar a Fede junto con el CHANGELOG [0.5.0] y el acta del Sprint 4 (viernes).
- Si la entrega incluye usuarios/contraseñas de prueba, dejar claro que son de un entorno de prueba y que no se reutilizan en producción ni con datos de clientes reales.

## Resto del sprint
- Fede: corregir #211 (solape de toasts, 5000→4000 ms) y re-pedir review.
- Mauri: abrir PR de #202.
- Lean: #176 ahora, #175 después de #211, luego #177.
- Jueves mediodía: decidir si #202 y #203 entran o se cortan. 18:00 freeze.
- Viernes: regresión, docs de Fede, preparación del release de Darío (pg_dump, PR develop→main, tag, deploy, smoke test).
- Sábado: release v0.5.0 y Entrega 5.

## Backlog / deuda (post-release)
- Separar Clerk entre prod y dev (hoy comparten una instancia de desarrollo).
- Rotar POSTGRES_PASSWORD y CLERK_SECRET_KEY en ventana controlada.
- seed.ts: cuenta de demo dedicada (ver arriba). Revisar a qué API apunta el workflow en n8n para la demo (hoy MARGENX_API_URL apunta a api-dev).
- Borradores del tablero a convertir en issues: Margen vs Markup (decisión de producto), RBAC/N+1/race condition en unicidad (verificar si siguen vigentes), modularizar /productos/[id], EPIC Backoffice Fase 2, fix de overflow decimal() en products.ts, scroll lock iOS (useBodyScrollLock).