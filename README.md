**Español** · [English](README.en.md) · [Caso de estudio en el portafolio](https://cristobal-nanjari.vercel.app/projects/mavepos)

# MavePOS — POS Offline-First y Suite ERP Multi-Tienda (Showcase)

**MavePOS** es una aplicación comercial de escritorio para **Windows** diseñada para operar localmente sin conexión a internet (SQLite transaccional en modo WAL y catálogo *write-through* en RAM para hasta 50.000 productos), con impresión térmica híbrida, licenciamiento offline ligado a hardware y una suite ERP multi-sucursal desacoplada con sincronización diferida vía Google Drive Desktop.

Software comercial propietario de **código cerrado** ([`LICENSE`](LICENSE)): este repositorio es un **showcase técnico y de producto** (arquitectura, decisiones de diseño, benchmarks, resultados de pruebas automatizadas y capturas reales); el código fuente y los instaladores no son públicos.

**Rol y responsabilidad:** diseño y desarrollo autónomo de extremo a extremo —levantamiento operativo en comercio real, arquitectura de procesos y datos, implementación de módulos POS/ERP, integración con hardware comercial, despliegue en sucursales y evolución continua (`v1.0.0` → `v1.0.16`).

---

## Cifras clave y alcance (`v1.0.16` · corte `26-11-2026`)

| Dimensión | Alcance y fuente |
| :--- | :--- |
| **Operación comercial** *(reportada por el autor)* | Activo en **2 sucursales** (~5.500 SKU por tienda); **en una de ellas se registran más de 1.200 ventas al mes** (1.276 ventas medidas en un mes de operación lunes a sábado) |
| **Despliegue y sincronización** *(arquitectura actual)* | POS local opera sin internet; sin servidor backend propio ni costo adicional de infraestructura cloud en el despliegue actual (sincronización diferida entre tiendas vía Google Drive Desktop cuando hay conectividad) |
| **Benchmarks hasta 50.000 SKU** *(medido en arnés Electron)* | Entrada de texto **8,5 ms p95** en Catálogo (F2) y **8,3 ms p95** en Buscador (F10) sobre proxy DOM/frame · **0 long tasks** (> 50 ms) *(otros escenarios detallados en [`docs/benchmarks-and-qa.md`](docs/benchmarks-and-qa.md))* |
| **Resultados de pruebas automatizadas** *(documentados en `v1.0.16`)* | **1.118 / 1.118 pruebas aprobadas** en **99 suites** (Vitest bajo binario real de Electron + `better-sqlite3` real; tasa de aprobación, no cobertura de líneas) |
| **Persistencia y evolución** | SQLite 3 (WAL + Foreign Keys ON) · **27 migraciones** incrementales · respaldos rotativos `db.backup()` |
| **Auditoría automatizada de UI** *(resoluciones y temas probados)* | **390 / 390 estados aprobados** en chequeos automatizados de contraste WCAG AA, foco y estabilidad geométrica (768p / 900p / 1080p, claro y oscuro) |

---

## Vista previa de la interfaz

| Ventas (F1) — Modo Claro | Ventas (F1) — Modo Oscuro (Slate Profundo) |
| :---: | :---: |
| ![Pantalla de Ventas F1 en modo claro](assets/screenshots/01-ventas-claro.png) | ![Pantalla de Ventas F1 en modo oscuro Slate Profundo](assets/screenshots/11-ventas-oscuro.png) |

| Bodega ERP — Catálogo Consolidado Multi-Tienda | Reportes y Analítica (F5) |
| :---: | :---: |
| ![Catálogo consolidado multi-tienda ERP](assets/screenshots/06-bodega-consolidado-claro.png) | ![Panel de Reportes y Analítica F5](assets/screenshots/09-reportes-claro.png) |

> Todas las capturas utilizan un catálogo sintético de demostración. Consulta las **14 pantallas comentadas (10 claro + 4 oscuro)** en **[`docs/gallery.md`](docs/gallery.md)**.

---

## Módulos del sistema

### Núcleo POS (Edición base — operación local sin internet)
- **Ventas (F1) y Buscador Rápido (F10):** autofocus permanente para lector USB HID, múltiples tickets simultáneos persistidos en SQLite (`standby`), cobro mixto/efectivo/tarjeta/transferencia, folio global correlativo único y cambios de producto con ventana informativa de 30 días.
- **Productos (F2):** jerarquía `simple | variable | variation` con agrupación/desagrupación inteligente y propagación en cascada, proveedores N:M, motor de búsqueda en RAM (`%` AND y tolerancia a ceros iniciales) e importación/exportación Excel (`.xlsx`).
- **Inventario (F3):** ajustes relativos y por conteo con atajos de motivos por teclado, alertas de stock bajo, reporte diario y Kardex cronológico inmutable.
- **Corte de Caja (F4):** arqueo físico por denominaciones CLP, caja adicional de recargas con cuadre independiente, depósitos bancarios por fecha efectiva y registros diarios con vista previa de turno abierto.
- **Reportes (F5) y Configuración (F6):** KPIs, tendencias, distribución por medios de pago, top productos, impresión térmica híbrida (ESC/POS 58/80 mm + Windows Spooler RAW + A4 opcional) y respaldos rotativos consistentes con `db.backup()`.

### Suite ERP modular (Carga diferida *lazy-loaded*)
- **Clientes y Cuentas por Cobrar:** validación de RUT chileno (Módulo 11), cupos de crédito, cobro a crédito en caja (sin distorsionar el efectivo esperado), abonos atómicos a caja y reversas auditables con saldo a favor.
- **Bodega y Logística Multi-Tienda:** roles de Bodega Compleja y Bodega Simple (incluyendo modo *Bodega Pura* sin caja), sincronización diferida de *snapshots* JSON atómicos vía Google Drive Desktop, **Repartos Inteligentes** según tamaño de paquete y stock mínimo, **Mesa de Transferencias** con libro de consumo F3 y despacho parcial sin doble descuento, **Extras sin guía** separados, **Bandeja de Entrada** con recepción física auditable y **Catálogo Consolidado** con homologación en vivo por lotes (`patch_batch_*.json`).

---

## Arquitectura general

![Diagrama de arquitectura general de MavePOS](assets/diagrams/arquitectura-general.png)

| Capa | Tecnologías clave | Responsabilidad |
| :--- | :--- | :--- |
| **Renderer Process** | React 18 · TypeScript 5 · Zustand · Tailwind CSS · Recharts | Vistas operativas F1–F6/F10, caché *write-through* en RAM (`memoryCatalogStore`), tablas con ventana DOM y chunks ERP bajo demanda |
| **Preload Bridge** | Electron 31 (`contextIsolation: true`) | Puente IPC estrictamente tipado y segregado entre núcleo POS y runtime ERP |
| **Main Process** | Electron / Node.js · `better-sqlite3` (WAL) | Transacciones `IMMEDIATE`, 27 migraciones, validación de negocio, `ErpRuntime` desacoplado, licenciamiento offline y respaldos |
| **Periféricos y Sync** | `node-thermal-printer` · Windows Spooler RAW (C# GDI) · SheetJS · Google Drive Desktop | Impresión térmica 58/80 mm, apertura de cajón RJ11, escáner USB HID, intercambio `.xlsx` y paquetes JSON atómicos entre sucursales |

---

## Matriz arquitectónica de ediciones (ADR-0012)

Un único código fuente gobierna 4 combinaciones ortogonales de **Edición** y **Topología**, preservando el grafo estático limpio del POS base:

| Plan | Edición | Topología | Estado |
| :--- | :--- | :--- | :--- |
| **1. POS Monocaja** | `pos` | 1 PC autónoma (SQLite local) | En producción |
| **2. POS + ERP Monocaja** | `erp` | 1 PC + Sync Multi-Tienda vía Drive | En producción |
| **3. POS Multicaja** | `pos` | 1 Servidor LAN + N cajas cliente | Planificado (Etapa 3) |
| **4. POS + ERP Multicaja** | `erp` | Suite completa + Red LAN | Planificado (Etapa 3–4) |

---

## Documentación técnica del showcase

La documentación detallada está organizada por tema en [`docs/`](docs/) *(en español)*:

| Documento | Contenido |
| :--- | :--- |
| **[`docs/architecture.md`](docs/architecture.md)** | Aislamiento de procesos Electron, caché RAM *write-through*, diagrama conceptual de dominio, impresión híbrida y flujo multi-tienda |
| **[`docs/adrs-summary.md`](docs/adrs-summary.md)** | Resumen de decisiones arquitectónicas clave (Contexto → Decisión → Trade-off) |
| **[`docs/benchmarks-and-qa.md`](docs/benchmarks-and-qa.md)** | Metodología del arnés Electron, tablas Antes/Después (10k–50k SKU), auditoría automatizada de UI y desglose de las 1.118 pruebas |
| **[`docs/design-system.md`](docs/design-system.md)** | Sistema UI Slate Profundo, 4 acentos ortogonales, piso 14 px, `tabular-nums`, estabilidad dimensional y ergonomía de teclado |
| **[`docs/gallery.md`](docs/gallery.md)** | Recorrido completo de las 14 capturas reales (Modo Claro y Modo Oscuro) |

---

## Autor y licencia

- **Autor:** **Cristóbal Nanjarí** — [Portafolio](https://cristobal-nanjari.vercel.app/) · [Caso de estudio](https://cristobal-nanjari.vercel.app/projects/mavepos) · [GitHub](https://github.com/cristobal-nan)
- **Licencia:** Todos los derechos reservados — software comercial propietario de código cerrado. Ver [`LICENSE`](LICENSE).
