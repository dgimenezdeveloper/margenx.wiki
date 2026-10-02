# Documento de Transición y Planificación Estratégica Integral — MargenX

* **Fecha de corte:** 2 de octubre de 2026
* **Marco del proyecto:** Prácticas Profesionales Supervisadas (PPS) — Tecnicatura Universitaria en Programación (UNaB)
* **Entorno activo:** Staging verificado (`https://dev.margenx.tech/`)
* **Hito inmediato:** Demostración pública evaluativa del MVP Core (Sprint 2) — 3 de octubre de 2026
* **Próxima iteración:** Sprint 3 (Dominio Multi-Proveedor, RBAC y Estabilidad UX)
* **Destino:** Wiki oficial del repositorio (`dgimenezdeveloper/margenx`)

---

## 1. Estado de Situación Real (Baseline - Cierre de Sprint 2)

El desarrollo del MVP Core concluyó satisfactoriamente. Los flujos esenciales de cálculo de costos, formulación de recetas, autenticación asimétrica delegada y despliegue continuo hacia el servidor VPS de Donweb se encuentran operativos y validados.

### Verificaciones técnicas sobre el código base (`develop`):
* **Cálculo Financiero de Alta Precisión (ACID):** El motor financiero en `backend/src/services/marginCalculator.ts` opera con `Prisma.Decimal`, erradicando discrepancias por redondeo de punto flotante de JavaScript. La creación y edición de productos con sus listas de materiales (BOM) se ejecutan bajo transacciones atómicas (`prisma.$transaction`).
* **Protección contra Desbordamiento Numérico en Base de Datos:** Se auditó `backend/src/routes/products.ts` (líneas 53-82). El backend valida previamente los límites de almacenamiento de PostgreSQL: `MAX_MONEY_VALUE` (`99999999.99` para columnas `Decimal(10,2)`) y `MAX_PERCENT_VALUE` (`999.99` para columnas `Decimal(5,2)`). Cualquier exceso devuelve HTTP 400 antes de tocar la base de datos, y `backend/src/middlewares/errorHandler.ts` captura el error `P2020` como red de seguridad global. La suite `products.test.ts` cuenta con cobertura completa de estos límites.
* **Ratificación del Patrón Mobile-First en Ficha de Producto:** Se desestimó la propuesta de aplanamiento de la vista `/productos/:id`. Se ratifica la arquitectura basada en Drawer / Bottom Sheet para el simulador de precios en pantallas táctiles de 360px:
  * La barra fija inferior expone de forma permanente el estado financiero del producto (`Precio`, `Ganancia`, `Costo` y porcentaje de margen con semáforo de color).
  * El botón `[Ajustar Precio]` despliega el panel inferior modal nativo, permitiendo ajustes rápidos sin obligar al comerciante a desplazarse verticalmente a través de recetas con múltiples insumos.
* **Gestión Metodológica de la Issue #28:** La lógica transaccional básica de recálculo en cascada al modificar un insumo está implementada en `backend/src/routes/ingredients.ts`. Por decisión de producto y arquitectura, las características avanzadas (optimización Zero-Variation para ignorar variaciones nulas y estructuración del payload para webhooks de n8n) permanecen formalmente planificadas para el Sprint 4 en estado "To Do" en el tablero de GitHub Projects.

---

## 2. Backlog Pendiente y Deuda Técnica Detectada

Durante la auditoría integral cruzada entre el código fuente, la base de datos y la experiencia de uso en dispositivos móviles, se identificaron los siguientes puntos de atención:

1. **Inconsistencia por Edición en Línea de Recetas:** En `/productos/[id]`, las filas de ingredientes cuentan con casilleros `<input>` que disparan una petición PUT al backend por cada pulsación de tecla (`onChange`) sin temporizador de espera (*debounce*). Cuando el usuario borra el contenido para reescribirlo, se envía `quantity: 0`, lo que vulnera la validación del backend y dispara un mensaje de error no deseado (*toast*).
2. **Acciones Destructivas sin Confirmación Preventiva:** 
   * La eliminación de un insumo dentro de una receta en `/productos/nuevo` y `/productos/[id]` se ejecuta al tocar el ícono del tacho de basura sin advertencia previa. En `/productos/[id]`, esto desencadena una mutación inmediata en la base de datos.
   * El botón de cierre de sesión (*Logout*) en el perfil y en la barra de navegación expulsa al usuario y destruye las cookies de forma instantánea al tocarlo.
   * En `/insumos`, hacer clic accidentalmente en el fondo oscuro (*backdrop*) del modal descarta los datos ingresados sin confirmación.
