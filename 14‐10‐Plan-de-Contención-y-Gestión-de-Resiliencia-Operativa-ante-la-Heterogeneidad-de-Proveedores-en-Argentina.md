Plan de Contención y Gestión de Resiliencia Operativa ante la Heterogeneidad de Proveedores en Argentina

**Proyecto:** MargenX — Control de Rentabilidad y Costos en Tiempo Real  
**Documento:** Especificación de Resiliencia Operativa y Casos de Borde de Ingesta  
**Versión:** 1.0 (Oficial)  
**Fecha:** 14 de Octubre de 2026  
**Responsables:** Darío Giménez (DevOps/SM), Mauricio Barreras (Backend), Federico Paal (Frontend), Leandro Herrera (QA)  
**Marco Académico:** Prácticas Profesionales Supervisadas (PPS) — Universidad Nacional Guillermo Brown (UNaB)  
**Cátedra:** Lic. Romina Romero  

---

## 1. Introducción y Contexto de la Cadena de Suministro PyME

El desarrollo de sistemas de costeo orientados a microemprendimientos y PyMEs industriales en Argentina enfrenta una barrera crítica observada formalmente por la cátedra de Prácticas Profesionales Supervisadas:

> *"La PyME no tiene proveedores con sistemas que se integren: evaluar cómo manejar la gestión de la información, porque sin información no hay margen que calcular."*

En la economía real argentina, las distribuidoras mayoristas, químicas de materias primas y molinos harineros no disponen de interfaces de intercambio electrónico de datos (EDI), APIs REST públicas ni catálogos estandarizados. Por el contrario, los comercios piloto del proyecto (*Panadería Central* y *Química GyJ*) reciben listas de precios a través de canales informales (archivos adjuntos en correos electrónicos, enlaces públicos a carpetas compartidas y cadenas de mensajería instantánea en WhatsApp).

La ingesta automática de estos datos no puede depender de un formato idealizado. Este documento establece el **Plan de Contención Arquitectónica y Operativa** diseñado en MargenX para garantizar la integridad transaccional de los costos, la seguridad perimetral de la infraestructura y el blindaje financiero del comerciante frente a las anomalías de la cadena de suministro.

---

## 2. Matriz Consolidada de Riesgos y Mitigaciones

| ID | Factor de Riesgo | Impacto en el Sistema | Probabilidad | Estrategia de Mitigación en MargenX |
| :---: | :--- | :--- | :---: | :--- |
| **R-01** | **Estructura caótica en hojas de cálculo** (cabeceras en filas intermedias, solapas múltiples, nombres ambiguos). | Falla del parseador; omisión o asignación errónea de columnas de precio. | **Alta** | Algoritmo heurístico de detección de cabeceras en n8n e iteración multisolapa. |
| **R-02** | **Asimetría fiscal del IVA** (precios netos de Factura A vs. precios finales de reposición). | Subvaluación del costo de elaboración en un 10.5% o 21%; pérdida silenciosa de margen. | **Muy Alta** | Supuesto base de precio final de compra + discriminación impositiva configurable en `SupplierIngredient`. |
| **R-03** | **Discrepancia en formatos numéricos** (`$ 1.250,50` vs. `1,250.50` vs. cadenas de texto). | Conversión a `NaN` o distorsión matemática de escala por un factor de 1.000x. | **Crítica** | Función de saneamiento y normalización regex `parseArgentinePrice` previa a la serialización JSON. |
| **R-04** | **Recepción de formatos no computables** (fotografías de remitos, audios, PDFs escaneados). | Bloqueo del pipeline o expectativas infundadas de procesamiento por parte del usuario. | **Alta** | Filtro estricto de extensiones MIME y respuesta automática educativa por correo electrónico al remitente. |
| **R-05** | **Reduflación encubierta** (reducción del empaque físico conservando el mismo código SKU). | Distorsión del costo unitario calculado por kilo o litro base. | **Media** | Notificación explícita al dueño en el reporte transaccional detallando el factor de bulto aplicado. |
| **R-06** | **Ataques de denegación de servicio y adjuntos maliciosos** (macros `.xlsm`, archivos ejecutables, spam). | Compromiso de seguridad o agotamiento de CPU/RAM en el servidor VPS. | **Media** | Reglas de Cloudflare Email Routing (límite 25 MB), rechazo de ejecutables/macros y filtro Anti-Pollution en BD. |
| **R-07** | **Planillas compartidas en Google Sheets vía enlace**. | Imposibilidad de leer adjuntos binarios directos en el cliente IMAP. | **Alta** | Detección de URL por expresión regular y descarga directa de CSV público mediante `/export?format=csv`. |
| **R-08** | **Cruce accidental de listas entre comercios rivales** (diferencias de alícuotas de IIBB y fletes locales). | Filtración de acuerdos comerciales y contaminación del catálogo de costos de otra cuenta. | **Crítica** | Aislamiento estricto multi-tenant por `Account.slug` en la dirección de correo y filtro forzoso por `accountId`. |

