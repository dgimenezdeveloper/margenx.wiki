
## Proyecto: MargenX — Control de Márgenes en Tiempo Real

---

## **0. Estructura del Equipo**

El equipo está compuesto por 4 personas. El Scrum Master ya asume los roles de **Scrum Master, DevOps y Arquitecto de Automatización (n8n)**. Los 3 roles restantes se asignan de forma estratégica para cubrir todo el ciclo de vida del producto sin solapamientos innecesarios ni cuellos de botella.

### Rol 2 — Lead Frontend & UX/UI Mobile-First
**Responsabilidad principal:** dueño de toda la capa de presentación (React + TypeScript + Vite + Tailwind). Es quien traduce las historias de usuario en pantallas funcionales, garantiza el cumplimiento mobile-first (RNF-02) y mantiene la consistencia visual del dashboard de márgenes, que es la pieza central de la demo.
- Implementación de componentes reutilizables (tablas, badges de margen, formularios de receta con líneas dinámicas).
- Integración con la API del backend (fetch/React Query) y manejo de estados de carga/vacío/error en el cliente.
- Responsable de que el recálculo en vivo (RNF-04) se sienta fluido en la interfaz.
- Co-responsable, junto al Lead Backend, del cumplimiento de accesibilidad básica (labels, contraste, no depender solo del color).

### Rol 3 — Lead Backend & Data Architect
**Responsabilidad principal:** dueño del modelo de datos, la API REST y la lógica de negocio del cálculo de costos/márgenes. Es quien garantiza la integridad referencial y el correcto diseño transaccional del sistema.
- Diseño y evolución del esquema Prisma/PostgreSQL (Cuentas, Usuarios/Roles, Insumos, Productos, Recetas).
- Implementación de los endpoints REST y de la lógica de recálculo en cascada (RF-08).
- Implementación de la autenticación con Supabase Auth/Clerk y el control de acceso por rol a nivel de API (no solo en el frontend — clave para RNF-09).
- Disparo de los webhooks salientes hacia n8n en los eventos de negocio definidos en la Sección 2.

### Rol 4 — QA Engineer & Product Owner de Apoyo
**Responsabilidad principal:** dueño de la calidad del producto y guardián del alcance. Actúa como Product Owner de apoyo (valida que cada historia cumpla su criterio de aceptación antes de darla por cerrada) y como responsable de testing automatizado.
- Redacción y mantenimiento de los criterios de aceptación en formato Gherkin junto al Scrum Master.
- Desarrollo y mantenimiento de la suite de pruebas E2E con Playwright y colecciones de API (Postman/Newman).
- Autoría y actualización del script de seed de datos realistas.
- Responsable de la documentación funcional (README, manual de usuario básico) y de mantener la Definition of Done como checklist activo en cada sprint review.

> **Nota de diseño de equipo:** con 4 personas y un cronograma ajustado, se evita deliberadamente tener un rol de "Product Owner" 100% dedicado sin carga técnica — en un equipo de este tamaño, cada persona debe producir software. El rol de PO se reparte entre el Scrum Master (visión de producto y priorización) y el QA (validación de que lo construido cumple lo pedido).

---

## **1. Definición del MVP y Recorte de Alcance**

### Problema real y modelo de negocio
Los dueños de comercios gastronómicos chicos y emprendimientos de producción artesanal fijan precios de venta a partir de una estimación inicial de costos que rara vez actualizan. Cuando sube el precio de un insumo, el margen real de un producto puede caer por debajo de lo rentable sin que el dueño lo note, hasta que ya vendió varias unidades a pérdida. **Modelo de negocio:** SaaS B2B multiempresa, monetizable por suscripción mensual por cuenta/comercio (fuera del alcance técnico del MVP, pero es el marco de negocio que justifica las decisiones de arquitectura multiempresa).

### Flujo Principal Impecable (Camino Feliz)
1. El usuario (Administrador o Colaborador) inicia sesión en su cuenta de comercio.
2. Actualiza el costo de un insumo existente (ej. "Carne picada" de $3.500 a $4.200/kg).
3. El backend recalcula automáticamente el costo y margen de **todos** los productos cuya receta incluye ese insumo.
4. El Dashboard refleja en vivo la tabla de productos ordenada por margen, marcando en rojo los que cruzaron el umbral mínimo.
5. Se dispara un webhook hacia n8n, que envía una alerta por email al Administrador.
6. El Administrador entra al detalle del producto en alerta, revisa el desglose de costos y decide ajustar el precio de venta.

Este es el único flujo que debe funcionar de punta a punta, sin fricciones, errores ni estados intermedios rotos, para el Sprint 2 (MVP interno) y de forma pulida para el Sprint 6 (entrega final).