3. **Falso Positivo Financiero en Simulador por Redondeo:** El uso de `Math.round()` en la proyección del precio de venta por margen sugerido provoca que, ante costos fraccionarios, el valor redondee hacia abajo, arrojando márgenes como 29.9% frente a un objetivo de 30.0%. Esto activa erróneamente alertas de bajo margen.
4. **Ergonomía de Botonera Incremental:** Los botones `+5%` y `+10%` en el simulador conservan un estilo visual de selección fija (`bg-indigo-600`), confundiéndose con controles excluyentes cuando en realidad son acumuladores que requieren retroalimentación táctil transitoria.
5. **Sobrecarga de Datos en Dashboard (N+1 / Over-fetching):** El panel principal descarga los catálogos completos para calcular en el navegador el margen promedio y los productos en riesgo, lo que comprometerá el rendimiento al escalar la cantidad de registros.
6. **Carencia de Paginación en Vistas de Catálogo:** El frontend no envía los parámetros `page` y `limit`, forzando la transferencia completa de tablas desde la API.

---

## 3. Plan de Acción Inmediato (Protocolo de Estabilidad para la Demo)

Para salvaguardar la estabilidad durante la presentación ante la cátedra y los clientes evaluadores, rigen las siguientes directivas:

* **Code Freeze:** Prohibida la incorporación de modificaciones estructurales en `develop` durante las 24 horas previas a la evaluación.
* **Carga de Datos Idempotente:** Ejecutar `npx prisma db seed` en Staging y Producción para garantizar la presencia de los datos testigo de *Panadería Central* y *Química GyJ*.
* **Sincronización del Equipo de QA:** Todo el equipo debe verificar que su rama local esté actualizada con `git checkout develop && git pull origin develop` para validar sobre la versión oficial.

---

## 4. Hoja de Ruta Futura

* **Sprint 3 (03/10 al 16/10):** Dominio Multi-Proveedor, segmentación de permisos RBAC para rol Colaborador, resolución de deuda técnica en Dashboard mediante endpoints agregados y estabilización defensiva de la interfaz móvil.
* **Sprint 4 (17/10 al 30/10):** Automatización satélite con n8n, resolución de Issue #28 (webhooks `margin.alert.triggered` y optimización Zero-Variation), reportes ejecutivos en PDF y carga desatendida de listas de precios vía correo electrónico.

---

## 5. Backlog Consolidado de Sprint 3 (21 Issues Técnicas)

El Sprint 3 consolida un total de **21 issues**: las 14 issues planificadas de arquitectura y dominio, más las 7 issues derivadas de la auditoría de estabilidad, ergonomía UX y lógica financiera.

### Sección A: Estabilidad UX, Lógica Financiera y Diseño Defensivo (7 Issues Nuevas)

#### Issue #87: [FE] Protección de Ficha Técnica: Reemplazo de inputs editables por texto estático en recetas
* **Tipo:** Refactor UX / Prevención de Errores
* **Módulo:** `frontend/src/app/productos/[id]/page.tsx`
* **Descripción:** Eliminar los casilleros `<input>` interactivos de las filas de insumos en la lista de composición de la receta. Reemplazarlos por texto estático formateado (ejemplo: `500 gr` o `0.5 kg`). Eliminar la función `handleItemQuantityChange` y su evento `onChange`. Para modificar la composición, el usuario debe utilizar el flujo controlado de eliminación y reincorporación mediante el Bottom Sheet oficial.
* **Criterios de Aceptación:**
  * Las cantidades de los insumos se presentan en modo de solo lectura dentro de la tarjeta.
  * Se elimina la apertura involuntaria del teclado virtual al desplazarse sobre la pantalla táctil en dispositivos móviles.
  * Desaparecen las peticiones PUT concurrentes y los mensajes de error 400 por campos vacíos o en cero.

#### Issue #88: [FE] Corrección de redondeo ascendente en cálculo de margen sugerido (Math.ceil)
* **Tipo:** Bugfix de Lógica Financiera
* **Módulo:** `frontend/src/stores/useRecipeStore.ts`, `/productos/nuevo` y `/productos/[id]`
* **Descripción:** Sustituir la función `Math.round()` por `Math.ceil()` al proyectar el precio de venta sugerido en base al margen porcentual objetivo: `Math.ceil(cost / (1 - targetPercentage / 100))`.
* **Criterios de Aceptacion:**
  * Al solicitar un margen objetivo (ejemplo: 30%), el precio de venta calculado garantiza un margen matemático real igual o superior al umbral configurado (ejemplo: 30.0% o 30.3%, nunca 29.9%).
  * El producto pasa inmediatamente al estado de Margen Saludable (verde) sin falsos positivos de riesgo.

