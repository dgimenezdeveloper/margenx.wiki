
**Período:** 10/10/2026 al 24/10/2026 (14 días corridos)  
**Hito Cátedra:** Entrega 5 UNaB (24/10/2026 23:59 hs) — Ingesta Zero-Click n8n, Refactor Frontend, Cierre #28, Suite E2E y SAD Sincronizado.  
**Metodología de Desarrollo:** Scrumban asistido por IA (alta cadencia, resolución paralela y entregas continuas).

---

## MAPA DE DEPENDENCIAS Y CADENA CRÍTICA (SPRINT 4)

```
[BACKEND - Mauri]
#28 (Cierre Cascada) ──────────┬──> #171 (n8n Alertas) ───────────┐
                               │                                  │
#159 (Webhook POST + Migración)┼──> #180 (Seed Proveedores - Lean)│
                               │           │                      │
                               └──> #160 (Filtro Anti-Pollution) ─┼──> #170 (n8n POST Webhook)
                                           │                      │          │
                                           └──> #161 (Cuarentena) ┴──> #175 (Estrés 3K) ──> #176 (Regresión)
                                                                                               │
[FRONTEND - Fede]                                                                              │
#162 (Ficha Producto P1) ──> #163 (Ficha Producto P2) ──┬──> #167 (UI Toasts) ──> #174 (E2E) ──┤
#164 (Modularizar Insumos) ──> #165 (Modularizar Dash) ─┤                                      │
#166 (Landing Page SaaS) ───────────────────────────────┴──────────────────────────────────────┤
                                                                                               │
[DEVOPS, QA & DOCS - Darío & Lean]                                                             │
#168 (Cloudflare Catch-All) ──> #169 (n8n Parseo Excel) ───────────────────────────────────────┤
#172 (Monitoreo VPS RAM >85%) ─────────────────────────────────────────────────────────────────┤
#173 (In-Situ 360px Panadería Central) ────────────────────────────────────────────────────────┤
#177 (SAD & Diagramas UML/ER) ──> #178 (ADR-004 Margen vs Markup) ─────────────────────────────┴──> #179 (Entrega 5)
```

---

# BLOQUE A: MOTOR TRANSACCIONAL Y BACKEND (Mauricio Barreras)

---

### !!NO CREAR ESTA CORRESPONDE A LA ISSUE 28 ABIERTA EN EL TABLERO - [SPRINT4-BE-01] Cierre Definitivo de Recálculo en Cascada y Guarda Zero-Variation (#28)
**[Metadatos del Tablero]**
* **Assignee:** Mauricio Barreras (@Mau-bar-iva)
* **Start Date:** 10/10/2026
* **Target Date:** 12/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#160`, `#167`, `#171`, `#174`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como Administrador de un comercio, quiero que al modificar el costo de un insumo se actualice automáticamente y en tiempo real el costo total y el margen de ganancia de todos los productos que lo utilizan en sus recetas, evitando procesar transacciones costosas si el precio no varió y dejando listo el evento para notificar márgenes críticos.

---

### Alcance Técnico
- **Guarda de Cero Variación (Zero-Variation Guard):**
  - En `backend/src/routes/ingredients.ts` (`PUT /api/ingredients/:id`), consultar el registro existente.
  - Comparar mediante `existing.currentCost.equals(nextCost) && existing.name === name && existing.unit === unit`.
  - Si no existe alteración en los valores, devolver de inmediato `200 OK` con el objeto `ingredient` sin abrir `prisma.$transaction`, sin llamar a `applyIngredientCostChange`, ni generar filas en `PriceHistory`.
- **Transaccionalidad ACID y Recálculo:**
  - Si el costo cambió, ejecutar dentro de `prisma.$transaction`:
    1. Update de `Ingredient` (`currentCost = nextCost`).
    2. Inserción en `PriceHistory` (`oldCost`, `newCost`, `changedAt: now()`).
    3. Consulta de productos afectados mediante `ProductIngredient.findMany({ where: { ingredientId } })`.
    4. Recálculo financiero por producto usando `calculateRecipeTotal`, `calculateMarginAmount` y `calculateMarginPercent`.
    5. Update masivo de los `Product` vinculados.
- **Estructuración del Evento de Alerta:**
  - Posterior al commit exitoso de la transacción, compilar los productos donde `marginPercent.lessThan(product.minMarginPercent)`.
  - Construir el payload del evento transaccional `margin.alert.triggered`:
    ```json
    {
      "accountId": "uuid",
      "ingredientId": "uuid",
      "ingredientName": "string",
      "affectedProductsCount": 3,
      "criticalProducts": [
        {
          "productId": "uuid",
          "productName": "string",
          "previousCost": "decimal",
          "newCost": "decimal",
          "currentMarginPercent": "decimal",
          "minMarginPercent": "decimal"
        }
      ]
    }
    ```
  - Dejar listo el dispatch asíncrono hacia la URL del webhook de n8n configurada en `.env` (`N8N_MARGIN_ALERT_WEBHOOK_URL`).

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Recálculo en cascada y detección de margen bajo (TC-MRG-01)
  Dado un producto "Pan flauta — 1 kg" con costo inicial de "$514.89", precio de venta "$4332.14" y margen mínimo configurado en "55%"
  Cuando el costo del insumo "Harina de trigo 000 Olavarriense" aumenta de "$742.98" a "$4500.00"
  Entonces el sistema debe recalcular atómicamente el costo de "Pan flauta — 1 kg" a "$2957.45"
  Y el margen porcentual debe actualizarse a "31.73%"
  Y la transacción debe persistir el historial en "PriceHistory"
  Y el backend debe emitir el evento "margin.alert.triggered" con el producto marcado en riesgo

Escenario: Bypass transaccional ante costo idéntico (Zero-Variation)
  Dado un insumo "Grasa bovina refinada La Cordobesa" con costo actual de "$5990.00"
  Cuando el usuario envía un PUT a "/api/ingredients/:id" enviando exactamente "$5990.00"
  Entonces el backend debe responder HTTP 200 OK en menos de 50 ms
  Y no debe crear ningún registro en la tabla "PriceHistory"
  Y no debe ejecutar queries de actualización sobre la tabla "Product"
```

---

### Estrategia de Pruebas (QA)
- [ ] **Prueba de Cero Variación:** Enviar dos peticiones `PUT` consecutivas con el mismo valor numérico a un insumo usado en recetas de *Panadería Central*. Verificar mediante logs de Prisma que la segunda petición no abra `$transaction`.
- [ ] **Prueba de Consistencia Atómica:** Provocar un fallo forzado en la actualización del segundo producto y validar que PostgreSQL mantenga el costo original del insumo (rollback verificado).

---

### Definition of Done (DoD)
- [ ] Validación numérica efectuada con `Prisma.Decimal.equals()`.
- [ ] Webhook estructurado y despachado de forma desacoplada con `fetch()` sin bloquear el retorno HTTP del controlador.
- [ ] Test unitario en Vitest cubriendo la guarda de zero-variation.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-BE-02] Endpoint de Ingesta Masiva y Autorización de Webhook (#159)
**[Metadatos del Tablero]**
* **Assignee:** Mauricio Barreras (@Mau-bar-iva)
* **Start Date:** 12/10/2026
* **Target Date:** 14/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#160`, `#170`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como servicio satélite de automatización (n8n), quiero enviar listas de precios parseadas mediante un endpoint seguro de la API autenticado por token interno, para registrar actualizaciones masivas de mayoristas asociadas al slug de un comercio.

---

