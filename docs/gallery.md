[← Volver al README principal](../README.md) · [English overview](../README.en.md)

# Galería de Pantallas — MavePOS (`v1.0.16`)

Recorrido completo por las **14 capturas reales** del sistema en `1600×900` (10 en Modo Claro y 4 en Modo Oscuro *Slate Profundo*), utilizando un catálogo sintético de demostración.

---

## 1. Operaciones de caja y catálogo (Modo Claro)

### Ventas (F1) — Escáner HID, tickets en espera y cobro rápido
Autofocus permanente en el lector de códigos de barras, múltiples tickets simultáneos persistidos en SQLite, barra de última venta y atajos `F10` / `F12` / `Ctrl+P`.

![Ventas F1 en modo claro](../assets/screenshots/01-ventas-claro.png)

### Buscador Rápido (F10) — Jerarquía y stock multi-tienda
Modal operado 100% por teclado sobre el catálogo en RAM con búsqueda por prefijo, fragmentos `%` AND, tolerancia a ceros iniciales y consulta diferida de stock en otras sucursales (`F8`).

![Buscador Rápido F10 en modo claro](../assets/screenshots/02-ventas-f10-claro.png)

### Productos (F2) — Catálogo jerárquico y proveedores N:M
Administración de productos simples, padres variables y variaciones con propagación en cascada, filtros por categoría y proveedor e intercambio Excel (`.xlsx`).

![Catálogo de Productos F2 en modo claro](../assets/screenshots/03-productos-claro.png)

### Inventario (F3) — Kardex, alertas de stock bajo y movimientos diarios
Trazabilidad inmutable mediante Kardex, alertas de quiebre de stock, motivos de ajuste por teclado y auditoría diaria exportable a Excel.

![Control de Inventario F3 en modo claro](../assets/screenshots/04-inventario-claro.png)

---

## 2. Suite ERP: logística multi-tienda y clientes (Modo Claro)

### Bodega ERP — Repartos inteligentes entre sucursales
Cruce automático entre el stock de bodega central y los *snapshots* remotos de cada sucursal; calcula cantidades sugeridas según tamaño de paquete y stock mínimo, permitiendo editar la columna «Enviar» antes de iniciar la preparación.

![Bodega ERP Repartos Inteligentes](../assets/screenshots/05-bodega-repartos-claro.png)

### Bodega ERP — Catálogo consolidado y homologación en vivo
Matriz comparativa multi-tienda con detección de divergencias de precios, guiones interactivos de productos faltantes y unificación segura por lotes (`patch_batch_*.json`).

![Bodega ERP Catálogo Consolidado](../assets/screenshots/06-bodega-consolidado-claro.png)

### Clientes ERP — Cuentas corrientes y cobro a crédito
Validación de RUT chileno (Módulo 11), cupos de crédito, saldos en cartera, cobro a crédito sin distorsionar el efectivo esperado en caja, abonos atómicos y reversas auditables.

![Clientes ERP Directorio y Cuentas Corrientes](../assets/screenshots/07-clientes-claro.png)

---

## 3. Control financiero, analítica y configuración (Modo Claro)

### Corte de Caja (F4) — Arqueo por denominaciones CLP y recargas
Conteo físico por billetes y monedas chilenas, cuadre independiente de caja de ventas vs. caja de recargas, cálculo de retiro y trazabilidad de depósitos bancarios.

![Corte de Caja F4 en modo claro](../assets/screenshots/08-corte-caja-claro.png)

### Reportes y Analítica (F5) — KPIs, tendencias y rentabilidad
Comparación de períodos, tendencia temporal por monto o transacciones, distribución por medios de pago, Top 10 productos y exportación a Excel.

![Reportes y Analítica F5 en modo claro](../assets/screenshots/09-reportes-claro.png)

### Configuración (F6) — Panel modular con protección de cambios
Acceso por tarjetas (9 secciones en POS / 10 en ERP) con guardado global y bloqueo estricto ante navegación con cambios sin guardar (`isDirty`).

![Configuración F6 en modo claro](../assets/screenshots/10-configuracion-claro.png)

---

## 4. Modo Oscuro (Paleta Slate Profundo)

### Ventas (F1) — Modo Oscuro
Superficies en Slate Profundo (`#0F172A` / `#1E293B` / `#334155`) desacopladas de los 4 colores de acento con contraste WCAG AA verificado.

![Ventas F1 en modo oscuro](../assets/screenshots/11-ventas-oscuro.png)

### Productos (F2) — Modo Oscuro
Tablas de alta densidad con números tabulares (`tabular-nums`) y badges tonales de alto contraste.

![Productos F2 en modo oscuro](../assets/screenshots/12-productos-oscuro.png)

### Catálogo Consolidado ERP — Modo Oscuro
Legibilidad sostenida de alertas de stock bajo, divergencias de precios y controles de unificación en entornos de baja iluminación.

![Catálogo Consolidado ERP en modo oscuro](../assets/screenshots/13-bodega-consolidado-oscuro.png)

### Reportes y Analítica (F5) — Modo Oscuro
Visualizaciones Recharts y tarjetas KPI adaptadas al sistema de tokens Slate Profundo.

![Reportes y Analítica F5 en modo oscuro](../assets/screenshots/14-reportes-oscuro.png)