### Lo que NO entra en el MVP (Out of Scope explícito)
- Lectura/OCR de remitos o facturas — la carga de costos es siempre manual.
- Pasarela de pago o cobro de suscripción real.
- Sugerencia automática de precio de venta óptimo (motor de recomendación).
- Multi-sucursal dentro de una misma cuenta.
- Integración real con proveedores externos para actualización automática de costos.
- Notificaciones por WhatsApp en el flujo crítico del MVP (queda como mejora post-Sprint 4, sujeto a la disponibilidad de la cuenta de Meta Business).
- Historial completo de auditoría de cambios (más allá de lo mínimo para trazabilidad de costos).
- Cualquier funcionalidad de "chat", comentarios o colaboración en tiempo real entre usuarios.

---

## **2. Arquitectura de Integración con n8n**

### Webhooks salientes del backend (eventos trigger)

| Evento | Disparado por | Payload mínimo | Endpoint n8n |
| :--- | :--- | :--- | :--- |
| `margin.alert.triggered` | Backend, tras recalcular márgenes y detectar que un producto cruzó el umbral mínimo | `{ accountId, productId, productName, previousMargin, currentMargin, minMargin, ownerEmail }` | `POST /webhook/margin-alert` |
| `report.weekly.requested` | Cron interno del backend (o cron nativo de n8n consultando la API) cada lunes 08:00 | `{ accountId, ownerEmail, periodStart, periodEnd }` | `POST /webhook/weekly-report` |
| `ingredient.cost.updated` | Backend, en cada actualización de costo de insumo | `{ accountId, ingredientId, previousCost, newCost, updatedBy }` | `POST /webhook/ingredient-updated` (uso interno/logging) |

### Tareas resueltas por n8n
1. **Alertas de margen bajo:** al recibir `margin.alert.triggered`, n8n arma un email con el detalle del producto afectado (margen anterior vs. actual) y lo envía al Administrador de la cuenta. Este flujo es el corazón de la propuesta de valor y debe estar sólido desde el Sprint 4.
2. **Reporte PDF semanal:** n8n consulta la API del backend (`GET /api/accounts/:id/margin-report`), genera un PDF con la tabla de márgenes de todos los productos y lo envía por email al Administrador todos los lunes.
3. **(Stretch goal)** Recordatorio automático si un insumo no actualiza su costo hace más de N días.

**Regla de arquitectura:** n8n **nunca** escribe directamente en la base de datos de producción ni contiene lógica de negocio (el cálculo de margen vive exclusivamente en el backend). n8n solo consume eventos/API y orquesta notificaciones — esto mantiene el monolito como única fuente de verdad y evita acoplamientos frágiles.

---

## **3. Modelado y Diseño Orientado a Objetos (OOD)**

### Diagrama de Entidades

![][image1]

### Casos de Uso Principales con Manejo de Transacciones

**CU-01: Actualizar costo de insumo y recalcular márgenes en cascada**
- Actor: Administrador o Colaborador.
- Precondición: el insumo existe y pertenece a la cuenta del usuario autenticado.
- Flujo:
  1. El sistema valida que el nuevo costo sea numérico y positivo (RNF-05).
  2. Se actualiza `Ingredient.currentCost` dentro de una **transacción de base de datos**.
  3. Dentro de la misma transacción, se recorren todos los `ProductIngredient` que referencian ese insumo, se recalcula `Product.cost` y `Product.marginPercent` para cada producto afectado.
  4. Se hace commit de la transacción solo si todos los recálculos fueron exitosos (evita estados intermedios inconsistentes si falla un cálculo a mitad de camino).
  5. Tras el commit, se dispara de forma asíncrona (fuera de la transacción) el webhook `margin.alert.triggered` para cada producto que cruzó el umbral mínimo.
- Postcondición: todos los productos afectados reflejan su margen actualizado; se registran los eventos de alerta correspondientes.

**CU-02: Control de acceso por rol al detalle de margen**
- Actor: Usuario con rol Colaborador.
- Flujo: el Colaborador solicita el detalle de un producto. El backend valida el rol del token de autenticación **antes** de resolver la consulta y devuelve una respuesta con los campos de margen y precio de venta omitidos (no solo ocultos en el frontend — validado a nivel de API, según RNF-09).

**CU-03: Alta de ficha de producto (receta)**
- Actor: Administrador o Colaborador.
- Flujo: se crea el producto y, en la misma operación transaccional, se insertan las filas de `ProductIngredient` correspondientes a la receta, calculando el costo inicial antes de persistir.

---

## **4. Arquitectura de Despliegue y CI/CD**

### Diagrama de Despliegue (Arquitectura Híbrida)

![][image2]