### Alcance Técnico
- Crear el router `backend/src/routes/webhooks.ts` y montarlo en `backend/src/index.ts` bajo `/api/webhooks`.
- Implementar el endpoint `POST /api/webhooks/supplier-prices`.
- **Mecanismo de Seguridad Inter-Servicio:**
  - Validar cabecera `x-margenx-webhook-secret` contra la variable de entorno `INTERNAL_WEBHOOK_SECRET`.
  - Si el token no coincide o está ausente, responder inmediatamente `401 Unauthorized`.
- **Contrato de Entrada (Payload DTO con Zod):**
  ```typescript
  const supplierPricesIngestSchema = z.object({
    accountSlug: z.string().min(2),
    items: z.array(z.object({
      code: z.string().trim().min(1),
      description: z.string().optional(),
      price: z.coerce.number().positive()
    })).min(1).max(5000)
  });
  ```
- **Resolución Multi-Tenant por Slug:**
  - Buscar la cuenta en PostgreSQL: `prisma.account.findUnique({ where: { slug: accountSlug, isActive: true } })`.
  - Si la cuenta no existe o está inactiva, devolver `404 Not Found` con mensaje descriptivo.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Acceso rechazado por secreto de webhook inválido
  Dado un intento de conexión externa a "/api/webhooks/supplier-prices"
  Cuando la cabecera "x-margenx-webhook-secret" contiene un valor erróneo
  Entonces el endpoint debe responder HTTP 401 Unauthorized
  Y ningún procesamiento debe ser ejecutado

Escenario: Recepción válida de payload para comercio activo
  Dado un secreto de webhook válido y el slug "panaderia-central"
  Cuando se envía un arreglo de 100 ítems con código y precio
  Entonces el backend debe responder HTTP 200 OK confirmando la recepción del lote
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar colección en Newman probando peticiones sin cabecera de secreto, con secreto inválido, con slug inexistente y con payload mayor a 5.000 filas (validación de límite 400 Bad Request).

---

