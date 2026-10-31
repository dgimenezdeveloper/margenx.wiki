**Fecha de Corte:** 31 de Octubre de 2026 (Post-merges en `develop`)  
**Referencia:** Deuda Técnica declarada en la **Entrega 5 (Sección 5 de `docs/entregables/entrega-pps-sprint-4.md`)** y Hallazgos de Regresión (**`docs/qa/reporte-calidad-sprint4.md`**).

---

## 1. Resumen Ejecutivo de la Deuda

En la Entrega 5 (cierre del Sprint 4), el equipo declaró formalmente **15 ítems de deuda técnica y pendientes** repartidos entre experiencia de usuario, infraestructura en la VPS, consistencia de base de datos y automatización de pruebas.

Tras la integración de los PRs de este ciclo, el balance es contundente:
* **Ítems 100 % Resueltos y Verificados en Código:** **13 de 15 (86.7 %)**.
* **Ítems Mitigados / Resueltos Operativamente:** **1 de 15 (6.7 %)**.
* **Ítems Reprogramados Justificadamente:** **1 de 15 (6.7 %)** (Multidivisa USD).
* **Efectividad Global de Liquidación:** **93.4 %**.

---

## 2. Matriz Detallada: Estado Original vs. Resolución en `develop`

### Bloque A: Fricciones de Experiencia de Usuario (UI / Frontend)

| # | Hallazgo Original (Entrega 5) | Severidad | Issue | Estado Actual | Resolución Técnica en el Repositorio |
|---|---|:---:|:---:|:---:|---|
| **1** | **El modal de compras mayoristas se cerraba sin avisar ante cambios no guardados.** | Media | `#322` | 🟢 **RESUELTO** | Se integró el estado `isDirty` de React Hook Form y se blindó el backdrop y la tecla `Escape` en `SupplierPackagingModal.tsx`, desplegando `UnsavedChangesDialog` antes de cualquier descarte accidental. |
| **2** | **Los mensajes Toast quedaban tapados detrás de modales abiertos.** | Media | `#322` | 🟢 **RESUELTO** | Se elevó el apilamiento de `ToastAlert.tsx` a `z-100`. Como los modales de mayoristas e historial usan `z-70`, las alertas ahora se renderizan siempre al frente y son descartables vía swipe o botón de cierre. |
| **3** | **Nombres de productos forzaban mayúsculas indebidas ("Pan De Campo").** | Baja | `#236` | 🟢 **RESUELTO** | Se eliminó la transformación forzada `toLowerCase()` en persistencia y `toUpperCase()` en la vista. Se respeta la tipografía elegida por el usuario y se garantiza unicidad insensible a mayúsculas. |
| **4** | **Páginas con fallos de API mostraban pantallas en blanco o "0 productos".** | Media | `#257` | 🟢 **RESUELTO** | Se implementó el componente reutilizable `ErrorState.tsx` (`min-h-[44px]`, WCAG AA) con botón de reintento en `/dashboard`, `/insumos` y `/proveedores/cuarentena`. Se eliminaron los textos técnicos en inglés ("Failed to fetch"). |

---

### Bloque B: Reglas de Dominio, Base de Datos e Integridad

| # | Hallazgo Original (Entrega 5) | Severidad | Issue | Estado Actual | Resolución Técnica en el Repositorio |
|---|---|:---:|:---:|:---:|---|
| **5** | **Consulta sobre `salePrice: 0` (Borrador vs. Costeado) y defecto QA4-02.** | Media | `#242` | 🟢 **RESUELTO** | Se implementó la regla condicional en `products.ts`: `salePrice = 0` se admite **únicamente** si el producto no tiene insumos (`ingredients: []`). Si tiene receta activa, se exige `salePrice > 0`, devolviendo `HTTP 400` en caso contrario. |
| **6** | **Colisión de nombres duplicados por diferencia de mayúsculas ("Pan" vs "pan").** | Media | `#242` | 🟢 **RESUELTO** | Migración `20261030224224` con índices únicos SQL nativos `(accountId, lower(name))` en `Supplier`, `Ingredient` y `Product`. `errorHandler.ts` traduce el error relacional `P2002` a `HTTP 409 Conflict` con mensajes específicos en español. |
| **7** | **Insumos duplicados dentro de la misma receta.** | Baja | `#242` | 🟢 **RESUELTO** | `parseRecipe` en `products.ts` valida con un `Set` la unicidad de `ingredientId` dentro del payload entrante, respondiendo `HTTP 400` antes de golpear la base de datos. |
| **8** | **Desbordes por precisión decimal en empaques mayoristas.** | Media | `#242` | 🟢 **RESUELTO** | Se fijaron expresiones regulares y topes estrictos: `packageSize` hasta 3 decimales y $\le 9.999.999,999$ (`Decimal(10,3)`), y `packagePrice` hasta 2 decimales y $\le \$99.999.999,99$ (`Decimal(10,2)`). |
| **9** | **Moneda única: base en ARS sin cotización ni conversión a USD.** | Media | SAD v2.2 | 🟡 **REPROGRAMADO** | Se definió no incorporar APIs externas bancarias (BCRA/BNA) a mitad del Sprint 5 para no poner en riesgo la estabilidad del release v0.6.0. Se posterga justificadamente a Fase 2 (Sprint 6). |

