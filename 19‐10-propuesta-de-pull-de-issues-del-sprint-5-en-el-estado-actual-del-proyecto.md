**sprint actual: sprint 4**

Como **Scrum Master Senior** y **Lead Backend Senior**, he evaluado el estado operativo del tablero Kanban de GitHub Projects v2, el modelo relacional en Prisma y los contratos vigentes del repositorio a la fecha (Sprint 4 en curso, 19 de Octubre de 2026).

---

### 1. Diagnóstico de Flujo y Justificación Metodológica (Scrumban)

De acuerdo con el **Manual Operativo del Scrum Master** (`docs/manual-scrum-master.md`, Sección 1.1 *Control del WIP y Pull System*):
> *"Si un miembro completa todas sus tareas del sprint y no hay bloqueos en el equipo, el Scrum Master autoriza halar (pull) una issue del próximo sprint en una rama aislada, sin alterar el objetivo del sprint activo."*

Al auditar las capturas del tablero (`Sprint Actual - Sprint 4`):
* **Mauricio Barreras (Lead Backend):** Tiene el **100% de sus compromisos en estado `Done`** (`#28` Recálculo en cascada, `#160` Ingesta webhook, `#161` Filtro anti-pollution, `#162` Cuarentena batch e incluso colaboró en `#165`). Posee **0 tareas en `In Progress`** y **0 tareas en `To Do`**.
* **Federico Paal (Lead Frontend):** Mantiene pendiente en `To Do` la issue `#168` ([SPRINT4-FE-06] Feedback Reactivo en UI).
* **Darío Giménez (DevOps / SM):** Tiene `#172` en `In Review` y `#170`, `#171`, `#180`, `#181` en `To Do`.
* **Leandro Herrera (QA Lead):** Tiene pendientes en `To Do` las issues `#175`, `#176` y `#177`.

**Conclusión de gestión:** El único rol con capacidad ociosa y sin deuda técnica en el Sprint 4 es **Backend**. Siguiendo la filosofía **Contract-First** establecida en el SAD (`docs/Arquitectura-Software-(SAD).md`, Sección 6), adelantar las interfaces y lógica de negocio del Backend para el Sprint 5 es la decisión óptima, ya que dejará los contratos listos para que Frontend y n8n se acoplen apenas cierren su cadencia actual.

---

### 2. Issues del Sprint 5 que Pueden Implementarse Inmediatamente

A partir de la planificación formal del Sprint 5 (`docs/Arquitectura-Software-(SAD).md`, Sección 6 y Sección 6.1 Matriz de Trazabilidad), se identifican **3 issues técnicas de Backend** cuyos prerrequisitos de base de datos y transaccionalidad ya se encuentran 100% disponibles en `develop`:

---

#### Issue 1: `[SPRINT5-BE-01] Motor de Compras Inteligentes (Smart Purchasing) y Agrupación por Proveedor Óptimo (RF-15)`

* **Responsable asignado:** Mauricio Barreras (@Mau-bar-iva)
* **Estimación / Talla:** 5 SP (M)
* **Prioridad:** P1
* **Justificación técnica:**
  La fórmula de abastecimiento documentada en la especificación técnica (`docs/Diseño-Dominio-Arquitectura-Gestion-Insumos-Multi‐Proveedor-Automatización-Operativa.md`, Sección 6) dicta:
  $$\text{Costo Vigente} = \min \left( \frac{\text{Precio Proveedor}_1}{\text{Factor}_1}, \frac{\text{Precio Proveedor}_2}{\text{Factor}_2}, \dots \right)$$
  Las entidades `Supplier`, `SupplierIngredient` y `Ingredient` ya existen en PostgreSQL con factores de empaque (`packageSize`, `packagePrice`, `packageUnit`, `isDefault`) y fueron validadas en el seed (`backend/prisma/seed.ts` y PR `#196`).
* **Alcance Técnico:**
  1. Implementar endpoint protegido `GET /api/purchasing/smart-suggestions` (solo `ADMIN`).
  2. Consultar todos los `Ingredient` de la cuenta con sus `supplierConnections` activas (`SupplierIngredient` donde `supplier.isActive = true` y `isQuarantined = false`).
  3. Calcular para cada presentación el costo unitario equivalente usando `calculateUnitCost(packagePrice, packageSize)` (`backend/src/services/marginCalculator.ts`).
  4. Comparar el costo unitario del proveedor actualmente marcado como predeterminado (`isDefault: true`) contra la mejor opción disponible en el mercado (`minUnitCost`).
  5. Agrupar los resultados por proveedor óptimo para permitir la conformación de órdenes de compra consolidadas, computando el ahorro potencial nominal ($) y porcentual (%).