### Definition of Done (DoD)
- [ ] Esquema de Zod validando estrictamente cada ítem recibido.
- [ ] Verificación de secreto interno utilizando tiempo constante o hash seguro para evitar ataques de timing.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-BE-03] Filtro Anti-Pollution en Base de Datos y Actualización Batch (#160)
**[Metadatos del Tablero]**
* **Assignee:** Mauricio Barreras (@Mau-bar-iva)
* **Start Date:** 14/10/2026
* **Target Date:** 16/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#161`, `#170`, `#175`
* **Bloqueado por:** `#28`, `#159`

### Historia de Usuario
Como dueño de una PyME, quiero que al procesar una lista de precios de un distribuidor que contiene miles de artículos, el sistema actualice únicamente los insumos que utilizo en mi negocio y descarte en silencio todo lo demás, para evitar ensuciar mi catálogo con productos irrelevantes.

---

### Alcance Técnico
- Extender el controlador de `POST /api/webhooks/supplier-prices`:
- **Extracción de Códigos Relevantes:**
  - Extraer los códigos del payload: `const incomingCodes = items.map(i => i.code)`.
- **Filtro Anti-Pollution (Consulta de Coincidencias):**
  - Consultar únicamente las equivalencias que pertenecen a la cuenta:
    ```typescript
    const mappedItems = await prisma.supplierIngredient.findMany({
      where: {
        supplierCode: { in: incomingCodes },
        ingredient: { accountId: account.id }
      },
      include: { ingredient: true }
    });
    ```
- **Descarte Estricto:**
  - Los ítems del payload que no figuren en `mappedItems` se descartan en memoria sin persistir nada en la base de datos.
- **Actualización Transaccional en Lote:**
  - Para cada ítem coincidente:
    - Calcular el nuevo costo unitario: `newUnitCost = calculateUnitCost(item.price, mapped.packageSize)`.
    - Actualizar `packagePrice` en `SupplierIngredient`.
    - Si `mapped.isDefault === true`, invocar `applyIngredientCostChange(tx, mapped.ingredientId, previousCost, newUnitCost)`.
- **Métricas de Retorno:**
  - Retornar: `{ received: items.length, updated: mappedItems.length, discarded: items.length - mappedItems.length, criticalProductsAlerts: [...] }`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Descarte estricto de artículos no vinculados (Filtro Anti-Pollution)
  Dado que "Panadería Central" tiene mapeado el código "MC-990" (Harina 50kg)
  Cuando el webhook procesa una lista de 2.000 líneas del proveedor que incluye "MC-990" y 1.999 productos ajenos
  Entonces el sistema debe actualizar exclusivamente el insumo asociado a "MC-990"
  Y debe descartar silenciosamente las 1.999 líneas sobrantes
  Y la tabla "Ingredient" no debe aumentar en cantidad total de registros
```

---

### Estrategia de Pruebas (QA)
- [ ] Cargar un seed con 10 insumos mapeados. Enviar un payload JSON simulado con 500 ítems (donde solo 3 coinciden). Validar que `prisma.ingredient.count()` permanezca idéntico y que solo los 3 insumos específicos hayan modificado su costo.

---

### Definition of Done (DoD)
- [ ] Transacción por lotes protegida contra bloqueos (deadlocks) en PostgreSQL.
- [ ] Registro de descarte medido y retornado en la respuesta JSON.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-BE-04] Endpoint de Auditoría y Cuarentena de Precios Anómalos (#161)
**[Metadatos del Tablero]**
* **Assignee:** Mauricio Barreras (@Mau-bar-iva)
* **Start Date:** 16/10/2026
* **Target Date:** 18/10/2026
* **Priority:** P2
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#175`
* **Bloqueado por:** `#160`

### Historia de Usuario
Como Administrador del comercio, quiero que si una lista de precios trae un salto de costo desmedido (mayor al 50% de aumento) o un precio irrisorio por error de tipeo del proveedor, el cambio quede retenido en cuarentena para mi revisión manual antes de alterar todos mis precios de venta.

---

### Alcance Técnico
- Modificar la lógica de actualización en `POST /api/webhooks/supplier-prices`:
  - Calcular la tasa de variación: `variation = ((newCost - oldCost) / oldCost) * 100`.
  - Si `variation > 50` o `newCost <= 0.01`:
    - No aplicar el cambio inmediatamente al `currentCost` del insumo.
    - Marcar el registro en una estructura transaccional de cuarentena o estado de revisión con flag `isQuarantined: true`.
- Crear endpoints protegidos para Administrador:
  - `GET /api/suppliers/quarantine`: Lista los precios en cuarentena filtrados por `req.user.accountId`.
  - `POST /api/suppliers/quarantine/:id/release`: Aprueba manualmente el precio, sacándolo de cuarentena y disparando el recálculo en cascada (`applyIngredientCostChange`).
  - `POST /api/suppliers/quarantine/:id/reject`: Descarta el precio anómalo manteniendo el costo anterior.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Retención preventiva ante aumento anómalo superior al 50%
  Dado un insumo "Manteca en bloque mayorista" con costo vigente de "$12090.00"
  Cuando el webhook de proveedor recibe un nuevo precio que equivale a "$25000.00" (+106% de aumento)
  Entonces el sistema debe retener el nuevo valor en la bandeja de cuarentena
  Y el costo activo en las recetas del comercio debe mantenerse en "$12090.00"
  Y el Administrador debe poder consultar el ítem en "/api/suppliers/quarantine"
```

---

### Estrategia de Pruebas (QA)
- [ ] Enviar actualización con +49% de aumento y verificar que aplique directo.
- [ ] Enviar actualización con +51% de aumento y verificar que ingrese en cuarentena sin tocar las recetas de productos activos.

---

### Definition of Done (DoD)
- [ ] Endpoints protegidos con `requireRole(['ADMIN'])`.
- [ ] Lógica de release transaccional con `prisma.$transaction`.
- [ ] PR abierto hacia `develop` con CI en verde.

---

# BLOQUE B: REFACTORIZACIÓN Y DEUDA TÉCNICA FRONTEND (Federico Paal)

---

### [SPRINT4-FE-01] Modularización de Ficha de Producto: Datos Maestros y BOM (#162)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Start Date:** 10/10/2026
* **Target Date:** 13/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#163`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como desarrollador frontend, quiero desacoplar el formulario de datos maestros y la tabla de ingredientes (BOM) de la vista dinámica `/productos/[id]/page.tsx` en subcomponentes modulares, para erradicar el archivo gigante de >1060 líneas y aislar los renders reactivos.

---

### Alcance Técnico
- Crear la carpeta de componentes `frontend/src/app/productos/[id]/components/`.
- **Componente 1: `ProductMasterDataForm.tsx`:**
  - Extraer los campos Nombre, Precio de Venta al Público y Margen Mínimo Objetivo.
  - Integrar soporte de modo solo lectura para rol `COLLABORATOR` (precios visibles, costos ocultos).
  - Gestionar inputs numéricos con `handleNumericKeyDown` y `sanitizeDecimal`.
- **Componente 2: `ProductRecipeBOM.tsx`:**
  - Extraer el listado de ingredientes con cálculo de subtotales por fila.
  - Modo seguro para colaborador: oculta costos base y subtotales monetarios, mostrando exclusivamente cantidades operativas.
  - Botón de acción `+ Agregar Insumo a la Receta` (visible solo para Administrador).
- Enlazar ambos componentes a través de props estrictamente tipadas hacia `page.tsx`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Edición de datos maestros y recetas en componentes desacoplados
  Dado un administrador navegando la ficha técnica "/productos/30c00001..."
  Cuando modifica la cantidad de un ingrediente dentro de "ProductRecipeBOM"
  Entonces el subtotal debe recalcularse en memoria en menos de 50 ms
  Y el formulario principal en "ProductMasterDataForm" debe marcarse como modificado (isDirty)
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar `npm run test:e2e` verificando que los tests de `rbac-security.spec.ts` y edición de producto no sufran regresiones.

---

### Definition of Done (DoD)
- [ ] Componentes desacoplados en archivos individuales de menos de 200 líneas.
- [ ] Prohibido el uso de `any`. Interfaces TypeScript exportadas y tipadas.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-FE-02] Modularización de Ficha de Producto: Simulador y Modales (#163)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Start Date:** 13/10/2026
* **Target Date:** 15/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#167`
* **Bloqueado por:** `#162`

### Historia de Usuario
Como desarrollador frontend, quiero extraer el cockpit financiero de escritorio, el bottom sheet táctil del simulador móvil y los diálogos modales de eliminación de `/productos/[id]/page.tsx`, reduciendo el archivo padre a su mínima expresión.

---

### Alcance Técnico
- Crear en `frontend/src/app/productos/[id]/components/`:
  - **`ProductFinancialCockpit.tsx`:** Panel lateral derecho sticky para desktop (Ajustes rápidos +5%, +10%, Sugerencia con `Math.ceil`, proyecciones de ganancia).
  - **`ProductMobileSimulatorSheet.tsx`:** Bottom sheet táctil optimizado para viewports de 360px con bloqueo de scroll (`useBodyScrollLock`).
  - **`ProductDeleteDialog.tsx`:** Modal de confirmación destructiva con prevención de doble clic.
- Reducir `frontend/src/app/productos/[id]/page.tsx` a un contenedor de orquestación limpio de menos de 250 líneas.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Apertura del simulador móvil en pantalla angosta
  Dado un usuario operando desde un dispositivo móvil de 360px
  Cuando toca el botón táctil "Ajustar" en la barra inferior fija
  Entonces debe desplegarse "ProductMobileSimulatorSheet" en formato bottom-sheet
  Y el scroll de fondo de la página debe quedar completamente bloqueado
```

---

### Estrategia de Pruebas (QA)
- [ ] Verificar en DevTools con emulación de 360px x 640px que los botones del simulador no se tapen al interactuar con el teclado virtual.

---

### Definition of Done (DoD)
- [ ] Reducción final de `productos/[id]/page.tsx` a $<250$ líneas.
- [ ] Cálculo de sugerencia usando obligatoriamente `Math.ceil()` para evitar falsos positivos de margen bajo.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-FE-03] Modularización de Despensa de Insumos (/insumos) (#164)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Start Date:** 15/10/2026
* **Target Date:** 17/10/2026
* **Priority:** P2
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#165`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como desarrollador frontend, quiero refactorizar la vista `/insumos` extrayendo las vistas de tabla desktop, tarjetas móviles y el sheet de alta/edición en componentes modulares, facilitando la incorporación de nuevas presentaciones de compra.

---

### Alcance Técnico
- Crear la carpeta `frontend/src/app/insumos/components/`.
- Extraer en componentes independientes:
  - **`SuppliesTableDesktop.tsx`:** Tabla completa con cabeceras de ordenamiento y filas clickeables.
  - **`SuppliesCardsMobile.tsx`:** Grilla táctil *table-to-cards* adaptada a 360px con indicadores claros.
  - **`IngredientUpsertSheet.tsx`:** Formulario de alta/modificación de insumo con selector de unidad de medida.
  - **`IngredientSupplierList.tsx`:** Pestaña comparativa de proveedores asociados al insumo seleccionado.
- Enlazar con `useBodyScrollLock` y el esquema Zod `ingredientSchema`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Navegación responsiva en catálogo de insumos modularizado
  Dado un catálogo con 20 insumos cargados
  Cuando la resolución de pantalla es mayor a 768px se renderiza "SuppliesTableDesktop"
  Y cuando la resolución es menor a 768px se renderiza "SuppliesCardsMobile"
  Y el comportamiento del buscador de insumos debe ser idéntico en ambas vistas
```

---

### Estrategia de Pruebas (QA)
- [ ] Probar alta, edición y apertura del modal de proveedores desde la vista móvil y desktop certificando cero pérdidas de reactividad.

---

### Definition of Done (DoD)
- [ ] Archivo `insumos/page.tsx` reducido a menos de 250 líneas.
- [ ] Cero advertencias de linter y tipado estricto.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-FE-04] Modularización de Panel Principal (/dashboard) (#165)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Start Date:** 17/10/2026
* **Target Date:** 19/10/2026
* **Priority:** P2
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#167`
* **Bloqueado por:** `#164`

### Historia de Usuario
Como desarrollador frontend, quiero desacoplar los bloques del Dashboard principal en componentes especializados para ordenar el código y mejorar la velocidad de carga de las métricas clave.

---

### Alcance Técnico
- Crear la carpeta `frontend/src/app/dashboard/components/`.
- Extraer:
  - **`DashboardKpiCards.tsx`:** Tarjetas resumen de Insumos Activos, Productos en Riesgo y Margen Promedio.
  - **`HealthDistributionHistogram.tsx`:** Histograma interactivo con las 4 columnas de rentabilidad (Pérdida, Riesgo, Objetivo, Óptimo) con filtros por clic.
  - **`MonitoredCatalogGrid.tsx`:** Grilla de productos con semáforo condicional `MarginBadge`.
- Asegurar que si `role === 'COLLABORATOR'`, `DashboardKpiCards` y `HealthDistributionHistogram` no se monten en el árbol DOM.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Blindaje de renderizado en Dashboard para Colaborador
  Dado un usuario autenticado con rol "COLLABORATOR"
  Cuando ingresa a "/dashboard"
  Entonces los componentes "DashboardKpiCards" y "HealthDistributionHistogram" no deben existir en el DOM
  Y la grilla "MonitoredCatalogGrid" solo debe exhibir productos ordenados alfabéticamente sin datos de costos
```

---

### Estrategia de Pruebas (QA)
- [ ] Validar con Playwright que un colaborador no tenga acceso a los elementos interactivos del histograma financiero.

---

### Definition of Done (DoD)
- [ ] Componentes modularizados y documentados.
- [ ] Skeletons de carga independientes por componente.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-FE-05] Actualización Comercial de Landing Page y Accesibilidad (#166)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (UI) / Leandro Herrera (Contenido)
* **Start Date:** 19/10/2026
* **Target Date:** 21/10/2026
* **Priority:** P2
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#179`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como Product Manager, quiero actualizar la Landing Page de la aplicación reemplazando los ejemplos genéricos por los casos reales de Panadería Central y Química GyJ, destacando la ingesta desatendida por correo y el control de roles, para presentar una imagen comercial fidedigna ante la cátedra.

---

### Alcance Técnico
- Editar `frontend/src/app/page.tsx`:
  - Sustituir textos y ejemplos de "Hamburguesas" por fichas reales de panificados (Medialunas de manteca, Harina 0000) y elaboración química (Detergente industrial, Etoxilado).
  - Agregar sección de valor diferencial:
    - **Ingesta Zero-Click:** Reenvío de listas PDF/Excel a casilla virtual `precios+<slug>@margenx.tech`.
    - **Seguridad RBAC:** Explicación visual de la división de roles (Dueño ve márgenes / Empleado cobra en caja).
    - **Calculadora Mayorista:** Conversión transparente de bultos a unidad de receta.
  - Verificar contraste de colores WCAG AA en badges de semáforo (fondos suaves con texto oscuro legible).

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Validación visual de casos reales en Landing Page
  Dado un visitante en la página de inicio "https://margenx.tech"
  Cuando recorre la sección de rubros y mockups
  Entonces debe visualizar referencias explícitas a comercios de Panadería y Química barrial
  Y no debe existir ninguna mención a productos de prueba como "Hamburguesa Doble"
```

---

### Estrategia de Pruebas (QA)
- [ ] Inspeccionar con la extensión Lighthouse obteniendo puntaje $>90$ en Accesibilidad y SEO.

---

### Definition of Done (DoD)
- [ ] Contraste verificado para modo claro y modo oscuro.
- [ ] Responsive perfecto en 360px de ancho.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-FE-06] Feedback Reactivo en UI ante Recálculos en Cascada (#167)
**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Start Date:** 21/10/2026
* **Target Date:** 22/10/2026
* **Priority:** P2
* **Estimate:** 2 SP
* **Size:** S
* **Bloquea a:** `#174`
* **Bloqueado por:** `#28`, `#163`, `#165`

### Historia de Usuario
Como Administrador, quiero recibir una notificación inmediata y clara en la interfaz cuando la modificación de un insumo actualice el costo de múltiples recetas, indicando cuántos productos fueron afectados y si alguno cayó en margen crítico.

---

### Alcance Técnico
- Conectar la respuesta enriquecida de `PUT /api/ingredients/:id` con el sistema de toasts (`ToastAlert.tsx`):
  - Si `affectedProductsCount > 0`:
    - Disparar toast informativo: *"Se actualizaron los costos de N recetas vinculadas."*
  - Si `criticalProducts.length > 0`:
    - Disparar toast de advertencia destacado en rojo: *"¡Atención! X productos quedaron con margen por debajo de su objetivo."*
- Actualizar el catálogo de productos en caché/store local para reflejar los nuevos costos sin forzar recarga total de página (`window.location.reload()`).

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Notificación visual tras aumento inflacionario de insumo
  Dado que el usuario guarda un aumento de precio en "Harina 000" que afecta a 4 productos
  Cuando el backend responde exitosamente
  Entonces debe mostrarse un toast notificando la actualización de las 4 recetas
  Y si 1 producto quedó en riesgo debe emitirse un toast de advertencia específico
```

---

### Estrategia de Pruebas (QA)
- [ ] Editar un insumo clave y comprobar que en menos de 1 segundo los badges de los productos afectados en el Dashboard cambien de color sin refrescar el navegador.

---

### Definition of Done (DoD)
- [ ] Toasts con duración de 4 segundos y posibilidad de cierre manual.
- [ ] Cero saltos bruscos de scroll en la interfaz móvil.
- [ ] PR abierto hacia `develop` con CI en verde.

---

# BLOQUE C: AUTOMATIZACIÓN E INFRAESTRUCTURA N8N (Darío Giménez)

---

### [SPRINT4-DEVOPS-01] Infraestructura Cloudflare Email Routing Catch-All y Alias Virtuales (#168)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 11/10/2026
* **Target Date:** 13/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#169`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como Lead DevOps, quiero configurar el enrutamiento de correos en Cloudflare bajo una regla Catch-All hacia una casilla centralizada de Gmail, para proveer casillas virtuales ilimitadas `precios+<slug>@margenx.tech` a costo $0 para todos los comercios clientes.

---

### Alcance Técnico
- Configurar en la zona DNS de Cloudflare para `margenx.tech`:
  - Registros MX requeridos por Cloudflare Email Routing.
  - Registro SPF (`v=spf1 include:_spf.mx.cloudflare.net ~all`).
- Habilitar regla de enrutamiento Catch-All:
  - Destino: `*@margenx.tech` $\rightarrow$ `margenx.saas@gmail.com`.
- Configurar en la cuenta de Gmail `margenx.saas@gmail.com`:
  - Habilitar acceso por protocolo IMAP.
  - Crear contraseña de aplicación específica para n8n (Google App Password).
- Documentar las pruebas de recepción enviando correos de prueba a `precios+panaderia-central@margenx.tech` y `precios+quimica-gyj@margenx.tech`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Enrutamiento exitoso de lista mayorista por alias virtual
  Dado un correo enviado a "precios+panaderia-central@margenx.tech" con un archivo adjunto
  Cuando Cloudflare procesa la regla Catch-All
  Entonces el mensaje debe ingresar a la bandeja de entrada de "margenx.saas@gmail.com"
  Y la cabecera "To:" debe conservar intacto el texto "precios+panaderia-central@margenx.tech"
```

---

### Estrategia de Pruebas (QA)
- [ ] Enviar correos con tres slugs diferentes y validar mediante un cliente IMAP de prueba que el header `To` permita parsear el slug sin ambigüedad.

---

### Definition of Done (DoD)
- [ ] Enrutamiento verificado y activo bajo el dominio oficial `margenx.tech`.
- [ ] Credenciales seguras cargadas en el archivo `.env` de la VPS sin versionar en Git.
- [ ] PR documental abierto hacia `develop`.

---

### [SPRINT4-DEVOPS-02] Workflow n8n de Ingesta: IMAP Trigger y Conversión XLSX/CSV (#169)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 13/10/2026
* **Target Date:** 15/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#170`
* **Bloqueado por:** `#168`

### Historia de Usuario
Como Arquitecto de Automatización, quiero crear un workflow en n8n que monitoree la cuenta central de Gmail, extraiga el slug del comercio y convierta los archivos adjuntos (Excel o CSV) en una estructura JSON estandarizada.

---

### Alcance Técnico
- Diseñar el workflow `MargenX - Ingesta de Listas de Precios` en la instancia n8n de la VPS (`n8n.margenx.tech:5678`):
  1. **Nodo Email Trigger (IMAP):** Sondeo cada 60 segundos buscando correos no leídos con adjuntos.
  2. **Nodo Code (Extract Slug):** Extraer mediante expresión regular el slug del destinatario:
     `const slug = toHeader.match(/precios\+([a-z0-9-]+)@margenx\.tech/i)?.[1];`
  3. **Nodo Read Binary File / Extract From File:** Identificar si es `.xlsx`, `.xls` o `.csv` y convertir las filas a JSON.
  4. **Nodo Code (Normalize Columns):** Detectar y normalizar columnas comunes (*Código / Cod / Art*, *Descripción / Detalle*, *Precio / Costo / Final*).
  5. **Manejo de Casos de Error:** Si no hay adjunto o el slug es inválido, abortar y responder automáticamente por correo informando el error al remitente.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Parseo automático de lista Excel de distribuidor
  Dado un correo recibido con el asunto "Lista de Precios Octubre.xlsx" dirigido a "precios+panaderia-central@margenx.tech"
  Cuando el trigger de n8n descarga el mensaje
  Entonces el workflow debe extraer "accountSlug: panaderia-central"
  Y debe convertir las filas binarias en un arreglo JSON con campos normalizados "code", "description" y "price"
```

---

### Estrategia de Pruebas (QA)
- [ ] Inyectar en n8n archivos reales con formatos dispares (CSV separado por comas, CSV separado por punto y coma, y XLSX con múltiples solapas) verificando la normalización correcta.

---

### Definition of Done (DoD)
- [ ] Flujo configurado con manejo de reintentos y errores.
- [ ] Archivo JSON exportado del workflow guardado en `infra/n8n/workflows/ingesta-listas.json`.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-DEVOPS-03] Workflow n8n de Ingesta: Despacho HTTP y Gestión de Fallos (#170)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 15/10/2026
* **Target Date:** 17/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#175`
* **Bloqueado por:** `#159`, `#160`, `#169`

### Historia de Usuario
Como Arquitecto de Automatización, quiero que n8n despache el JSON parseado hacia la API de MargenX mediante una petición HTTP segura, y envíe un correo de resumen al dueño del comercio detallando el resultado de la importación.

---

### Alcance Técnico
- Conectar en el workflow de n8n los nodos finales:
  1. **Nodo HTTP Request:**
     - Método: `POST`.
     - URL: `https://api.margenx.tech/api/webhooks/supplier-prices` (o `api-dev` en staging).
     - Headers: `x-margenx-webhook-secret: {{ $env.INTERNAL_WEBHOOK_SECRET }}`.
     - Body: `{ accountSlug, items }`.
  2. **Nodo Send Email (Resumen al Dueño):**
     - Al recibir respuesta 200 OK del backend, generar plantilla de correo:
       *"Hola! Procesamos la lista de precios recibida. Se actualizaron X insumos de Y procesados. Z filas fueron descartadas (sin mapeo previo)."*
     - Si hubo productos que cayeron en margen crítico, listarlos con nombre y nuevo margen en rojo.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Despacho y confirmación al dueño por correo
  Dado un archivo procesado con 1.000 artículos donde 2 se actualizaron y 998 se descartaron
  Cuando el nodo HTTP Request recibe status 200 OK de la API
  Entonces n8n debe despachar un correo al Administrador del comercio informando exactamente:
  "Se actualizaron 2 insumos de 1.000 filas. 998 filas descartadas por filtro anti-polución."
```

---

### Estrategia de Pruebas (QA)
- [ ] Simular caída del backend (apagando temporalmente el contenedor de staging) y constatar que n8n reintente 3 veces y notifique el fallo de red.

---

### Definition of Done (DoD)
- [ ] Tokens secretos inyectados exclusivamente vía variables de entorno en Docker Compose.
- [ ] Plantilla de correo HTML responsive testeada en clientes móviles.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-DEVOPS-04] Workflow n8n de Alertas: Despacho SMTP de Márgenes Críticos (#171)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 17/10/2026
* **Target Date:** 19/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#174`
* **Bloqueado por:** `#28`

### Historia de Usuario
Como dueño del comercio, quiero recibir un correo electrónico urgente en mi celular cuando el aumento de un insumo provoque que alguno de mis productos caiga por debajo del margen mínimo esperado, para actualizar mis precios de venta de inmediato.

---

### Alcance Técnico
- Crear en n8n el workflow `MargenX - Alertas de Margen Crítico`:
  1. **Nodo Webhook Trigger:** Recibe peticiones `POST /webhook/margin-alert` autenticadas desde el backend.
  2. **Nodo HTML Template:** Renderizar una plantilla de correo urgente con diseño corporativo de MargenX:
     - Nombre del comercio.
     - Insumo que aumentó y salto de costo.
     - Tabla con los productos que quedaron en estado crítico (Nombre, Margen Anterior %, Nuevo Margen %, Margen Mínimo Requerido %).
     - Botón CTA directo: *"Ir a Ajustar Precios en MargenX"* apuntando a `https://margenx.tech/productos/:id`.
  3. **Nodo SMTP:** Despachar el correo al `ownerEmail` asociado a la cuenta.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Recepción de alerta crítica por correo tras recálculo en cascada
  Dado que el recálculo en cascada detecta que "Pan flauta" cayó a 31.73% de margen (mínimo requerido 55%)
  Cuando el backend dispara el webhook hacia n8n
  Entonces el dueño de "Panadería Central" debe recibir un email en su bandeja de entrada
  Y el asunto debe indicar "[MargenX ALERTA] Producto con margen bajo detectado"
  Y el cuerpo debe incluir el enlace directo para modificar el precio de venta
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar el flujo disparando un aumento en *Harina 000* y verificar la recepción del correo en Hotmail/Gmail en menos de 15 segundos.

---

### Definition of Done (DoD)
- [ ] Plantilla HTML validada contra filtros de spam (cero imágenes rotas o fuentes bloqueadas).
- [ ] Workflow exportado y versionado en `infra/n8n/workflows/alertas-margen.json`.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-DEVOPS-05] Script de Monitoreo de Memoria VPS y Alertas a Discord (#172)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 19/10/2026
* **Target Date:** 21/10/2026
* **Priority:** P2
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#179`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como Lead DevOps, quiero un script de monitoreo automático que supervise el uso de memoria RAM de la VPS y alerte al canal de Discord del equipo si el consumo supera el 85%, para prevenir caídas de contenedores por OOM Killer durante la ingesta masiva.

---

### Alcance Técnico
- Crear el script en la VPS: `/opt/margenx-infra/scripts/monitor-memory.sh`.
- Lógica de medición:
  - Leer memoria libre mediante `free -m` y calcular porcentaje de uso real:
    `USED_MEM_PERCENT=$(free | grep Mem | awk '{print int($3/$2 * 100)}')`
  - Si `USED_MEM_PERCENT > 85`:
    - Ejecutar `docker stats --no-stream` para identificar el contenedor de mayor consumo.
    - Construir un mensaje enriquecido en Discord con Embed (Color Rojo, Consumo %, Top 3 contenedores).
    - Despachar vía `curl` al Webhook de Discord del equipo.
- Configurar tarea en `crontab` del host para ejecutarse cada 5 minutos:
  `*/5 * * * * /bin/bash /opt/margenx-infra/scripts/monitor-memory.sh > /dev/null 2>&1`
- Sincronizar el script en el repositorio bajo `infra/vps/scripts/monitor-memory.sh`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Alerta preventiva en Discord ante saturación de memoria
  Dado que el consumo de memoria en la VPS alcanza el 88% de los 8 GB reales
  Cuando el cron ejecuta "monitor-memory.sh"
  Entonces debe emitirse un mensaje automático en el canal de Discord del equipo
  Y el mensaje debe detallar el consumo exacto de los contenedores activos
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar una prueba simulada ajustando el umbral a 10% y constatar la llegada del embed a Discord con mención a DevOps.

---

### Definition of Done (DoD)
- [ ] Script testeado con permisos de ejecución (`chmod +x`).
- [ ] Crontab activo y verificado en la VPS de Donweb (`168.197.49.120`).
- [ ] PR abierto hacia `develop`.

---

# BLOQUE D: CALIDAD, TESTING Y COMERCIOS PILOTO (Leandro Herrera)

---

### [SPRINT4-QA-01] Ejecución de Pruebas In-Situ 360px en Panadería Central (#173)
**[Metadatos del Tablero]**
* **Assignee:** Leandro Herrera (@LeanHerrera97)
* **Start Date:** 12/10/2026
* **Target Date:** 14/10/2026
* **Priority:** P1
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#179`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como QA Lead y Enlace con Comercios Piloto, quiero ejecutar el protocolo formal de pruebas in-situ (#126) sobre teléfonos reales en el mostrador de Panadería Central, registrando evidencia y obteniendo el acta de conformidad firmada para cumplir con la exigencia metodológica de la cátedra.

---

### Alcance Técnico
- Coordinar y presentarse en el local de *Panadería Central* durante el horario de atención al público.
- Ejecutar los 3 casos definidos en `docs/qa/protocolo-pruebas-insitu-sprint3.md`:
  1. **TC-INSITU-01:** Carga rápida de costo de harina con una sola mano frente al mostrador.
  2. **TC-INSITU-02:** Consulta de precios de venta con usuario `colab.panaderia@hotmail.com` (verificación de cero fugas de márgenes).
  3. **TC-INSITU-03:** Formulario bottom-sheet con teclado virtual abierto sin tapar botones de acción.
- Completar la bitácora de sesión con fotos y videos de los teléfonos reales.
- Redactar y versionar el acta de conformidad en `docs/retrospectivas/acta-pruebas-insitu-panaderia.md`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Validación presencial ergonómica exitosa en mostrador real
  Dado el encargado de Panadería Central operando la app en producción "https://margenx.tech"
  Cuando actualiza un precio de materia prima mientras atiende a un cliente
  Entonces la operación debe completarse en menos de 30 segundos sin utilizar una segunda mano
  Y no debe existir ningún desbordamiento horizontal en la pantalla
```

---

### Estrategia de Pruebas (QA)
- [ ] Verificar personalmente que el Colaborador de salón no perciba ningún parpadeo de costos antes de firmar el acta.

---

### Definition of Done (DoD)
- [ ] Acta de conformidad firmada y escaneada en `docs/retrospectivas/`.
- [ ] Incidencias o fricciones detectadas cargadas como issues en GitHub con etiqueta `triage`.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-QA-02] Suite E2E Playwright de Recálculo en Cascada y Alertas (#174)
**[Metadatos del Tablero]**
* **Assignee:** Leandro Herrera (@LeanHerrera97)
* **Start Date:** 18/10/2026
* **Target Date:** 20/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#176`
* **Bloqueado por:** `#28`, `#167`, `#171`

### Historia de Usuario
Como QA Engineer, quiero automatizar una suite de pruebas End-to-End con Playwright que valide de punta a punta que la modificación del costo de un insumo impacte en el semáforo visual de los productos vinculados y verifique la llegada del toast informativo.

---

### Alcance Técnico
- Crear el archivo de prueba `frontend/tests/e2e/cascade-recalculation.spec.ts`.
- Automatizar el flujo completo:
  1. Iniciar sesión como Administrador de *Panadería Central*.
  2. Navegar a `/insumos`, abrir el modal de edición de "Harina de trigo 000 Olavarriense".
  3. Cambiar el costo de $742.98 a $4.500,00 y guardar.
  4. Validar la aparición del toast de recálculo: *"Se actualizaron los costos de N recetas vinculadas"*.
  5. Navegar a `/productos` y constatar que el producto "Pan flauta — 1 kg" exhiba el badge rojo `"Margen Bajo (31.7%)"`.
  6. Verificar que en la pestaña Network la API devuelva los productos críticos en el payload JSON.
- Integrar la suite en el workflow de CI de GitHub Actions (`ci.yml`).

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Auditoría automatizada de recálculo en cascada en navegador
  Dado un test de Playwright ejecutándose en viewport móvil de 360px
  Cuando incrementa el costo de una materia prima clave
  Entonces el semáforo visual de los productos afectados debe mutar a rojo sin recargar la página
  Y la prueba debe finalizar en verde en menos de 15 segundos
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar `npx playwright test cascade-recalculation.spec.ts` en modo headless y con UI interactiva verificando cero fallos por asincronía.

---

### Definition of Done (DoD)
- [ ] Selectores basados estrictamente en accesibilidad (`getByRole`, `getByText`).
- [ ] Reporte HTML generado sin advertencias.
- [ ] PR abierto hacia `develop` con CI en verde.

---

### [SPRINT4-QA-03] Pruebas de Estrés y Resiliencia con 3.000 Filas en Newman (#175)
**[Metadatos del Tablero]**
* **Assignee:** Leandro Herrera (@LeanHerrera97)
* **Start Date:** 20/10/2026
* **Target Date:** 22/10/2026
* **Priority:** P2
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#176`
* **Bloqueado por:** `#160`, `#161`, `#170`

### Historia de Usuario
Como QA Engineer, quiero ejecutar pruebas de estrés y resiliencia sobre el webhook de ingesta masiva inyectando un archivo de 3.000 filas con el 95% de códigos desconocidos, para certificar que el backend no colapse, no exceda los límites de memoria y filtre toda la polución de datos.

---

### Alcance Técnico
- Crear la colección Postman `MargenX - Ingesta Masiva & Resiliencia`.
- Generar dataset de prueba:
  - Archivo JSON con 3.000 artículos aleatorios.
  - 10 códigos correspondientes a insumos de *Panadería Central*.
  - 2.990 códigos basura (*"ART-9999", "TORNILLO-3MM", "LAVANDINA-XYZ"*).
  - Casos borde: ítems con precios nulos, caracteres especiales y números negativos.
- Ejecutar mediante Newman monitoreando la VPS (`docker stats`):
  - Tiempo de respuesta del endpoint $< 1.5$ segundos.
  - Consumo de memoria RAM de Node.js $< 350$ MB.
  - Verificación en base de datos: exactamente 10 insumos actualizados y 0 registros espurios insertados.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Resiliencia ante carga masiva de catálogo mayorista
  Dado un lote de 3.000 filas inyectado contra el webhook
  Cuando el endpoint procesa la transacción
  Entonces debe responder HTTP 200 OK informando "discarded: 2990"
  Y la memoria del contenedor backend no debe superar su límite de 512 MB
  Y ningún error 500 debe ser emitido
```

---

### Estrategia de Pruebas (QA)
- [ ] Guardar y exportar la corrida de Newman en formato CLI y HTML como evidencia para la cátedra.

---

### Definition of Done (DoD)
- [ ] Colección exportada en `backend/tests/postman/ingesta-estres.json`.
- [ ] Cero excepciones no controladas en los logs de Express.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-QA-04] Suite de Regresión General y Matriz de Defectos (#176)
**[Metadatos del Tablero]**
* **Assignee:** Leandro Herrera (@LeanHerrera97)
* **Start Date:** 22/10/2026
* **Target Date:** 23/10/2026
* **Priority:** P1
* **Estimate:** 2 SP
* **Size:** S
* **Bloquea a:** `#179`
* **Bloqueado por:** `#174`, `#175`

### Historia de Usuario
Como QA Lead, quiero ejecutar una corrida de regresión integral sobre todos los módulos del sistema (Insumos, Productos, Proveedores, RBAC, Dashboard y Webhooks), consolidando la matriz de pruebas y el registro formal de bugs para certificar el release del Sprint 4.

---

### Alcance Técnico
- Ejecutar la suite completa:
  1. Tests unitarios del backend: `npm test` (cobertura en `marginCalculator.ts`).
  2. Colecciones Newman: Insumos, Productos, Proveedores y Webhooks.
  3. Suites E2E Playwright: Auth, RBAC y Cascade Recalculation.
- Clasificar los bugs detectados bajo la taxonomía: *Crítico (Bloqueante)*, *Mayor* o *Menor (Visual)*.
- Elaborar el documento `docs/qa/reporte-calidad-sprint4.md` con las métricas finales de ejecución (tests pasados vs. fallidos, tiempos y cobertura).

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Certificación de release estable sin regresiones
  Dado el conjunto completo de pruebas automatizadas
  Cuando se ejecutan contra el entorno de Staging "https://dev.margenx.tech"
  Entonces el 100% de los tests críticos deben finalizar en Passed
  Y no debe existir ningún defecto bloqueante sin mitigar en el backlog
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecución en paralelo con registro de evidencias en capturas de pantalla para adjuntar al informe UNaB.

---

### Definition of Done (DoD)
- [ ] Reporte firmado por QA y versionado en `docs/qa/`.
- [ ] Estado de build de GitHub Actions reportado en verde en Discord.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-QA-05] Actualización del Seed Idempotente con Proveedores Mayoristas y Mapeo SKU (#180)
**[Metadatos del Tablero]**
* **Assignee:** Leandro Herrera (@LeanHerrera97)
* **Start Date:** 13/10/2026
* **Target Date:** 15/10/2026
* **Priority:** P1 (Crítica - Bloqueante de Ingesta)
* **Estimate:** 3 SP
* **Size:** S
* **Bloquea a:** `#170` (n8n POST Webhook), `#174` (Playwright E2E), `#175` (Pruebas Estrés 3K)
* **Bloqueado por:** `#159` (Migración Prisma de `slug` y `supplierCode`)

### Historia de Usuario
Como QA Lead y evaluador del sistema, quiero extender el script de datos de prueba (`prisma/seed.ts`) para sembrar proveedores reales y sus empaques mayoristas vinculados a los insumos de Panadería Central y Química GyJ con códigos de artículo (SKU), para que las pruebas automatizadas de ingesta y las demostraciones a la cátedra cuenten con mapeos preexistentes reproducibles.

---

### Alcance Técnico
- Modificar `backend/prisma/seed.ts`:
- **1. Slugs Comerciales en Cuentas:**
  - Asignar `slug: "panaderia-central"` a la cuenta `30a00000-0000-4000-8000-000000000001`.
  - Asignar `slug: "quimica-gyj"` a la cuenta `30a00000-0000-4000-8000-000000000002`.
- **2. Proveedores Reales de Panadería Central:**
  - *Molino Cañuelas* (Contacto harinas y premezclas).
  - *Distribuidora San Cayetano* (Levaduras, grasas y mantecas).
  - *Mayorista Makro* (Insumos secos y fraccionados).
  - *Distribuidora del Centro* (Lácteos y derivados).
- **3. Proveedores Reales de Química GyJ:**
  - *Química Sur Distribuciones* (Tensioactivos, sulfónico, soda cáustica).
  - *Materias Primas Industriales SA* (Fragancias, colorantes, opacantes).
- **4. Vinculación y Mapeo SKU (`SupplierIngredient`):**
  - Poblar al menos 8 equivalencias de compra por bulto cerrado basadas en el documento de especificación de abastecimiento:
    - Harina 000 $\rightarrow$ Molino Cañuelas (`supplierCode: "MC-990"`, 50 kg a $45.000, costo calculado $900/kg, `isDefault: false`).
    - Harina 000 $\rightarrow$ Distribuidora del Centro (`supplierCode: "5521"`, 50 kg a $44.000, costo calculado $880/kg, `isDefault: true`).
    - Grasa refinada $\rightarrow$ San Cayetano (`supplierCode: "GRAS-20"`, caja 20 kg a $119.800, `isDefault: true`).
    - Pasta suavi $\rightarrow$ Química Sur (`supplierCode: "QS-SUAVI-10"`, tambor 50 kg a $770.000, `isDefault: true`).
- **5. Idempotencia y Transaccionalidad:**
  - Operaciones estructuradas con `upsert` mediante claves compuestas o IDs fijos determinísticos para permitir múltiples corridas sin duplicación de registros ni fallos `P2002`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Ejecución idempotente del seed con catálogo de proveedores
  Dado el entorno local de base de datos
  Cuando el desarrollador ejecuta "npx prisma db seed" dos veces consecutivas
  Entonces la consola debe reportar finalización exitosa sin errores de clave foránea o unicidad
  Y la tabla "Supplier" debe contener exactamente los proveedores de Panadería Central y Química GyJ
  Y la tabla "SupplierIngredient" debe registrar las presentaciones mayoristas con sus códigos SKU mapeados
  Y el insumo "Harina 000" debe reflejar como costo activo el valor del proveedor predeterminado ($880.00/kg)
```

---

### Estrategia de Pruebas (QA)
- [ ] Ejecutar el seed contra una base limpia y verificar en Prisma Studio (`npx prisma studio`) la navegación relacional: `Account -> Supplier -> SupplierIngredient -> Ingredient`.
- [ ] Validar que la compilación de TypeScript para el script pase en verde: `npx tsc --project tsconfig.seed.json`.

---

### Definition of Done (DoD)
- [ ] Script `prisma/seed.ts` testeado e idempotente al 100%.
- [ ] Variables y tipos compatibles con `Prisma.Decimal`.
- [ ] Documento `docs/qa/seed-data-comercios.md` actualizado con las tablas de proveedores y códigos SKU.
- [ ] PR abierto hacia `develop` con CI en verde.

---

# BLOQUE E: DOCUMENTACIÓN Y CÁTEDRA DE METODOLOGÍAS ÁGILES (Darío Giménez)

---

### [SPRINT4-DOCS-01] Sincronización Arquitectónica del SAD y Diagramas UML/ER (#177)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 14/10/2026
* **Target Date:** 16/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** `#178`, `#179`
* **Bloqueado por:** Ninguno

### Historia de Usuario
Como Arquitecto de Software, quiero actualizar el Documento de Arquitectura de Software (SAD) y regenerar los diagramas de clases y de base de datos, para reflejar fielmente la inclusión de Proveedores, Historial de Precios y los Webhooks de ingesta, eliminando discrepancias históricas.

---

### Alcance Técnico
- Editar `docs/Arquitectura-Software-(SAD).md`:
  - **REGLA MANDATORIA:** Purgar cualquier número de issue efímero (`#XX`) del cuerpo del texto, manteniendo títulos técnicos formales.
  - Actualizar la Sección 3 (Modelo de Datos):
    - Incorporar las entidades `Supplier`, `SupplierIngredient` y `PriceHistory`.
    - Explicar la regla relacional `onDelete: Cascade` en base de datos protegida por software (`409 Conflict`) en la API.
  - Actualizar la Sección 1 y 2:
    - Documentar la solución al riesgo de negocio observado por Romina Romero (*Gestión de Proveedores sin Sistemas Integrables* mediante calculadora de bultos e ingesta n8n).
  - Regenerar y vincular imágenes en alta resolución en Google Drive / Markdown:
    - Diagrama Entidad-Relación (Físico y Lógico).
    - Diagrama de Clases UML actualizado.
    - Diagrama de Despliegue con límites de memoria y subdominios SSL de la VPS.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Consistencia absoluta entre código de base de datos y SAD
  Dado el esquema real en "schema.prisma"
  Cuando un evaluador docente compara el archivo con los diagramas del SAD
  Entonces todas las tablas, relaciones, claves foráneas e índices deben coincidir al 100%
  Y no debe existir mención a numeraciones de issues de planificación desactualizadas
```

---

### Estrategia de Pruebas (QA)
- [ ] Auditoría cruzada por Mauricio (Lead Backend) validando que no falte ningún campo del modelo de datos en los diagramas.

---

### Definition of Done (DoD)
- [ ] Diagramas exportados en PNG/SVG en alta resolución con enlaces operativos.
- [ ] SAD actualizado y commiteado con convención `docs(sad):`.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-DOCS-02] Registro de Decisión Arquitectónica ADR-004: Margen sobre Ventas vs Markup (#178)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez (@dgimenezdeveloper)
* **Start Date:** 16/10/2026
* **Target Date:** 18/10/2026
* **Priority:** P1
* **Estimate:** 2 SP
* **Size:** S
* **Bloquea a:** `#179`
* **Bloqueado por:** `#177`

### Historia de Usuario
Como Product Manager y Arquitecto, quiero documentar formalmente mediante un Architectural Decision Record (ADR) la justificación de por qué MargenX calcula la rentabilidad sobre el precio de venta y cómo se modela el caso de comerciantes que pretenden aumentos superiores al 100% (Markup).

---

### Alcance Técnico
- Crear el archivo `docs/adr/0004-calculo-margen-ventas-vs-markup.md`.
- Estructura obligatoria del documento:
  1. **Título y Estado:** `ADR-004: Adopción del Margen Comercial sobre Precio de Venta (Profit Margin) en lugar del Recargo sobre Costo (Markup)` — Aceptado.
  2. **Contexto:**
     - En la práctica comercial PyME, los comerciantes confunden "ganar el 100%" con duplicar el costo (Markup de 100% = Margen del 50%).
     - Si se calcula rentabilidad sobre el precio de venta: $\text{Margen} = \frac{\text{Venta} - \text{Costo}}{\text{Venta}} \times 100$. Un margen nunca puede superar matemáticamente el 100% a menos que el costo sea negativo (absurdo).
  3. **Decisión:**
     - MargenX adopta el estándar financiero internacional de Margen Bruto sobre Ventas como métrica rectora.
     - Para satisfacer la necesidad del usuario que fija precios multiplicando su costo (Markup), el simulador reactivo ofrece sugerencias porcentuales (+5%, +10%, etc.) pero liquida siempre el margen real sobre el ticket de venta.
  4. **Consecuencias y Mitigaciones:**
     - Claridad contable para el dueño (sabe exactamente qué porcentaje de cada $1.000 que entran a caja es ganancia limpia).
     - Validación Zod acotada a $<100\%$ en margen global y $<999.99\%$ en la base de datos para prevenir inconsistencias numéricas.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Consulta de justificación matemática en la documentación técnica
  Dado un evaluador de cátedra que audita las fórmulas financieras de la app
  Cuando consulta "docs/adr/0004-calculo-margen-ventas-vs-markup.md"
  Entonces debe encontrar la demostración matemática de la fórmula elegida
  Y la fundamentación comercial de por qué protege al comerciante de la ilusión inflacionaria
```

---

### Estrategia de Pruebas (QA)
- [ ] Revisión del documento por Leandro (QA) verificando coherencia con los casos de prueba de `reporte-precision-sprint2.md`.

---

### Definition of Done (DoD)
- [ ] Estructura estándar ADR (Contexto, Opciones, Decisión, Consecuencias).
- [ ] Versionado en Git junto al código.
- [ ] PR abierto hacia `develop`.

---

### [SPRINT4-DOCS-03] Consolidación de Documentación Ágil y Reporte de Entrega 5 UNaB (#179)
**[Metadatos del Tablero]**
* **Assignee:** Darío Giménez
* **Start Date:** 22/10/2026
* **Target Date:** 24/10/2026
* **Priority:** P1
* **Estimate:** 5 SP
* **Size:** M
* **Bloquea a:** Entrega 5 Campus UNaB (24/10/2026 23:59 hs)
* **Bloqueado por:** `#166`, `#172`, `#173`, `#176`, `#177`, `#178`

### Historia de Usuario
Como Scrum Master y equipo de ingeniería, queremos compilar el informe oficial de avance del Sprint 4 siguiendo con exactitud la plantilla de 7 puntos de la docente Romina Romero y consolidar el documento de Metodologías Ágiles, para garantizar la máxima calificación académica y certificar la evolución del proyecto.

---

### Alcance Técnico
- **Consolidación del Documento de Metodologías Ágiles (`.docx.md`):**
  - Actualizar los Casos de Uso (CU) incorporando la Ingesta de Proveedores y la Gestión de Cuarentena.
  - Sincronizar el diagrama de despliegue y modelo físico con las tablas reales de la base de datos `margenx_prod`.
- **Confección del Entregable 5 (`docs/entregables/entrega-pps-sprint-4.md`):**
  - Aplicar la plantilla obligatoria sin alterar el orden:
    1. *Sprint, fechas e integrantes:* Participación y horas dedicadas por integrante (Darío, Mauri, Fede, Lean).
    2. *Comprometido vs. completado:* Las 22 issues del Sprint 4 detalladas con estado y PRs mergeados.
    3. *Demo:* URLs en vivo (`https://margenx.tech`), healthchecks y casos verificables (Ingesta n8n, calculadora mayorista, roles y semáforo sin parpadeo).
    4. *Commits del período:* Hashes cortos auditados por cada hito y link al compare `v0.4.0...v0.5.0`.
    5. *Impedimentos:* Mitigación de la deuda técnica de archivos monolíticos y cierre definitivo de la #28.
    6. *Horas dedicadas:* Acumulado histórico del proyecto ($\approx 440\text{ h}$).
    7. *Compromiso del próximo período:* Objetivos del Sprint 5 (Smart Purchasing, Backup y Reporte PDF).
- Exportar a PDF bajo la norma estricta: `MargenX_Entrega5.pdf`.

---

### Criterios de Aceptación (Gherkin)
```gherkin
Escenario: Verificación de estructura del entregable docente
  Dado el archivo generado "MargenX_Entrega5.pdf"
  Cuando se audita frente a las directivas de Romina Romero
  Entonces debe contener exactamente los 7 puntos en el orden estipulado
  Y debe incluir hashes reales de commit por cada funcionalidad entregada
  Y debe reflejar las respuestas explícitas a los tres puntos de feedback previos
```

---

### Estrategia de Pruebas (QA)
- [ ] Verificar que todos los enlaces a GitHub (PRs, compare y tablero) sean públicos y navegables.

---

### Definition of Done (DoD)
- [ ] Documento PDF compilado y subido al campus virtual antes de las 23:59 hs del 24/10/2026.
- [ ] Release formal `v0.5.0` taggeado y desplegado a producción en `margenx.tech`.
- [ ] Notificación final en Discord al equipo y acta de cierre archivada.

---