### Flujo del Pipeline de GitHub Actions
1. **Trigger:** push o merge a la rama `main` (despliegue a producción) o `develop` (despliegue a un entorno de staging).
2. **Job 1 — Lint & Test:** instala dependencias, corre linter (ESLint), corre tests unitarios del backend y, en ramas de release, la suite E2E de Playwright contra un entorno efímero con base de datos de prueba.
3. **Job 2 — Build:** construye las imágenes Docker de frontend y backend, las etiqueta con el hash del commit.
4. **Job 3 — Push:** sube las imágenes a un Container Registry (Azure Container Registry).
5. **Job 4 — Deploy:** despliega la nueva imagen en Azure App Service / Container Apps mediante la CLI de Azure o la Action oficial `azure/webapps-deploy`.
6. **Job 5 — Migraciones:** ejecuta `prisma migrate deploy` contra la base de datos de la VPS como paso previo al swap de tráfico, para evitar incompatibilidades de esquema.

**Regla de DevOps:** ningún cambio llega a `main` sin pasar por Pull Request con al menos una aprobación y el pipeline de Lint & Test en verde (ver Sección 7).

---

## **5. Estrategia de Pruebas y Calidad (QA)**

### Plan de pruebas E2E con Playwright — Flujo crítico

**Suite 1: Recálculo de márgenes en cascada**
```gherkin
Escenario: Actualizar el costo de un insumo recalcula el margen de todos los productos relacionados
  Dado que existe una cuenta con el producto "Hamburguesa Clásica" que usa el insumo "Carne picada" (200g, costo $3.500/kg)
  Y el producto tiene un precio de venta de $4.500 y margen mínimo configurado en 30%
  Cuando el Administrador actualiza el costo de "Carne picada" a $4.200/kg
  Entonces el margen de "Hamburguesa Clásica" se recalcula automáticamente
  Y el producto se muestra marcado visualmente como "en alerta" si su nuevo margen es menor al 30%
  Y el Dashboard refleja el cambio sin necesidad de recargar la página
```

**Suite 2: Control de acceso del rol Colaborador**
```gherkin
Escenario: Un usuario Colaborador no puede ver el margen ni el precio de venta de un producto
  Dado que el usuario "colaborador@comercio.com" tiene rol COLLABORATOR en la cuenta
  Cuando accede a la vista de detalle del producto "Hamburguesa Clásica"
  Entonces el sistema no debe mostrar el campo de margen ni el precio de venta
  Y una solicitud directa a la API del endpoint de detalle debe responder sin esos campos, incluso si se manipula la URL directamente
```

**Suite 3: Aislamiento multiempresa**
```gherkin
Escenario: Un usuario de una cuenta no puede acceder a datos de otra cuenta
  Dado que existen dos cuentas distintas, "Cafetería A" y "Panadería B", cada una con sus propios productos
  Cuando un usuario autenticado de "Cafetería A" intenta acceder al ID de un producto perteneciente a "Panadería B"
  Entonces el sistema debe responder con un error de acceso no autorizado (403/404), sin exponer datos de la otra cuenta
```

Estas 3 suites son las **mínimas obligatorias** para el DoD del proyecto. Se ejecutan en cada Pull Request hacia `main` como parte del pipeline de CI.

### Estrategia del Script de Seed
- Ubicado en `backend/prisma/seed.ts`, ejecutable con `npx prisma db seed`.
- Genera al menos **2 cuentas distintas** (para poder demostrar y testear el aislamiento multiempresa) con datos de gastronomía realistas:
  - Cuenta 1 ("Panadería Central"): 8 insumos típicos y 4 productos con recetas cargadas.
  - Cuenta 2 ("Química GyJ"): insumos y productos de limpieza, para reforzar que los datos no se mezclan entre cuentas.
- Al menos 2 productos deben quedar deliberadamente con margen bajo o negativo desde la carga inicial, para que las alertas y el estado "en riesgo" sean visibles sin necesidad de editar nada primero.
- El script debe ser **idempotente** (se puede correr varias veces sin duplicar datos), usando `upsert` de Prisma.

---

## **6. Backlog de Producto y Sprint Planning (Sprint 0 + 6 Sprints)**

Para mitigar riesgos técnicos y asegurar la calidad del MVP exigido para el 03/10, el equipo adoptó un enfoque proactivo, iniciando el desarrollo técnico desde el día 1 mediante un **Sprint 0**. El ciclo de vida consta de 7 iteraciones exactas de 2 semanas, alineadas a los hitos de la cátedra.