#### Issue #89: [FE] Normalización visual y retroalimentación táctil en botonera incremental (+5%, +10%)
* **Tipo:** Ergonomía UX Mobile
* **Módulo:** Simulador de Precios (`/productos/nuevo` y `/productos/[id]`)
* **Descripción:** Remover la clase de selección permanente (`bg-indigo-600`) de los botones `+5%` y `+10%`. Configurar un estilo neutral permanente con efecto táctil momentáneo (`active:scale-95` con parpadeo de transición rápida) que informe la recepción del toque sin simular un control excluyente.
* **Criterios de Aceptación:**
  * Los botones de incremento no quedan pintados de azul tras ser presionados.
  * Cada toque incrementa el precio y provee retroalimentación táctil visible.
  * El botón "Sugerir Margen" permanece como el único indicador de estado de proyección.

#### Issue #90: [FE] Ordenamiento prioritario ascendente por margen en Dashboard
* **Tipo:** Mejora de Negocio / Monitoreo
* **Módulo:** `frontend/src/app/dashboard/page.tsx`
* **Descripción:** Ordenar el listado de productos de forma ascendente tomando como criterio `marginPercent`. Los productos con margen negativo o por debajo del margen mínimo deben ubicarse al inicio de la grilla. Los productos en borrador (sin receta) se ubicarán al final.
* **Criterios de Aceptación:**
  * Los productos en estado crítico de rentabilidad aparecen en las primeras posiciones del panel.
  * El ordenamiento se actualiza de inmediato tras producirse un recálculo en cascada.

#### Issue #91: [FE] Prevención de descarte accidental en modal de insumos (Backdrop Guard)
* **Tipo:** Robustez / Prevención de Errores
* **Módulo:** `frontend/src/app/insumos/page.tsx`
* **Descripción:** Implementar una verificación previa que impida el cierre automático del modal al tocar el fondo oscuro si el usuario ingresó texto en los campos de nombre o costo.
* **Criterios de Aceptación:**
  * Tocar el fondo con campos modificados no cierra el modal de forma directa.
  * Se solicita confirmación antes de descartar la información ingresada.

#### Issue #92: [FE] Diálogo modal de confirmación preventiva para remover insumos de receta
* **Tipo:** Robustez / Prevención de Errores
* **Módulo:** `/productos/nuevo` y `/productos/[id]`
* **Descripción:** Interceptar la acción de clic sobre el ícono del tacho de basura en las filas de la receta. Desplegar un modal de confirmación con el nombre del insumo antes de removerlo del estado local o de ejecutar la mutación PUT en la base de datos.
* **Criterios de Aceptación:**
  * El ícono del tacho de basura abre un diálogo de confirmación accesible.
  * Si se cancela, la receta no sufre alteraciones ni se emiten llamadas de red.
  * Si se confirma, el insumo se remueve, se recalcula la receta, se persiste el cambio (en caso de edición) y se notifica la acción.
  * El scroll de la pantalla queda bloqueado mientras el diálogo esté visible.

#### Issue #93: [FE] Diálogo de confirmación preventiva para cierre de sesión (Logout Guard)
* **Tipo:** Usabilidad / Seguridad Operativa
* **Módulo:** `frontend/src/app/perfil/page.tsx` y `frontend/src/components/navbar.tsx`
* **Descripción:** Interceptar la llamada a `signOut()` al presionar "Cerrar Sesión". Mostrar un modal de advertencia que solicite confirmación explícita para evitar desconexiones accidentales en pantallas táctiles.
* **Criterios de Aceptación:**
  * Presionar "Cerrar Sesión" abre un modal con las opciones "Cancelar" y "Cerrar Sesión".
  * La destrucción de cookies y la redirección a la página principal solo ocurren tras la confirmación afirmativa del usuario.

---

### Sección B: Dominio Multi-Proveedor, RBAC y Rendimiento (14 Issues Originales)

* **Issue #73: [BE] Migración Prisma: Supplier, SupplierIngredient, PriceHistory**  
  Creación de tablas relacionales para soportar múltiples proveedores por materia prima y auditoría temporal de precios.
* **Issue #74: [BE] CRUD Proveedores y auditoría automática en PriceHistory**  
  Desarrollo de controladores de proveedores y registro histórico transaccional ante aumentos de costos.
* **Issue #75: [BE] Conversión de empaques mayoristas a costo unitario base**  
  Lógica matemática para desglosar costos de presentaciones comerciales (bolsas de 25 kg, bidones de 5 l) a unidades base de receta.
* **Issue #76: [BE] Middleware RBAC censurando datos financieros a COLLABORATOR**  
  Filtro de seguridad que oculta precios de venta, costos y márgenes en las respuestas de la API para usuarios operativos.
* **Issue #77: [BE] Endpoints de métricas agregadas /api/dashboard/metrics**  
  Cómputo en motor SQL de promedios, totales y conteo de productos en riesgo para subsanar la deuda técnica de rendimiento.
