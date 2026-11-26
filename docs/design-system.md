[← Volver al README principal](../README.md) · [English overview](../README.en.md)

# Sistema de Diseño y Experiencia de Usuario (UI/UX)

MavePOS fue diseñado específicamente como **herramienta de escritorio de alta frecuencia para puntos de venta**, optimizada para jornadas continuas sobre monitores de caja (`1366×768`, `1600×900`, `1920×1080`).

---

## 1. Superficies y tematización ortogonal

El sistema separa dos ejes independientes configurables desde *Configuración > Apariencia*:

- **Modo de superficie (`light` / `dark` / `system`):**
  - En modo oscuro utiliza la paleta **Slate Profundo**: bases `#0F172A`, tarjetas y modales `#1E293B`, bordes `#334155` y textos de alto contraste `#F8FAFC` / `#94A3B8`.
  - Transiciones CSS limitadas a *0 ms* en el flujo operativo para respuesta inmediata (las transiciones suaves se reservan únicamente al selector de apariencia).
- **4 paletas de acento desacopladas:** `lila`, `esmeralda`, `oceano` y `grafito`, consumidas exclusivamente a través de tokens semánticos verificados contra **WCAG AA** (texto normal ≥ 4,5:1, bordes ≥ 3,07:1, foco ≥ 3,10:1).
- **Inmutabilidad del papel térmico:** la previsualización de comprobantes térmicos siempre se renderiza sobre papel blanco puro (`#FFFFFF`) con tipografía monoespaciada negra, incluso en modo oscuro, reflejando exactamente el ticket físico impreso.

---

## 2. Tipografía de datos y piso de 14 px

- **Piso tipográfico mínimo de `14px`:** evita el recorte de glifos y mejora la lectura rápida a distancia en monitores `768p` de caja.
- **Números tabulares (`tabular-nums`) y monoespaciado (`font-mono`):** aplicados sistemáticamente a montos CLP, existencias, folios, conteos y marcas de tiempo para garantizar alineación vertical sin vibración horizontal al cambiar cifras.

---

## 3. Estabilidad dimensional (Cero Layout Shift)

Una de las reglas más estrictas de MavePOS es que **ningún mensaje de error, confirmación, contador reactivo ni estado de carga puede desplazar botones o redimensionar modales**:

- **Anatomía fija de pantalla:** `ViewHeader` → `SubTabs` (si aplica) → área de trabajo con geometría invariable.
- **Espacios reservados permanentes:** todo valor reactivo reserva su lugar (`$0`, `0 un.`, `—`) o se presenta en capas flotantes fuera del flujo (`toast` fijo y tooltips).
- **Validaciones en línea sin saltos:** los campos inválidos se resaltan por borde y foco en rojo sin inyectar bloques condicionales debajo que empujen el resto del formulario.
- **Edición numérica fluida:** los inputs numéricos permiten escribir y borrar libremente durante el tipeo; las restricciones se normalizan al perder el foco (`onBlur`) o al confirmar.

---

## 4. Ergonomía 100% teclado y accesibilidad ARIA

- **Atajos globales F1–F12:** navegación instantánea entre módulos, buscador rápido (`F10`), cobro bloqueante (`F12`), pantalla completa sin bordes (`F11`) y atajos configurables para motivos de ajuste de inventario.
- **Autofocus permanente HID:** el campo de lectura de código de barras en Ventas recupera el foco automáticamente tras cerrar modales, eliminar ítems o descartar tickets.
- **Semántica y accesibilidad:** anillos `:focus-visible` temáticos, botones de solo ícono con `aria-label` y `title`, modales con `role="dialog"`, `aria-modal="true"` y cierre con `Escape`, toasts con `aria-live="polite"` y respeto por `prefers-reduced-motion`.