### Definition of Done (DoD) — Matriz aplicable a toda historia de usuario
| Criterio | Obligatorio |
| :--- | :--- |
| Código revisado y aprobado en Pull Request por al menos 1 compañero | Sí |
| Pipeline de CI (lint + tests) en verde | Sí |
| Funcionalidad probada manualmente en el entorno de DevContainer | Sí |
| Criterios de aceptación en Gherkin cumplidos | Sí |
| Sin errores de consola ni warnings críticos en el navegador | Sí |
| Responsive verificado desde 360px de ancho | Sí (para historias de frontend) |
| Endpoints nuevos documentados (mínimo: método, ruta, payload, respuesta) | Sí (para historias de backend) |
| Desplegado y verificado en el entorno de Azure | Sí, a partir del Sprint 1 en adelante |
| Test E2E de Playwright agregado o actualizado si afecta el flujo crítico | Sí |

### Historias de Usuario Priorizadas por Sprint (Alineado a Hitos de Cátedra)

**Sprint 0: Setup Técnico y Arquitectura (22/08 al 05/09)**
*   *Foco:* Infraestructura base, DevContainers, despliegue de VPS (PostgreSQL + n8n), esquema Prisma y middleware de autenticación.
*   *Hito Cátedra:* Requerimientos, backlog, diseño y arquitectura (Clase 05/09).

**Sprint 1: Gestión de Insumos y Productos (05/09 al 19/09)**
*   *Foco:* CRUD completo de Insumos y Productos (sin receta), maquetado de vistas base y pipeline de CI/CD hacia Azure.
*   *Hito Cátedra:* Repositorio, ramas, PRs y CI configurado (Clase 19/09).

**Sprint 2: MVP Core — Recetas y Cálculo (19/09 al 03/10)**
*   *Foco:* Lógica transaccional de recetas (`ProductIngredient`), motor matemático de cálculo de costo/margen y primer test E2E en Playwright.
*   *Hito Cátedra:* **Sprint Review: Demo del MVP y Deploy en URL pública (Clase 03/10).**

**Sprint 3: Dashboard, Roles y Testing (03/10 al 17/10)**
*   *Foco:* Semáforo de rentabilidad visual, implementación de rol Colaborador (RBAC) para ocultar datos financieros, y pruebas de usabilidad.
*   *Hito Cátedra:* **Pruebas en clase con usuarios reales y QA (Clase 17/10).**

**Sprint 4: Recálculo en Cascada y Automatización (17/10 al 31/10)**
*   *Foco:* Motor de recálculo automático al modificar costos e integración de webhooks con n8n para alertas de margen bajo por email.
*   *Hito Cátedra:* Presentación para el Product Owner y Pitch de venta (Clase 31/10).

**Sprint 5: Reportes y Endurecimiento (31/10 al 14/11)**
*   *Foco:* Reporte PDF semanal vía n8n, optimización de base de datos, auditoría de accesibilidad/responsive (360px) y corrección de bugs de UI.
*   *Hito Cátedra:* Revisión integral y ensayo de defensa (Clase 14/11).

**Sprint 6: Cierre y Entrega Final (14/11 al 28/11)**
*   *Foco:* Congelamiento de código (Release v1.0), redacción del manual de usuario, grabación del video demo y preparación final.
*   *Hito Cátedra:* **ENTREGA FINAL (Clase 28/11).**

---

## **7. Estructura del Repositorio y Reglas de Trabajo**

### Estructura de carpetas recomendada

![][image3]

### Convención de ramas (GitFlow simplificado)
- **`main`:** rama de producción. Solo recibe merges vía Pull Request desde `develop` o desde ramas de release. Cada merge dispara el deploy a Azure.
- **`develop`:** rama de integración continua del equipo. Todas las historias terminadas se integran acá primero.
- **`feature/<nombre-corto>`:** una rama por historia de usuario (ej. `feature/margin-calculation`, `feature/collaborator-role`). Se crea desde `develop` y se mergea de vuelta a `develop` vía PR.
- **`fix/<nombre-corto>`:** para corrección de bugs detectados fuera de una historia activa.

### Reglas de Pull Requests
1. Ningún integrante mergea directamente a `main` o `develop` sin Pull Request.
2. Todo PR requiere **al menos 1 aprobación** de otro integrante del equipo (no autoaprobación).
3. El pipeline de CI (lint + tests unitarios, y E2E en PRs hacia `main`) debe estar en verde antes de habilitar el merge.
4. El PR debe referenciar la historia de usuario o el ticket del backlog que resuelve.
5. Se usa `squash merge` hacia `develop`/`main` para mantener un historial de commits limpio y legible, ideal para el repositorio de portfolio.
6. Los mensajes de commit siguen la convención `tipo(módulo): descripción breve` (ej. `feat(ingredients): agregar recálculo en cascada`), facilitando un changelog automático si se decide incorporarlo más adelante.