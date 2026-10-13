### PASO 1: Que Fede limpie los títulos en GitHub (Eliminar el número viejo entre paréntesis)
Para no confundirse más, que edite los títulos quitando el número viejo que quedó al final:
* En la issue **#160**: Sacar `(#159) [Metadatos del Tablero]` y dejar:  
  `[SPRINT4-BE-02] Endpoint de Ingesta Masiva y Autorización de Webhook`
* En la issue **#161**: Sacar `(#160)` y dejar:  
  `[SPRINT4-BE-03] Filtro Anti-Pollution en Base de Datos y Actualización Batch`
* *(Hacer lo mismo con las demás: borrar el `(#XXX)` viejo del final).*

---

### PASO 2: MAPA DE DEPENDENCIAS CON LOS NÚMEROS REALES DE GITHUB (#28, #160 a #181)

```
[BACKEND - Mauri]
#28 (Cierre Cascada) ──────────┬──> #172 (n8n Alertas) ───────────┐
                               │                                  │
#160 (Webhook Ingesta POST) ───┼──> #178 (Seed Proveedores - Lean)│
                               │           │                      │
                               └──> #161 (Filtro Anti-Pollution) ─┼──> #171 (n8n Despacho HTTP)
                                           │                      │          │
                                           └──> #162 (Cuarentena) ┴──> #176 (Estrés 3K) ──> #177 (Regresión)
                                                                                               │
[FRONTEND - Fede]                                                                              │
#163 (Ficha Producto P1) ──> #164 (Ficha Producto P2) ──┬──> #168 (UI Toasts) ──> #175 (E2E) ──┤
#165 (Modularizar Insumos) ──> #166 (Modularizar Dash) ─┤                                      │
#167 (Landing Page SaaS) ───────────────────────────────┴──────────────────────────────────────┤
                                                                                               │
[DEVOPS, QA & DOCS - Darío & Lean]                                                             │
#169 (Cloudflare Catch-All) ──> #170 (n8n Parseo Excel) ───────────────────────────────────────┤
#173 (Monitoreo VPS RAM >85%) ─────────────────────────────────────────────────────────────────┤
#174 (In-Situ 360px Panadería Central) ────────────────────────────────────────────────────────┤
#179 (SAD & Diagramas UML/ER) ──> #180 (ADR-004 Margen vs Markup) ─────────────────────────────┴──> #181 (Entrega 5 UNaB)
```

---

### PASO 3: TABLA MAESTRA ACTUALIZADA (CAMPOS COMPLETOS PARA EL TABLERO)

Fede puede usar esta tabla para cargar los campos que le quedaron vacíos en el tablero (`Start date`, `Target date`, `Estimate`, `Size`, `Bloquea a` y `Bloqueado por`):

