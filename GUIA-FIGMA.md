# 📘 Guía: llevar "Ruta Chapina" a Figma y entregar la tarea

Este proyecto ya contiene **todo el diseño resuelto** (sistema de diseño + 5 páginas en
versión desktop 1440px y mobile 480px). Esta guía explica cómo convertirlo en el
archivo de Figma con prototipo navegable que pide la tarea.

---

## Contenido del proyecto

| Archivo | Pantalla |
|---|---|
| `sistema-diseno.html` | Paso 1 — Sistema de diseño (paleta, tipografía, botones, cards, espaciado, iconos) |
| `index.html` | Inicio (hero, grid de 6 posts, categorías, destinos, newsletter) |
| `sobre-nosotros.html` | Página genérica (historia, stats, valores, equipo, CTA) |
| `categoria.html` | Categoría "Montaña y Volcanes" (filtros, listado, paginación) |
| `articulo.html` | Artículo individual (autor, fecha, lectura, secciones, comentarios, relacionados) |
| `contacto.html` | Contacto (formulario, info, redes, newsletter) |
| `capturas/` | PNG de cada pantalla en desktop y mobile |
| `Ruta-Chapina-Pantallas.pdf` | PDF de entrega con todas las pantallas |

Para ver el sitio: abre `index.html` en el navegador (doble clic).

---

## Opción A (recomendada): importar el HTML a Figma con *html.to.design*

1. Abre Figma → crea un archivo nuevo llamado **"Blog de Viajes – Ruta Chapina"**.
2. Menú **Resources (Shift+I) → Plugins → busca "html.to.design" → Run**.
3. El plugin acepta URL o archivo. Como el sitio es local tienes dos caminos:
   - **Archivo:** en el plugin elige la pestaña *File* y arrastra cada `.html`
     (sube también el CSS si lo pide), o
   - **URL:** publica la carpeta gratis en https://app.netlify.com/drop
     (arrastras la carpeta y te da una URL pública) y pega esa URL en el plugin.
4. Importa **cada página dos veces**: con viewport **Desktop 1440** y **Mobile 480**.
   El plugin crea frames con capas editables (no imágenes).
5. Repite para las 6 páginas → tendrás 12 frames + el frame del sistema de diseño.

## Opción B: rediseñar a mano usando las capturas como referencia

1. Crea frames: **Desktop 1440×alto** y **Mobile 480×alto** por página.
2. Coloca cada PNG de `capturas/` en una página de Figma llamada "Referencia".
3. Reconstruye encima usando **Auto Layout** (Shift+A) en cada sección.

---

## Paso 1 en Figma — Estilos y variables (5 min)

Crea los estilos para que quede formal el sistema de diseño:

- **Variables de color** (Local variables → Create variable → Color):
  `Jade #0E7C5B` · `Jade oscuro #0A5C44` · `Atardecer #F2A03D` · `Terracota #C75146`
  · `Selva #14231D` · `Crema #FAF7F2` · `Blanco #FFFFFF` · `Texto suave #6E7A74`
- **Estilos de texto** (los cuatro puntos → Create style):
  - H1: Playfair Display ExtraBold 56 / Mobile 34
  - H2: Playfair Display Bold 36 / Mobile 26
  - H3: Playfair Display Bold 22
  - Cuerpo: Inter Regular 17 (interlineado 180%)
  - Meta: Inter Regular 13
  (Ambas fuentes son de Google Fonts y ya vienen en Figma.)
- **Efecto sombra**: X0 Y6 Blur24 rgba(20,35,29,10%) → guárdalo como "Sombra card".

## Paso 2 en Figma — Componentes reutilizables

Selecciona estos elementos importados y conviértelos en componentes (Ctrl/Cmd+Alt+K):

1. **Navbar** (variantes: desktop / mobile con hamburguesa)
2. **Footer** (variantes: desktop / mobile)
3. **Botón** (variantes: primario, secundario, acento, claro, pequeño)
4. **Card de artículo** (variantes: vertical, horizontal, categoría)
5. **Input** y **Textarea** (variantes: normal / focus)
6. **Formulario de contacto**

Usa **Auto Layout** en todos: las cards con dirección vertical, gap 10,
padding 24; la navbar horizontal con "space between".

## Paso 3 en Figma — Prototipo navegable

1. Pasa a la pestaña **Prototype** (panel derecho).
2. Conecta con flechas (arrastra desde el borde del elemento):

| Desde | Hacia |
|---|---|
| Logo y "Inicio" (navbar, todas las páginas) | Inicio |
| "Sobre Nosotros" (navbar) | Sobre Nosotros |
| "Montaña y Volcanes" (navbar) | Categoría |
| "Contáctanos" (navbar) y botón "Suscribirse" | Contacto |
| Botón "Explorar destinos" (hero de Inicio) | Categoría |
| Botón "Conócenos" (hero de Inicio) | Sobre Nosotros |
| Cada card de artículo y "Leer →" | Artículo |
| Cards de categorías destacadas y destinos | Categoría |
| "Ver guías de viaje" (CTA de Sobre Nosotros) | Categoría |
| "Contáctanos" (CTA de Categoría) | Contacto |
| Botones y artículos relacionados del Artículo | Categoría / Contacto / Artículo |

3. Interacción: **On click → Navigate to**, animación **Smart animate / Instant**.
4. En cada navbar marca **Fix position when scrolling** (ya es sticky en el diseño).
5. Haz lo mismo en los frames mobile (los enlaces del menú van en el ícono ☰;
   puedes crear un overlay de menú móvil como frame extra y abrirlo con *Open overlay*).
6. Prueba con **▶ Present** y verifica que puedes recorrer las 5 páginas.

## Entrega

1. **Link de Figma:** botón **Share → Anyone with the link → Can view → Copy link**.
2. **Prototipo:** en modo Present, **Share prototype → Copy link**.
3. **PDF:** ya está generado (`Ruta-Chapina-Pantallas.pdf`). Si prefieres exportarlo
   desde Figma: selecciona todos los frames → Export → PDF.

---

## Resumen del sistema de diseño (para defender la tarea)

- **Temática:** Viajes por Guatemala — blog "Ruta Chapina".
- **Paleta:** Jade #0E7C5B (primario), Atardecer #F2A03D (acento/CTA),
  Terracota #C75146, Selva #14231D (oscuro), Crema #FAF7F2 (fondo), Blanco (superficies).
  Inspirada en la naturaleza y los textiles guatemaltecos.
- **Tipografía:** Playfair Display (títulos, serif editorial) + Inter (contenido, sans legible).
- **Botones:** estilo pill (radio 999px), padding 14×32, cuatro variantes.
- **Cards:** radio 16px, sombra suave, imagen + tag + título + extracto + meta.
- **Espaciado:** escala de 8px (8 · 16 · 24 · 32 · 48 · 64 · 96).
- **Jerarquía visual:** hero de gran impacto → secciones con kicker + H2 →
  grids de 3 columnas → CTAs de color acento; en mobile todo colapsa a 1 columna.
- **Responsivo:** desktop 1440px (mín. 1024) y mobile 480px, menú hamburguesa,
  grids apilados y botones a ancho completo.