---

## 3. Especificación Técnica de los Factores de Contención

### 3.1. Factor 1: El Caos Estructural de las Hojas de Cálculo (Excel / CSV)

#### El Escenario Real
Las listas enviadas por los distribuidores mayoristas frecuentemente incluyen logotipos institucionales, datos de contacto, condiciones de pago bancarias y leyendas legales en las primeras 5 a 10 filas. Los encabezados reales de la tabla de artículos comienzan de forma arbitraria en filas inferiores. Adicionalmente, los libros de trabajo suelen dividirse en solapas temáticas (*"Lácteos"*, *"Secos"*, *"Descartables"*).

#### Mecanismo de Contención (Workflow n8n — Issue `#170`)
1. **Inspección Heurística de Filas:**  
   El nodo de procesamiento de código en n8n no asume la fila 1 como encabezado. Ejecuta un barrido sobre las primeras 15 líneas buscando palabras clave obligatorias mediante expresiones regulares:
   - **Columna de Código:** `/(c[oó]d(igo)?|art([ií]culo)?|sku|id(_prod)?)/i`
   - **Columna de Precio:** `/(precio|costo|importe|final|neto|lista|unitario)/i`
2. **Definición Dinámica del Rango:**  
   Una vez detectada la fila que contiene ambas coincidencias, esa línea se define como índice `headerRow` y el dataset se normaliza a partir de `headerRow + 1`.
3. **Iteración Multi-Solapa:**  
   El nodo extractor procesa todas las hojas del archivo `.xlsx` de forma secuencial, agregando los registros a un único lote antes de invocar la API de MargenX.
4. **Respuesta Preventiva ante Fallo Estructural:**  
   Si el archivo no contiene columnas reconocibles como precio, n8n aborta la ejecución antes de golpear la API de Express y responde automáticamente un correo al remitente informando la imposibilidad de lectura.

---

### 3.2. Factor 2: La Asimetría Fiscal del IVA (Neto Gravado vs. Precio Final)

#### El Escenario Real
En el régimen tributario argentino:
* Los distribuidores emiten listas en valores **Netos sin IVA** (destinadas a responsables inscriptos que descuentan crédito fiscal de Factura A).
* Sin embargo, microemprendedores gastronómicos o monotributistas absorben el IVA como costo directo de la materia prima.
* **El Riesgo Financiero:** Si un molino publica la bolsa de harina a `$40.000` neto, pero el comercio abona `$48.400` final (IVA 21%), cargar el valor nominal de lista provocaría que el costo de la receta se subvalúe en un 21%, induciendo al dueño a vender a pérdida.

#### Mecanismo de Contención
1. **Regla Operativa por Defecto:**  
   MargenX establece por definición de diseño que la plataforma opera sobre el **costo final de reposición efectivamente pagado por el comercio**.
2. **Tratamiento Impositivo Configurable en `SupplierIngredient`:**  
   En la vinculación de presentación mayorista, la tabla intermedia admite la bandera impositiva del acuerdo comercial:
   ```prisma
   // Fragmento de extensión del modelo SupplierIngredient
   pricesIncludeVat Boolean @default(true)
   vatRate          Decimal @default(21.00) @db.Decimal(5, 2) // Soporte para 21% o 10.5% (harinas/carnes)
   ```
3. **Cálculo en Ingesta:**  
   Si `pricesIncludeVat === false`, el backend aplica el recargo tributario antes de dividir por el factor de bulto:
   $$\text{Precio Final} = \text{Precio de Lista} \times \left(1 + \frac{\text{vatRate}}{100}\right)$$
   $$\text{Costo Unitario} = \frac{\text{Precio Final}}{\text{Factor de Conversión}}$$

