# Estudio de diseño responsive — La Revista Azul v4

## Investigación previa

- [The Paris Review](https://www.theparisreview.org/): distingue ediciones, géneros, autores y artículos; la portada ofrece lecturas de la edición actual y del archivo. [Caso de rediseño responsive](https://www.tierra-innovation.com/work/the-paris-review-responsive-new-cms/).
- [Letras Libres](https://letraslibres.com/): distingue actualidad, creación, ensayo, crítica, número actual y archivo. Presenta títulos, entradillas y autores con jerarquía editorial.
- [Poetry Foundation: rediseño](https://www.poetryfoundation.org/articles/1469141/welcome-to-the-new-poetryfoundationorg): archivo de números, sumario y optimización móvil.
- [Asymptote](https://asymptotejournal.com/about/): sumario del número actual y exploración por géneros, sitio adaptable.
- [MDN: Responsive web design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design): composición fluida, mobile first, CSS Grid, media queries.
- [web.dev: Responsive web design basics](https://web.dev/articles/responsive-web-design-basics): viewport, puntos de ruptura guiados por contenido, imágenes flexibles.
- [W3C: Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow): contenido legible a 320 CSS px sin desplazamiento bidimensional salvo excepciones.
- [NN/g: Basic Patterns for Mobile Navigation](https://www.nngroup.com/articles/mobile-navigation-patterns/): contenido antes que decoración, navegación y búsqueda localizables.

Se consultó la estructura textual de las webs disponibles y la documentación del rediseño de otras revistas; no se efectuó una auditoría visual de todas sus versiones móviles.

## Decisiones

1. Una sola hoja de estilos mobile-first, sin cascadas de parches acumuladas.
2. Blanco, azul #1748c9 y negro #111. Tipografías del sistema, sin dependencias de fuentes remotas.
3. Tres accesos principales siempre visibles: revista actual, todas las revistas, todos los textos. Información institucional en menú secundario.
4. Portada compacta: cubierta junto al título en móvil; a la derecha de título y descripción en escritorio. Cubierta SVG escalable.
5. Texto por columnas según espacio: una hasta 639 px, dos desde 640 px y tres desde 1024 px (con tamaño de fuente estándar); sin detección de Android.
6. Artículos con longitud de línea acotada e interlineado amplio. Controles principales de 44–48 px.
7. Mantener los textos y rutas existentes, sin inventar ediciones.

## Validación

Se probó un prototipo de maquetación en Chromium con las mismas reglas CSS y estructura representativa: 9 anchos (320, 360, 390, 412, 640, 768, 1024, 1366 y 1920 px), 5 vistas (portada, número, archivo, textos y artículo), 45 combinaciones sin desbordamiento horizontal. También se verificaron columnas, tamaños de accesos principales y apertura de menú/búsqueda en el prototipo. Esto no certifica la conformidad WCAG ni sustituye pruebas del sitio integrado, de Chrome Android físico o del despliegue. El acceso al sitio publicado no estuvo disponible en el entorno de pruebas.

## Antes de futuras versiones

Estudiar referencias según el cambio, documentar criterios, probar maquetación en diferentes tamaños, integrar conservando datos, verificar rutas y revisar el despliegue.

## V5: jerarquía de la portada institucional

Referencias adicionales consultadas: [Literal Magazine](https://literalmagazine.com/about/) (presentación y propósito), [World Literature Today](https://worldliteraturetoday.org/) (edición actual), [The Plentitudes](https://www.theplentitudes.com/) (colaboradores y autores) y [guía de envíos de World Literature Today](https://worldliteraturetoday.org/submission-guidelines) (separar orientaciones de recepción real). El orden solicitado por el propietario prevalece: presentación, carátula y título del número actual, colaboradores, información, formulario, footer. La hemeroteca y la biblioteca se mantienen separadas. La página no inventa colaboradores y el formulario funciona como borrador descargable, no como recepción efectiva.