* **Bloqueantes Previos (Prerrequisitos):**
  * *Ninguno activo.* Dependía de los modelos multi-proveedor (Sprint 3, `migration 20261005143139_add_suppliers_and_packaging`) y del seed con códigos de artículo (#178 / #180, cerrado en PR `#196`).
* **Issues que Bloquea:**
  * Bloquea a `[SPRINT5-FE-01] Vista de Smart Purchasing con comparador de ofertas y generador de orden de compra sugerida (RF-15)`.
  * Bloquea a `[SPRINT5-QA-01] Pruebas automatizadas de precisión en cálculo de ahorro y sugerencia de compra`.

---

#### Issue 2: `[SPRINT5-BE-02] Endpoint Consolidado /api/reports/margin-summary para Generación de Reportes Ejecutivos`

* **Responsable asignado:** Mauricio Barreras (@Mau-bar-iva)
* **Estimación / Talla:** 3 SP (S)
* **Prioridad:** P1
* **Justificación técnica:**
  En el ADR-003 (`docs/adr/0003-automatizacion-satelite-n8n.md`) y el SAD (Sección 2), se estableció como **regla inviolable de arquitectura** que n8n nunca consulta la base de datos directamente, sino que debe consumir `GET /api/reports/margin-summary` (o `/api/accounts/:id/margin-report`) para compilar los reportes semanales en PDF.
* **Alcance Técnico:**
  1. Crear endpoint protegido `GET /api/reports/margin-summary` con soporte para middleware de rol `ADMIN` (y autorización interna por token para servicios satélite).
  2. Agregar agregaciones de PostgreSQL mediante Prisma:
     - Catálogo completo de productos ordenados por severidad de margen (`marginPercent asc`).
     - Detalle de costo total de elaboración, precio de venta, margen nominal y porcentaje.
     - Cantidad de productos en riesgo (`marginPercent < minMarginPercent`), productos sin costear (`cost = 0`) y productos saludables.
     - Resumen de materias primas con aumentos registrados en los últimos 7 días consultando `PriceHistory`.
  3. Sanitizar campos y entregar payload JSON optimizado para el motor de plantillas de n8n.
* **Bloqueantes Previos (Prerrequisitos):**
  * *Ninguno activo.* El recálculo transaccional en cascada (`#28`, PR `#182`) y el tracking de variaciones en `PriceHistory` ya están en producción.
* **Issues que Bloquea:**
  * Bloquea a `[SPRINT5-DEVOPS-01] Workflow n8n con trigger Cron semanal para generación y envío del PDF de márgenes` (ADR-003).
  * Bloquea a `[SPRINT5-FE-02] Interfaz de solicitud y descarga manual de reportes consolidados en PDF/Excel`.

---

#### Issue 3: `[SPRINT5-BE-03] Optimización de Índices Relacionales en PostgreSQL y Auditoría de Integridad (RNF-01, RNF-08)`

* **Responsable asignado:** Mauricio Barreras (@Mau-bar-iva)
* **Estimación / Talla:** 2 SP (S)
* **Prioridad:** P2
* **Justificación técnica:**
  El SAD estipula en RNF-01 (Carga $< 2\text{s}$) y RNF-08 (Integridad referencial) la necesidad de optimizar las consultas con índices compuestos B-Tree antes de la fase de estrés y defensas finales.
* **Alcance Técnico:**
  1. Analizar el esquema actual en `backend/prisma/schema.prisma`.
  2. Incorporar índices relacionales compuestos estratégicos para consultas multi-tenant de alta frecuencia:
     - `@@index([accountId, isActive])` en `Product` y `Supplier`.
     - `@@index([supplierId, isDefault])` en `SupplierIngredient`.
     - `@@index([ingredientId, isDefault])` en `SupplierIngredient`.
  3. Generar la migración no destructiva con Prisma (`npx prisma migrate dev --name optimize_sprint5_indexes`).
  4. Verificar mediante `EXPLAIN ANALYZE` en PostgreSQL que las búsquedas de productos en cascada y filtros anti-pollution eviten escaneos secuenciales (*Seq Scan*).
* **Bloqueantes Previos (Prerrequisitos):**
  * *Ninguno activo.* Los modelos de base de datos se encuentran completamente consolidados tras las migraciones del Sprint 3 y 4.
* **Issues que Bloquea:**
  * Bloquea a `[SPRINT5-DEVOPS-02] Automatización de backups diarios de PostgreSQL en la VPS y ensayo de Disaster Recovery`.
  * Optimiza la ejecución de las pruebas de carga y regresión de QA.

---

### 3. Matriz de Bloqueos Cruzados: ¿Por qué NO jalar tareas de Frontend, DevOps o QA del Sprint 5?

Para preservar la disciplina ágil del proyecto, se restringe el inicio de las siguientes tareas del Sprint 5:

| Rol | Tarea Sprint 5 en Espera | Razón Técnica / Bloqueante Activo |
| :--- | :--- | :--- |
| **Frontend** | Vista de Smart Purchasing (RF-15) y Módulo de Reportes PDF | **Técnica:** Requiere los endpoints `GET /api/purchasing/smart-suggestions` y `/api/reports/margin-summary`.<br>**Metodológica:** Federico debe cerrar primero `#168` de Sprint 4. |
| **DevOps** | Cron semanal n8n de Reportes PDF | **Técnica:** Bloqueado por `[SPRINT5-BE-02]` (`margin-summary`).<br>**Metodológica:** Darío tiene en curso `#172` (In Review) y `#170`, `#171` (To Do). |
| **QA** | Auditoría Lighthouse y Regresión General v1.0 | **Técnica:** No se puede auditar accesibilidad/performance de pantallas que aún no integraron sus refactors.<br>**Metodológica:** Leandro debe ejecutar `#175`, `#176` y `#177`. |

---

**Mantener Foco en Cierre:** El resto del equipo continúa concentrado en liquidar las tarjetas pendientes del Sprint 4 para asegurar el cumplimiento del entregable del 24/10/2026.