---

### 3.3. Factor 3: Normalización y Sanitización de Formatos Numéricos Locales

#### El Escenario Real
En los archivos de datos circulan indistintamente formatos numéricos internacionales (`1,250.50`), formatos hispanos (`1.250,50`) y textos que intercalan símbolos monetarios o abreviaturas (`$ 1.250.-`, `USD 15.00`, `1250 final`). El uso ingenuo de `parseFloat()` o `Number()` en JavaScript deriva en valores nulos (`NaN`) o en multiplicaciones/divisiones accidentales por 1.000.

#### Mecanismo de Contención (Función Sanizitadora Robusta)
Tanto n8n como los controladores de la API implementan el siguiente algoritmo determinístico de limpieza numérica previo a la conversión en objetos `Prisma.Decimal`:

```typescript
export function parseArgentinePrice(rawValue: unknown): number {
  if (typeof rawValue === 'number') {
    return Number.isFinite(rawValue) && rawValue > 0 ? rawValue : 0;
  }
  if (!rawValue) return 0;

  // 1. Limpieza de símbolos, espacios y caracteres no numéricos
  let str = String(rawValue)
    .replace(/[^0-9.,]/g, '')
    .trim();

  // 2. Detección de separadores combinados (Formato local: 1.250,50 -> 1250.50)
  if (str.includes('.') && str.includes(',')) {
    const lastDotIndex = str.lastIndexOf('.');
    const lastCommaIndex = str.lastIndexOf(',');
    if (lastCommaIndex > lastDotIndex) {
      // Estándar latinoamericano: puntos separan miles, coma separa decimales
      str = str.replace(/\./g, '').replace(',', '.');
    } else {
      // Estándar anglosajón: comas separan miles, punto separa decimales
      str = str.replace(/,/g, '');
    }
  } else if (str.includes(',')) {
    // Si solo tiene comas, se normaliza como punto decimal
    str = str.replace(',', '.');
  }

  const parsed = parseFloat(str);
  return Number.isFinite(parsed) && parsed > 0 ? parsed : 0;
}
```

---

### 3.4. Factor 4: Manejo de Entradas No Compatibles (PDFs Escaneados y Fotos de Remitos)

#### El Escenario Real
Los comerciantes reciben habitualmente fotografías tomadas con teléfonos celulares a remitos en papel carbónico o documentos PDF rasterizados (imágenes no seleccionables). La incorporación de motores de Reconocimiento Óptico de Caracteres (OCR) basados en redes neuronales (ej. Tesseract, AWS Textract) fue excluida del alcance del MVP debido a su alto consumo de cómputo en la VPS y a su margen de error inaceptable para variables financieras.

#### Mecanismo de Contención
1. **Validación de Cabeceras MIME en n8n:**  
   El workflow analiza la firma binaria de los adjuntos. Solo se admiten archivos con extensiones explícitas `.xlsx`, `.xls` y `.csv`.
2. **Protocolo de Notificación Educativa:**  
   Ante la recepción de archivos `.pdf`, `.jpg`, `.jpeg`, `.png` o correos sin archivos adjuntos ni enlaces válidos, n8n dispara una respuesta automática diseñada para educar al usuario sin degradar la percepción del servicio.

---

### 3.5. Factor 5: Reduflación y Variación Oculta del Factor de Bulto

#### El Escenario Real
Bajo contextos de inflación acelerada, las marcas de consumo masivo y distribuidoras mayoristas implementan frecuentemente la **reduflación** (achicar el contenido físico de los envases manteniendo el mismo código comercial).  
* *Ejemplo:* Una caja de margarina de 20 kg (`GRAS-20`) se reduce a 16 kg manteniendo el código SKU. El precio de la caja baja de `$120.000` a `$104.000`.  
* **La Falla Silenciosa:** Si el software toma el precio nuevo (`$104.000`) y lo divide por el factor histórico guardado (20 kg), computará erróneamente un costo unitario de `$5.200/kg` (simulando una baja de precio), cuando en la realidad el costo por kilo se incrementó a `$6.500/kg`.

