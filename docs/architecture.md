[← Volver al README principal](../README.md) · [English overview](../README.en.md)

# Arquitectura de Software — MavePOS

MavePOS está diseñado como una aplicación de escritorio Windows **offline-first** que opera localmente sin conexión a internet, priorizando la velocidad de caja, la integridad transaccional y el aislamiento modular entre la edición base POS y la suite ERP multi-sucursal.

![Diagrama de arquitectura general de MavePOS](../assets/diagrams/arquitectura-general.png)

---

## 1. Aislamiento de procesos Electron

El sistema aplica separación estricta de responsabilidades entre los tres planos de Electron (`contextIsolation: true`, `nodeIntegration: false`):

- **Renderer Process (React 18 + TypeScript + Zustand):**
  - Aloja la interfaz operativa (F1–F6 / F10), la caché en memoria del catálogo (`memoryCatalogStore`) y tablas con ventana DOM (`WindowedTableBody`) que acotan el montaje visual a ~20–23 filas incluso sobre 50.000 productos.
  - Nunca accede directamente a SQLite, al sistema de archivos ni a periféricos.
- **Preload Bridge (IPC tipado):**
  - Expone únicamente canales segregados por dominio (catálogo, ventas, caja, inventario, reportes, periféricos, respaldos y licenciamiento), más canales ERP activados condicionalmente.
- **Main Process (Node.js + `better-sqlite3`):**
  - Concentra las reglas de negocio críticas, las transacciones SQLite `IMMEDIATE`, las 27 migraciones incrementales, los respaldos consistentes (`db.backup()`), el motor híbrido de impresión y el runtime desacoplado `ErpRuntime`.

---

## 2. Catálogo en RAM y paridad *write-through*

Para sostener latencias de escritura menores a 15 ms p95 con catálogos de hasta 50.000 SKU sin saturar IPC ni bloquear el hilo principal:

1. **Precarga e indexación en arranque:** al abrir sesión se cargan los productos activos en estructuras compactas en memoria (`codeIndex` para resolución de códigos de barras con tolerancia a ceros iniciales e `idIndex` para acceso O(1)).
2. **Proyección por consumidor:** el catálogo administrativo (F2) visualiza padres `variable`, simples y variaciones agrupados por padre; las vistas de caja y el buscador rápido (F10) proyectan únicamente unidades vendibles (`simple` y `variation`).
3. **Motor de búsqueda compartido:** normalización NFD sin tildes, anclaje al inicio del nombre, fragmentos `%` combinados con `AND` y `_` tratado como carácter literal.
4. **Sincronización *write-through*:** cada mutación confirmada en SQLite devuelve actualizaciones de stock canónicas (`stock_updates`) que actualizan atómicamente el store en RAM, los índices y los tickets abiertos antes de desbloquear la operación, eliminando el riesgo de estado dual (*Dual State*).

---

## 3. Modelo conceptual de dominio

Todas las operaciones críticas operan en pesos chilenos enteros (CLP, sin decimales), con integridad referencial activa (`foreign_keys = ON`) y **27 migraciones** versionadas en SQLite WAL:

```mermaid
flowchart LR
    CAT["Categorías & Proveedores (N:M)"] --> PROD["Productos (simple / variable / variation)"]
    PROD --> SALE["Ventas (Folio global + Ticket de turno)"]
    PROD --> KARDEX["Kardex inmutable (inventory_movements)"]
    CASH["Sesiones de Caja & Doble Arqueo"] --> SALE
    CASH --> DEP["Depósitos Bancarios por Fecha Efectiva"]
    CUST["Clientes ERP (RUT Mód. 11 & Crédito)"] -.-> SALE
    CUST -.-> CASH
    STORE["Sucursales & Bodegas ERP"] -.-> TRANS["Transferencias, Libro F3 & Extras"]
    STORE -.-> SYNC["Snapshots & Lotes patch_batch_*.json"]
```

### Invariantes operativas clave
- **Folio global vs. ticket de turno:** el folio de venta es único e incremental para toda la historia del sistema; el número de ticket inicia en `1` por turno y se reasigna sin huecos al descartar tickets en espera.
- **Kardex inmutable:** el stock nunca se edita desde el formulario de producto; solo muta mediante venta, devolución/cambio, ajuste auditado, importación Excel o recepción de transferencia.
- **Respaldos y restauración transaccional:** `db.backup()` genera copias consistentes con WAL (retención rotativa de 7 archivos); la restauración valida integridad y claves foráneas sobre una copia temporal antes de reemplazar la base activa y reinicializar la caché en RAM.

---

## 4. Aislamiento modular ERP (`ErpRuntime`)

El núcleo POS y la suite ERP conviven en un único repositorio con aislamiento verificado por pruebas automatizadas:

- **Grafo estático limpio en POS:** las vistas, stores y servicios ERP no se importan estáticamente desde el árbol POS; se empaquetan en *chunks* separados cargados bajo demanda tras validación de licencia.
- **Revalidación en tiempo de ejecución:** los canales ERP verifican permisos antes de ejecutarse y limpian el estado de sesión y sincronización si la edición vuelve a POS.
- **Contabilidad histórica preservada:** consultar o revertir una venta histórica con crédito puede cargar de forma aislada el servicio contable necesario sin activar módulos de logística ni habilitar nuevas ventas a crédito en modo POS.

---

## 5. Impresión térmica híbrida y periféricos

| Periférico | Estrategia de integración |
| :--- | :--- |
| **Escáner USB HID** | Emulación de teclado (*wedge*) con autofocus permanente en Ventas (F1) y retorno automático del foco tras cerrar modales o descartar tickets |
| **Impresora térmica 58 / 80 mm** | Motor híbrido: ESC/POS nativo (`node-thermal-printer`) + puente Windows Spooler RAW (GDI) para máxima compatibilidad con impresoras sin driver ESC/POS directo |
| **Cajón de dinero RJ11** | Pulso de apertura vía ESC/POS o Spooler RAW, con botón dedicado antes y durante el turno |
| **Impresora A4 / Carta** | Opcional y desactivada por defecto para mantener limpia la interfaz en cajas que solo usan rollo térmico |

---

## 6. Sincronización multi-tienda sin servidor cloud

![Diagrama de flujo ERP multi-tienda offline](../assets/diagrams/flujo-erp-multitienda.png)

Para operar cadenas pequeñas y bodegas centrales **sin servidor backend propio ni costo adicional de infraestructura cloud**, el módulo ERP intercambia paquetes JSON atómicos de forma diferida sobre una carpeta compartida de **Google Drive Desktop** cuando hay conectividad (detrás de una interfaz `SyncStorageProvider` preparada para futuros conectores API):

1. **`stock_{STORE}.json`:** *snapshots* periódicos de inventario y metadatos de solo lectura remota (nunca sobreescriben el stock local automáticamente).
2. **`transfer_{FOLIO}.json`:** guías numeradas de traslado con ciclo de estados (`draft` → `in_transit` → `received` / `received_with_diff` → `canceled`), soporte de despacho parcial, libro de consumo F3 multi-día y seguimiento separado de **Extras sin guía**.
3. **`patch_batch_{ID}.json`:** sobres atómicos de homologación del Catálogo Consolidado con identidad original inmutable, revisión paginada en Bandeja de Entrada y aplicación transaccional con rollback individual por artículo ante colisiones.
4. **Resiliencia ante cortes:** si se pierde internet, las cajas y el catálogo continúan operando al 100%; la consulta de stock remoto en F10 es diferida (`F8`) para no bloquear jamás un cobro local.
