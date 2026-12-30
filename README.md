# Koon · Landing

Landing estática para Koon / INDEXSA. La dirección visual actual es la
**Fase 5 «La comanda»**: rediseño completo a partir de las seis referencias del
cliente, con el hero, el color principal y los logos oficiales integrados en
diciembre de 2026. La Fase 4 anterior queda en el historial de git (tag `fase-4`).

## Ver la landing

Desde la raíz del repo:

```bash
python3 -m http.server 5500 --bind 127.0.0.1
```

Abre `http://localhost:5500`. No hay build ni npm.

## Estado actual

- **Diseño:** fondo hueso, tinta café y un solo color principal, hoy **maíz**
  `#F6C445`; el verde `#1F8A4C` queda para sellos, checks y WhatsApp. Titulares
  en Bricolage Grotesque, texto en Figtree. El ticket/comanda es el motivo
  gráfico. Detalle en [`docs/DIRECCION-VISUAL.md`](docs/DIRECCION-VISUAL.md).
- **Responsive:** el panel «Hecho para México» reduce escala de título, platos y
  padding cuando el alto es ≤760 px, para que las etiquetas no se recorten.
- **Producto:** las fotos de stock dentro de marcos se sustituyeron por la
  interfaz dibujada en HTML (`mockups.css`): cocina, tienda en línea, caja,
  portal de facturación y sucursales. Son ilustraciones; se reemplazan por
  capturas reales cuando existan.
- **Movimiento:** `motion.js` con GSAP + ScrollTrigger y Lenis (en
  `assets/vendor/`, sin CDN). Respeta `prefers-reduced-motion`.
- **Marca:** logos oficiales de Koon en `assets/img/`. El sitio usa variantes
  tinta (`iconhero-ink.svg`, `logotype-ink.svg`, `favicon-ink.svg`) con el mismo
  `#1C1612` del H1; el cuadrito conserva su fondo maíz. Se retiró el descriptor
  “INDEXSA” del header. El footer usa `logotypeyellow.svg` con animación por
  letra. El logo de INDEXSA del pie sigue pendiente.
- **Hero:** copy aprobado por el cliente: «Gestión administrativa para
  restaurantes, desde la operación hasta las finanzas.» / «Administra inventario,
  compras, nómina, contabilidad y finanzas corporativas; controla pedidos, caja,
  cocina y sucursales desde un sistema central.» Se resaltan en maíz
  «administrativa», «operación» y «finanzas».
- **Contenido:** se conservaron los textos base; el hero se actualizó con el copy
  aprobado. Se añadieron dos piezas con contenido del brief: la cinta con las cinco
  ideas y la sección «Hecho para México» (para quién es).
- **Formulario:** sigue siendo una simulación sin backend; redirige a
  `gracias.html`.
- **WhatsApp:** el número real sigue pendiente en `script.js`
  (`WHATSAPP_NUMBER`). Mientras esté vacío, los botones llevan al formulario.
- **Pendientes de contenido:** testimonio real, respuestas del FAQ por validar,
  textos legales, logo de INDEXSA, capturas y fotos definitivas.

## Estructura

```
.
├── index.html
├── styles.css        ← sistema visual y secciones
├── mockups.css       ← interfaz del producto dibujada en HTML
├── motion.js         ← animaciones
├── script.js         ← formulario, acordeón, QR, WhatsApp
├── gracias.html
├── legales.html
├── assets/
│   ├── img/          ← platos recortados (provisionales)
│   ├── vendor/       ← gsap, ScrollTrigger, lenis
│   └── README.md
├── docs/
│   ├── DIRECCION-VISUAL.md
│   ├── HANDOFF.md
│   └── preview/      ← capturas de la Fase 5
└── references/       ← brief y documento de funcionalidades
```

## Sistema visual

| Token | Valor | Uso |
| --- | --- | --- |
| `--hueso` | `#F6F1E7` | fondo de página |
| `--papel` | `#FFFDF8` | tarjetas, tickets, secciones alternas |
| `--tinta` | `#1C1612` | texto, secciones oscuras |
| `--tinta-2` | `#5A5048` | texto secundario |
| `--chile` | `#F6C445` | color principal: botones, logo, resaltados y bloques de marca |
| `--hierba` | `#1F8A4C` | sellos, checks y WhatsApp |
| `--maiz` | `#F6C445` | mismo maíz; alias para piezas existentes |

## Probar otro color principal

El color principal es una sola variable, `--chile`, en `:root` de `styles.css`;
los tonos hondo, suave y vivo se derivan de ella. Para que el cliente compare
colores sin tocar código:

```
http://localhost:5500/index.html?colores
http://localhost:5500/index.html?colores=F6C445   ← abre con ese color
```

Aparece un panel con colores sugeridos, selector libre, aviso de legibilidad y
un botón para copiar el enlace con el color elegido. Sin `?colores` ni `?colors`
el panel no se carga. Cuando se decida el color, se escribe en `--chile` y `playground.js`
se puede borrar.

## Nota de contraste

Con el maíz `#F6C445`, los botones usan tinta `#1C1612` y pasan AA con holgura
(≈11:1). El H1 resalta en maíz las palabras clave sobre hueso; ese texto queda
en ≈1.45:1 y no cumple AA. Es una decisión visual aprobada por el cliente. Si
se requiere AA, se cambia a `--chile-hondo` o a un marcador con letra tinta. El
verde de sellos, checks y WhatsApp se conserva como color funcional.