#### Mecanismo de Contención
1. **Transparencia en el Desglose Transaccional:**  
   El correo de confirmación de ingesta despachado al titular del comercio (Issue `#171`) no se limita a informar los totales; expone de forma explícita la fórmula de cálculo aplicada sobre cada artículo actualizado:
   ```text
   • Harina 000 (Cód: MC-990): $48.000 / 50 kg = $960.00 / kg.
   • Grasa Refinada (Cód: GRAS-20): $104.000 / 20 kg = $5.200.00 / kg.
     [ADVERTENCIA: Verificá si la presentación física sigue conteniendo 20 kg].
   ```
2. **Disparador de Alerta de Salto Negativo:**  
   Si el costo unitario resultante presenta una caída repentina superior al 15% respecto al valor histórico, el ítem se marca con advertencia visual en el historial (`PriceHistory`) sugiriendo la confirmación del tamaño del bulto.

---

### 3.6. Factor 6: Seguridad Perimetral, Spam y Archivos Maliciosos

#### El Escenario Real
Las direcciones virtuales `precios-<slug>@margenx.tech` son públicas y terminan en posesión de personal administrativo externo, distribuidores y viajantes de comercio, convirtiéndose en potenciales vectores de correo no deseado (spam), ataques de phishing, archivos con macros ejecutables (`.xlsm`) o cargas masivas destinadas a saturar el espacio en disco de la VPS.

#### Mecanismo de Contención
1. **Filtro Perimetral en Cloudflare:**  
   Cloudflare Email Routing intercepta los mensajes en el borde de la red (Edge), aplicando filtrado de listas negras de IP, firmas DKIM/SPF y descartando automáticamente cualquier correo que supere el umbral de **25 MB**.
2. **Rechazo de Extensiones de Riesgo en n8n:**  
   Los flujos de automatización bloquean de forma terminante archivos con extensiones ejecutables o con soporte de macros (`.xlsm`, `.xltm`, `.vbs`, `.exe`, `.bat`).
3. **Inmunidad por Filtro Anti-Pollution (Issue `#161`):**  
   Aun si un remitente malicioso lograse enviar un archivo con 50.000 filas de artículos falsos, el backend descarta en memoria todas aquellas que no posean una correspondencia unívoca en la tabla `SupplierIngredient` vinculada a la cuenta. La base de datos relacional es 100% inmune a inyecciones de catálogo espurio.
4. **Retención en Cuarentena Preventiva (Issue `#162`):**  
   Cualquier salto de precio anómalo superior al 50% respecto al valor vigente es interceptado y derivado a la bandeja de cuarentena administrativa (`isQuarantined: true`), impidiendo que una manipulación maliciosa de precios altere los costos de elaboración del negocio.

---

### 3.7. Factor 7: Planillas Compartidas en Google Sheets vía Enlace

#### El Escenario Real
En sectores como la provisión de químicos industriales o repuestos de manufactura, los distribuidores no remiten correos periódicos con adjuntos; distribuyen un enlace persistente a una planilla compartida de Google Drive (`https://docs.google.com/spreadsheets/d/.../edit?usp=sharing`) que actualizan en tiempo real.

#### Mecanismo de Contención (Descarga a Costo $0 sin APIs de Pago)
1. **Extracción por Expresión Regular en el Cuerpo del Mensaje:**  
   Si el correo ingresado a la casilla virtual no posee archivos adjuntos, el workflow de n8n inspecciona el cuerpo del texto buscando enlaces a Google Sheets mediante la expresión regular:
   ```javascript
   const sheetMatch = emailBody.match(/docs\.google\.com\/spreadsheets\/d\/([a-zA-Z0-9-_]+)/i);
   const spreadsheetId = sheetMatch ? sheetMatch[1] : null;
   ```
2. **Descarga Directa mediante Endpoint Público:**  
   Aprovechando que las listas de distribuidores son de acceso público para lectura (*"Cualquiera con el enlace"*), n8n no invoca librerías complejas de Google Cloud ni requiere tokens OAuth. Ejecuta una petición HTTP directa al endpoint nativo de exportación de Google:
   ```http
   GET https://docs.google.com/spreadsheets/d/${spreadsheetId}/export?format=csv HTTP/1.1
   ```
3. **Convergencia Arquitectónica:**  
   El archivo CSV retornado por Google es inyectado directamente en el mismo pipeline de parseo y normalización que procesa los adjuntos tradicionales, canalizando el resultado final al endpoint estándar de la API de Express (`POST /api/webhooks/supplier-prices`).

---