| ID Real | Título de la Issue | Asignado | Fechas (Sprint 4) | Pri | SP | Size | Bloquea a | Bloqueado por |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **#28** | [BE] Cierre Definitivo de Recálculo en Cascada y Guarda Zero-Variation | `Mau-bar-iva` | 10/10 al 12/10 | P1 | 3 | S | `#161`, `#168`, `#172`, `#175` | *Ninguno* |
| **#160** | [BE] Endpoint de Ingesta Masiva y Autorización de Webhook | `Mau-bar-iva` | 12/10 al 14/10 | P1 | 3 | S | `#161`, `#171`, `#178` | *Ninguno* |
| **#161** | [BE] Filtro Anti-Pollution en Base de Datos y Actualización Batch | `Mau-bar-iva` | 14/10 al 16/10 | P1 | 5 | M | `#162`, `#171`, `#176` | `#28`, `#160`, `#178` |
| **#162** | [BE] Endpoint de Auditoría y Cuarentena de Precios Anómalos | `Mau-bar-iva` | 16/10 al 18/10 | P2 | 3 | S | `#176` | `#161` |
| **#163** | [FE] Modularización de Ficha de Producto: Datos Maestros y BOM | `FedericoPaal` | 10/10 al 13/10 | P1 | 5 | M | `#164` | *Ninguno* |
| **#164** | [FE] Modularización de Ficha de Producto: Simulador y Modales | `FedericoPaal` | 13/10 al 15/10 | P1 | 3 | S | `#168` | `#163` |
| **#165** | [FE] Modularización de Despensa de Insumos (/insumos) | `FedericoPaal` | 15/10 al 17/10 | P2 | 5 | M | `#166` | *Ninguno* |
| **#166** | [FE] Modularización de Panel Principal (/dashboard) | `FedericoPaal` | 17/10 al 19/10 | P2 | 3 | S | `#168` | `#165` |
| **#167** | [FE] Actualización Comercial de Landing Page y Accesibilidad | `FedericoPaal` | 19/10 al 21/10 | P2 | 3 | S | `#181` | *Ninguno* |
| **#168** | [FE] Feedback Reactivo en UI ante Recálculos en Cascada | `FedericoPaal` | 21/10 al 22/10 | P2 | 2 | S | `#175` | `#28`, `#164`, `#166` |
| **#169** | [DEVOPS] Infraestructura Cloudflare Email Routing Catch-All y Alias | `dgimenezdeveloper` | 11/10 al 13/10 | P1 | 3 | S | `#170` | *Ninguno* |
| **#170** | [DEVOPS] Workflow n8n de Ingesta: IMAP Trigger y Conversión XLSX/CSV | `dgimenezdeveloper` | 13/10 al 15/10 | P1 | 5 | M | `#171` | `#169` |
| **#171** | [DEVOPS] Workflow n8n de Ingesta: Despacho HTTP y Gestión de Fallos | `dgimenezdeveloper` | 15/10 al 17/10 | P1 | 3 | S | `#176` | `#160`, `#161`, `#170` |
| **#172** | [DEVOPS] Workflow n8n de Alertas: Despacho SMTP de Márgenes Críticos | `dgimenezdeveloper` | 17/10 al 19/10 | P1 | 3 | S | `#175` | `#28` |
| **#173** | [DEVOPS] Script de Monitoreo de Memoria VPS y Alertas a Discord | `dgimenezdeveloper` | 19/10 al 21/10 | P2 | 3 | S | `#181` | *Ninguno* |
| **#174** | [QA] Ejecución de Pruebas In-Situ 360px en Panadería Central | `LeanHerrera97` | 12/10 al 14/10 | P1 | 3 | S | `#181` | *Ninguno* |
| **#175** | [QA] Suite E2E Playwright de Recálculo en Cascada y Alertas | `LeanHerrera97` | 18/10 al 20/10 | P1 | 5 | M | `#177` | `#28`, `#168`, `#172`, `#178` |
| **#176** | [QA] Pruebas de Estrés y Resiliencia con 3.000 Filas en Newman | `LeanHerrera97` | 20/10 al 22/10 | P2 | 3 | S | `#177` | `#161`, `#162`, `#171`, `#178` |
| **#177** | [QA] Suite de Regresión General y Matriz de Defectos | `LeanHerrera97` | 22/10 al 23/10 | P1 | 2 | S | `#181` | `#175`, `#176` |
| **#178** | [QA] Actualización del Seed Idempotente con Proveedores y Mapeo SKU | `LeanHerrera97` | 13/10 al 15/10 | P1 | 3 | S | `#161`, `#175`, `#176` | `#160` |
| **#179** | [DOCS] Sincronización Arquitectónica del SAD y Diagramas UML/ER | `dgimenezdeveloper` | 14/10 al 16/10 | P1 | 5 | M | `#180`, `#181` | *Ninguno* |
| **#180** | [DOCS] Registro de Decisión Arquitectónica ADR-004: Margen vs Markup | `dgimenezdeveloper` | 16/10 al 18/10 | P1 | 2 | S | `#181` | `#179` |
| **#181** | [DOCS] Consolidación de Documentación Ágil y Reporte Entrega 5 UNaB | `dgimenezdeveloper` | 22/10 al 24/10 | P1 | 5 | M | *Entrega UNaB* | `#167`, `#173`, `#174`, `#177`, `#179`, `#180` |

---

### PASO 4: ¿Quién puede empezar YA mismo sin estar bloqueado?

Pasale este resumen rápido al equipo para que nadie dude sobre qué agarrar hoy:

1. **Mauricio:** Puede trabajar YA en **`#28`** (Cierre de Cascada y Zero-Variation) y en **`#160`** (Endpoint Webhook de Ingesta). Ninguna de las dos está bloqueada.
2. **Federico:** Puede trabajar YA en **`#163`** (Modularización de Ficha de Producto P1) y **`#165`** (Modularización de Insumos). Ninguna está bloqueada.
3. **Darío:** Puede trabajar YA en **`#169`** (Cloudflare Catch-All), **`#173`** (Script de Monitoreo VPS) y **`#179`** (SAD y Diagramas). Ninguna está bloqueada.
4. **Leandro:** Puede coordinar y ejecutar YA la prueba in-situ **`#174`** en Panadería Central (no está bloqueada). En cuanto Mauri cierre la migración de `#160`, Lean agarra **`#178`** (Seed de Proveedores).