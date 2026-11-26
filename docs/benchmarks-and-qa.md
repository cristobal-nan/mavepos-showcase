[← Volver al README principal](../README.md) · [English overview](../README.en.md)

# Benchmarks, Rendimiento y Calidad (QA)

MavePOS valida su estabilidad funcional, visual y de rendimiento mediante pruebas automatizadas ejecutadas sobre el binario real de Electron y SQLite, complementadas con un arnés aislado de benchmarks sobre catálogos de **10.000 a 50.000 productos**.

---

## 1. Suite de pruebas automatizadas (`v1.0.16`)

La batería corre bajo **Vitest** sobre el binario real de Electron (`ELECTRON_RUN_AS_NODE=1`) validando consultas SQL, transacciones `IMMEDIATE`, 27 migraciones y paridad RAM/SQLite contra `better-sqlite3` real.

- **Validación estática:**
  - `check:rules` (lint arquitectónico, tokens de tema, paridad de versión y reglas anti *layout shift*): **0 errores**.
  - `tsc --noEmit` en `main` + `preload` (Node): **0 errores**.
  - `tsc --noEmit` en `renderer` (Web): **0 errores**.
- **Resultado global (`v1.0.16`):** **1.118 / 1.118 pruebas aprobadas** en **99 suites**.

### Distribución de cobertura por dominio (base de 97 suites / 1.078 pruebas + 2 suites / 40 pruebas de `v1.0.16`)

| Dominio | Alcance principal |
| :--- | :--- |
| **Bodega ERP, Repartos, Transferencias y Sync** | Snapshots JSON atómicos, despacho parcial sin doble descuento, libro de consumo F3 multi-día y Extras sin guía, recepción F3, catálogo consolidado y modo Bodega Pura |
| **Catálogo, Búsqueda RAM/SQLite y Proveedores** | Paridad exacta RAM vs. SQLite, reglas `%` AND y ceros iniciales, agrupación/desagrupación de variables con paridad Drive/Excel y seguridad de códigos |
| **Ventas, Cobro y Cambios** | Transacciones `IMMEDIATE`, integridad de stock y totales CLP, folios globales, cobro mixto/efectivo/crédito, protección ante cobros repetidos y cambios en ventana de 30 días |
| **Caja, Arqueo, Recargas y Depósitos** | Doble arqueo ventas/recargas, registros diarios con turno abierto, conservación de fondo sin ventas y depósitos bancarios por fecha efectiva |
| **Licenciamiento, Aislamiento ERP, BD y Config** | Estabilidad de identificador de hardware, aislamiento del grafo estático POS vs. ERP, `ErpRuntime`, `db.backup()` y restauración transaccional con rollback |
| **Clientes ERP, Créditos y Reversas** | RUT Módulo 11, cupos/sobrecupos, abonos en efectivo a caja, reversas de crédito prorrateadas y saldos a favor |
| **Impresión Térmica, ESC/POS y Documentos** | Plantillas 58/80 mm, vista previa térmica, guías de preparación/reimpresión y listas de productos |
| **Inventario, Kardex y Reportes** | Ajustes relativos/reemplazo, bloqueo de anulación de ajustes confirmados, alertas de stock bajo, agregaciones y márgenes |

---

## 2. Benchmarks de rendimiento (10.000 a 50.000 productos)

### Entorno y metodología
- **Hardware y runtime:** AMD Ryzen 5 5600X (12 hilos), 15,92 GiB RAM, Windows, Electron 31.7.7 (Chromium 126, React 18.3.1).
- **Datasets y estímulo:** catálogos deterministas de **10.000 y 50.000 productos** conducidos mediante entrada nativa de teclado (`webContents.sendInputEvent`).
- **Nota metodológica transparente:** las latencias de interacción se midieron mediante doble `requestAnimationFrame` + `MutationObserver` (proxy DOM/frame con observadores y *tracing* activos). Complementan —pero no sustituyen— las pruebas físicas con escáner HID, impresora térmica, cajón RJ11 y sincronización real de Google Drive entre equipos.

### Comparativa Antes vs. Después

| Escenario medido | Línea base (Antes) | Optimizado (Después) | Mejora destacada |
| :--- | :--- | :--- | :--- |
| **Catálogo (F2)** — Input p95 (24 escenarios, 960 eventos) | `22,3 ms` · 35 *long tasks* (máx. `106 ms`) | **`8,5 ms`** · **0 *long tasks*** (máx. `14,2 ms`) | Eliminación total de pausas > 50 ms |
| **Buscador Rápido (F10)** — Input p95 (960 eventos) | `14,1 ms` · 14 *long tasks* (máx. `67 ms`) | **`8,3 ms`** · **0 *long tasks*** (máx. `13,9 ms`) | ~23 filas DOM para 2.100 filas lógicas |
| **Repartos Inteligentes (Bodega)** — Escritura p95 | `57,1 – 124,4 ms` (*long task* `106 ms`) | **`11,2 – 12,1 ms`** · **0 *long tasks*** | Pre-indexación + ventana de filas fija |
| **Mesa de Transferencias** — Escritura p95 | `96,9 – 282,2 ms` (*long task* `319 ms`) | **`14,1 – 14,4 ms`** · **0 *long tasks*** | **85–95%** de reducción según escenario |
| **Catálogo Consolidado (50k)** — Escritura p95 | `150,0 – 163,8 ms` (*long task* `165 ms`) | **`31,1 – 37,3 ms`** · **0 *long tasks*** | Fluidez sostenida con 50.000 SKU |
| **Historial Documental** (1.000 guías, cadencia 140 ms) | 1.000 filas DOM · `352,7 ms` p95 (pausa `371 ms`) | 21 filas DOM · **`19,0 ms` p95** · **0 *long tasks*** | Apertura de 1.000 guías: `307,4 ms → 31,5 ms` |
| **Selector de Equivalentes (50k)** | `1.770,5 / 1.728,5 ms` (pausa `1.761 ms`) | **`55,3 / 51,7 ms`** (pausa máx. `50 ms`) | **~32× más rápido** (caché de ranking + corte a 50) |

---

## 3. Pruebas de estrés y auditoría WCAG AA

| Prueba especializada | Alcance | Resultado verificado |
| :--- | :--- | :--- |
| **Fallback SQLite `:memory:` + IPC real** (sin RAM) | 24 escenarios · 960 eventos · 492 invocaciones IPC | Input p95: **`12,7 ms`** (F2) / **`11,2 ms`** (F10) · Main p95: `23,2 ms` · **0 *long tasks*** |
| **Estrés de entrada extendida + remoto** | 1.400 eventos nativos (pegado 113 caracteres + borrado sostenido) | Input p95: **`9,1 – 12,5 ms`** · F10 caliente p95: `33,2 – 36,7 ms` · **0 *long tasks*** *(pico previo aislado documentado: 85,1 ms)* |
| **Estrés de payloads ERP (Bandeja)** | 5.000 parches (100 lotes) + 200 guías × 200 ítems | 301 recepciones lógicas / **20 filas DOM** · Apertura detalle 200 ítems: **`39 ms`** · **0 *long tasks*** |
| **Auditoría de estabilidad, foco, bordes y contraste WCAG AA** | 3 resoluciones (`768p` / `900p` / `1080p`) × Claro y Oscuro | **390 / 390 estados** (2.634 controles, 266 campos) + **108 / 108 contraste/geometría** · Texto ≥ 4,5:1 · **0 layout shift** |