---

### Bloque C: Infraestructura, Seguridad y Entorno de Producción

| # | Hallazgo Original (Entrega 5) | Severidad | Issue | Estado Actual | Resolución Técnica en el Repositorio |
|---|---|:---:|:---:|:---:|---|
| **10** | **Sin backup automatizado de PostgreSQL en la VPS Donweb.** | Media | `#239` | 🟢 **RESUELTO** | Backup diario programado en crontab a las 03:00 hs ART con compresión nativa `pg_dump -Fc` zlib. Retención rotativa (7 diarios, 4 semanales), alertas a Discord y script de ensayo de restauración `restore-test.sh` (< 1 s). |
| **11** | **Sesión de Clerk pedía verificación por dispositivo nuevo recurrentemente.** | Media | `#238` | 🟢 **RESUELTO** | Migración hacia la cuenta empresarial `margenx.saas` con separación de instancias de desarrollo (`dev.margenx.tech`) y producción (`margenx.tech`). Llaves versionadas en `docker-compose.prod.yml`. |
| **12** | **La imagen de producción no podía ejecutar seeds por poda de `tsx`.** | Baja | `#240` | 🟢 **RESUELTO** | Creación del script `infra/scripts/seed-remoto.sh`: compila localmente los seeds con TypeScript, valida migraciones, hace dump previo de seguridad y corre la siembra en un contenedor efímero temporal. |
| **13** | **Producción sin cuenta Demo sembrada ni pruebas en vivo.** | Media | `#240` | 🟢 **RESUELTO** | Usuarios `demo-admin` y `demo-colab` creados en Clerk Prod; base sembrada con proveedores; verificación en vivo del webhook `supplier-prices` (`401` sin secreto) y `APP_BASE_URL` fijado en la VPS. |
| **14** | **Limpieza de variables huérfanas y credenciales de conexión en docs.** | Media | `#268` | 🟢 **RESUELTO** | Depuración de `.env.example`, migración de correos al dominio RFC 2606 (`seed.example.test`), eliminación de variables obsoletas de puertos y restricción de Postgres al loopback `127.0.0.1`. |
| **15** | **IP de la VPS expuesta en el historial previo de Git.** | Media | `#266` | 🔵 **MITIGADO** | Endurecimiento perimetral: SSH configurado exclusivamente por clave pública (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`), puertos restringidos y base de datos cerrada al tráfico exterior. |

---

## 3. Impacto en las Métricas de Calidad y Testing (QA)

| Dimensión de Calidad | Estado en Entrega 5 (Sprint 4) | Estado Actual en `develop` (Sprint 5) | Delta de Mejora |
| :--- | :---: | :---: | :---: |
| **Cobertura de Backend** | 51.0 % (171 tests) | **91.68 % de líneas** (216 tests) | 🟢 **+40.68 pp** (supera el umbral del 90%) |
| **Cobertura de Frontend** | Sin medición automatizada | **$\ge 90.0 \%$ de líneas** (99 tests) | 🟢 Compuerta estricta en Vitest v8 activa |
| **Colecciones Postman / Newman** | 12 fallos (QA4-01 a QA4-09) | **0 fallos (100 % Passed en las 6 colecciones)** | 🟢 Contratos sincronizados al 100% |
| **Comentarios de Revisión Pendientes** | 28 observaciones sin clasificar | **0 pendientes** (11 resueltos, 5 issues abiertas) | 🟢 Trazabilidad limpia bajo `review-followup` |
| **Seguridad de Dependencias** | No auditado en CI | `Dependency Audit` obligatorio en `ci.yml` | 🟢 0 vulnerabilidades en dependencias prod |