### 3.8. Factor 8: Aislamiento Criptográfico y Relacional Multi-Tenant por Slug Comercial

#### El Escenario Real
En el mercado argentino, un mismo proveedor mayorista (ej. *Molino Cañuelas*) aplica listas de precios y condiciones comerciales radicalmente diferentes para distintos clientes en función de:
* Su radicación geográfica (tasas municipales de abasto, fletes locales).
* El convenio impositivo en Ingresos Brutos (ARBA, AGIP, Convenio Multilateral).
* El volumen histórico de compra o acuerdos de pago diferido.

Si el software compartiera un catálogo global centralizado de proveedores entre todas las cuentas, el precio cargado por un comercio sobreescribiría y falsearía los costos reales del resto.

#### Mecanismo de Contención (Aislamiento Total por Cuenta)
1. **Identificación Unívoca del Comercio en la Dirección Inbound:**  
   Cada cuenta comercial (`Account`) posee un identificador URL-safe único (`Account.slug`). El correo receptor asignado es exclusivo de cada empresa:
   - `precios-panaderia-central@margenx.tech`
   - `precios-quimica-gyj@margenx.tech`
2. **Extracción en n8n y Enrutamiento Seguro:**  
   n8n extrae el slug de la cabecera `To:` del mensaje entrante y lo inyecta como parámetro mandatorio en el payload enviado al backend:
   ```json
   {
     "accountSlug": "panaderia-central",
     "items": [
       { "code": "MC-990", "price": 44000 }
     ]
   }
   ```
3. **Blindaje en Consultas Relacionales (Prisma ORM):**  
   El backend resuelve la cuenta por su slug y restringe de forma forzosa cualquier actualización a las materias primas vinculadas exclusivamente a ese `accountId`:
   ```typescript
   const account = await prisma.account.findUnique({
     where: { slug: payload.accountSlug, isActive: true },
     select: { id: true }
   });

   const mapped = await prisma.supplierIngredient.findMany({
     where: {
       supplierCode: { in: incomingCodes },
       ingredient: { accountId: account.id } // Garantía inquebrantable de aislamiento
     }
   });
   ```
4. **Independencia de Costos:**  
   Aunque dos comercios utilicen materias primas del mismo molino con idéntico código (`MC-990`), los datos residen en filas independientes de la base de datos, asegurando que cada dueño monitoree sus márgenes basándose con estricta exactitud en lo que su comercio abona.

---

## 4. Arquitectura de Ejecución en Dos Capas (n8n + API de Express)

Para evitar la sobrecarga del monolito principal de Node.js con tareas pesadas de manipulación de archivos y buffers de memoria, la arquitectura desacopla el ciclo de vida de la ingesta en dos subsistemas coordinados:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       CAPA 1: INGESTA Y RESILIENCIA (n8n)                   │
├─────────────────────────────────────────────────────────────────────────────┤
│ 1. Sondeo IMAP periódico en Gmail (margenx.saas@gmail.com).                 │
│ 2. Detección y extracción de accountSlug en el encabezado "To:".             │
│ 3. Detección de adjuntos binarios válidos (.xlsx, .xls, .csv) o URL Sheets. │
│ 4. Barrido heurístico de filas para encontrar la cabecera real.             │
│ 5. Saneamiento numérico local (parseArgentinePrice).                        │
│ 6. Despacho transaccional seguro con token interno a la API de Express.     │
│ 7. Envío de resumen ejecutivo o notificación de error al titular.           │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ POST /api/webhooks/supplier-prices
                                       │ (Payload normalizado JSON)
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPA 2: LÓGICA DE NEGOCIO Y PERSISTENCIA (API)           │
├─────────────────────────────────────────────────────────────────────────────┤
│ 1. Validación de cabecera secreta interna (x-margenx-webhook-secret).       │
│ 2. Validación de esquema con Zod (supplierPricesIngestSchema).              │
│ 3. Resolución de Account por slug y verificación de estado activo.          │
│ 4. Filtro Anti-Pollution: descarte estricto de códigos sin mapeo previo.    │
│ 5. Validación de umbral de aumento (>50%) y derivación a cuarentena.        │
│ 6. Transacción ACID (prisma.$transaction):                                  │
│    - Actualización de precio en SupplierIngredient.                         │
│    - Cálculo de unitCost con precisión bancaria (Prisma.Decimal).           │
│    - Si el proveedor es predeterminado: recálculo en cascada de recetas.    │
│    - Registro cronológico en PriceHistory.                                  │
│ 7. Emisión de eventos asíncronos ante quiebres de rentabilidad.             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Plantillas de Comunicación Automática de Contingencia