* **Issue #78: [FE] Dashboard real conectado a la API eliminando procesamiento en cliente**  
  Consumo del endpoint `/api/dashboard/metrics`, reduciendo la transferencia de red y el uso de memoria en dispositivos móviles.
* **Issue #79: [FE] Semáforo de Margen visual y gráficos Recharts**  
  Implementación de componentes gráficos de distribución de rentabilidad compatibles con las pautas de accesibilidad WCAG AA.
* **Issue #80: [FE] Adaptación de UI por Rol (ocultar costos a colaboradores)**  
  Sanitización de la interfaz en base a los claims del token de Clerk, restringiendo la vista de componentes financieros a colaboradores.
* **Issue #81: [FE] Modal de proveedores por insumo y calculadora de empaques**  
  Selector dinámico para asociar materias primas a proveedores específicos y desglosar empaques cerrados.
* **Issue #82: [FE] Línea de tiempo visual de historial de precios**  
  Representación visual interactiva de la variación histórica de precios de compra frente a la inflación.
* **Issue #83: [QA/PO] Protocolo de pruebas in-situ en mobile 360px con comercios piloto**  
  Validación en campo sobre mostrador real con *Panadería Central* y *Química GyJ*.
* **Issue #84: [QA] Tests E2E de seguridad y permisos RBAC en Playwright**  
  Automatización de pruebas de penetración y permisos verificando la invisibilidad de datos sensibles para rol Colaborador.
* **Issue #85: [QA] Tests de conversión de empaques en Newman/Postman**  
  Batería de pruebas automatizadas sobre algoritmos de fraccionamiento mayorista.
* **Issue #86: [DEVOPS] Optimización de imágenes Docker y límites de memoria en VPS**  
  Definición de directivas de recursos en Compose para estabilizar la memoria del servidor ante concurrencia.

---

## 6. Guía Detallada de Pruebas para la Demo en Vivo

Este protocolo establece la secuencia cronológica para la demostración ante la cátedra en el entorno de Staging (`https://dev.margenx.tech/`):

### Paso 1: Autenticación y Demostración de Seguridad
1. Abrir el navegador e ingresar a la aplicación.
2. Iniciar sesión con la cuenta administradora: `admin.panaderia@hotmail.com` (Contraseña: `MargenXDev2026.`).
3. Exhibir el Dashboard inicial. Señalar los indicadores sintéticos: Insumos Activos, Margen Promedio y Productos en Riesgo.

### Paso 2: Presentación del Escenario de Negocio
1. Acceder al módulo **Productos**.
2. Buscar "Medialunas de manteca".
3. Verificar que el producto exhibe un margen saludable (insignia verde superior al umbral configurado).
4. Plantear la hipótesis económica: *"El distribuidor mayorista aplica un incremento del 40% en el bloque de manteca debido a la inflación"*.

### Paso 3: Resolución del Problema Mediante Recálculo en Cascada (ACID)
1. Navegar a **Insumos**.
2. Localizar "Manteca en bloque mayorista".
3. Modificar el costo unitario, elevando su valor. Presionar "Guardar Costo".
4. Retornar inmediatamente al **Dashboard**.
5. Demostrar el impacto: "Medialunas de manteca" (junto a otros productos que utilizan dicho insumo) pasó de forma automática y sincronizada a la sección de **Productos en Riesgo** (alerta roja).
6. *Justificación técnica:* Explicar a la cátedra que esta actualización se produjo mediante una transacción atómica en PostgreSQL (`prisma.$transaction`), garantizando consistencia absoluta entre insumos y productos.

### Paso 4: Toma de Decisiones y Uso del Simulador
1. Hacer clic sobre el producto en riesgo desde el Dashboard para acceder a su ficha técnica.
2. Presionar el botón `[Ajustar Precio]` en la barra flotante inferior para desplegar el Bottom Sheet.
3. Presionar el botón de margen objetivo ("Sugerir Margen").
4. Mostrar cómo el sistema calcula al centavo el nuevo precio de venta al público necesario para restituir la rentabilidad.
5. Presionar "Guardar Precio" y verificar que la ficha técnica vuelve a exhibir la insignia verde de Margen Saludable.

### Paso 5: Validación de Arquitectura Mobile-First
1. Activar el modo de inspección en las herramientas de desarrollo del navegador y fijar la resolución en 360px de ancho.
2. Navegar mediante la barra de navegación inferior (*Bottom Navigation Bar*).
3. Demostrar cómo las tablas de datos se adaptan a tarjetas estructuradas, la ausencia de desbordamientos horizontales y el comportamiento nativo de los paneles modales inferiores.

---