Para asegurar la autonomía operativa de los comercios piloto sin requerir intervención del equipo de soporte técnico, el orquestador n8n implementa plantillas de correo automatizadas para los tres escenarios de contingencia principales:

### Plantilla A: Formato de Archivo No Compatible (Imagen o PDF)
```html
<p>Hola,</p>
<p>Recibimos una lista de precios enviada a la casilla de tu comercio, pero el archivo adjunto se encuentra en formato <strong>PDF o Imagen</strong>.</p>
<p>Por razones de precisión financiera, <strong>MargenX procesa listas en formato Excel (.xlsx, .xls) o CSV</strong>.</p>
<p>¿Qué podés hacer?</p>
<ul>
  <li>Solicitar a tu proveedor que te remita la lista de precios en formato Excel.</li>
  <li>O bien actualizar el precio del insumo de forma manual desde la sección <em>Insumos</em> en nuestra plataforma.</li>
</ul>
<p>Atentamente,<br><strong>Equipo de Operaciones de MargenX</strong></p>
```

### Plantilla B: Inconsistencia Estructural en Columnas de Precios
```html
<p>Hola,</p>
<p>Intentamos procesar automáticamente una lista de precios recibida para tu comercio, pero <strong>no pudimos identificar con certeza la columna de precios</strong> en la planilla.</p>
<p>Por favor, asegurate de que la hoja de cálculo contenga un encabezado reconocible para los importes (por ejemplo: <em>Precio</em>, <em>Costo</em>, <em>Importe</em> o <em>Final</em>) y volvé a enviarla.</p>
<p>Atentamente,<br><strong>Equipo de Operaciones de MargenX</strong></p>
```

### Plantilla C: Resumen Transaccional con Insumos en Cuarentena
```html
<p>Hola,</p>
<p>Se procesó la lista de precios de tu proveedor mayorista. A continuación, el detalle de la operación:</p>
<ul>
  <li><strong>Artículos procesados en el archivo:</strong> {{ $json.received }}</li>
  <li><strong>Insumos de tu negocio actualizados:</strong> {{ $json.updated }}</li>
  <li><strong>Filas descartadas (artículos no utilizados):</strong> {{ $json.discarded }}</li>
</ul>
{{#if $json.quarantinedCount}}
<p style="color: #b91c1c; font-weight: bold;">
  ⚠️ ATENCIÓN: Se detectaron {{ $json.quarantinedCount }} insumo(s) con aumentos superiores al 50%.
  Por seguridad, sus recetas no se modificaron y los precios quedaron retenidos para tu revisión en la bandeja de Cuarentena.
</p>
{{/if}}
<p><a href="https://margenx.tech/insumos" style="background-color: #4f46e5; color: white; padding: 10px 16px; text-decoration: none; border-radius: 8px;">Revisar Insumos en MargenX</a></p>
<p>Atentamente,<br><strong>MargenX — Control de Rentabilidad</strong></p>
```

---

## 6. Conclusión y Defensa ante la Evaluación Académica

La implementación de este plan de contingencia transforma a MargenX en un sistema con madurez técnica e ingeniería de nivel productivo:

1. **Honra la devolución docente:** Resuelve de raíz la objeción sobre la ausencia de sistemas integrados en las PyMEs, adaptando la aplicación al ecosistema heterogéneo real sin forzar a los proveedores a cambiar su operatoria.
2. **Protege la rentabilidad del cliente:** Evita pérdidas por asimetrías de IVA, previene distorsiones causadas por la reduflación de empaques y resguarda al comerciante de errores de tipeo mediante reglas de cuarentena.
3. **Garantiza la higiene de la base de datos:** El descarte estricto de artículos no mapeados asegura que la base de datos mantenga consultas veloces y un consumo de almacenamiento controlado a lo largo del tiempo.
4. **Sostiene la arquitectura a costo $0:** La utilización convergente de Cloudflare Email Routing, buzones IMAP centralizados y endpoints públicos de exportación permite escalar la solución a decenas de clientes sin incurrir en costos de infraestructura por cada nueva cuenta dada de alta.
