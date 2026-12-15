# La Revista Azul

Revista literaria digital en español. **Edición piloto**, no una publicación oficial todavía.

## Sitio
- Portada centrada en la revista actual, cubierta tipográfica y lecturas sin duplicación.
- Revista actual, todas las revistas y biblioteca general de textos como vistas independientes.
- Secciones de poesía, narrativa, ensayo, crítica y artes.
- Lectura de artículos, archivo de números, información editorial, colaboraciones y créditos.
- Buscador local por título, autor, género y contenido.
- Navegación por URL hash compatible con alojamiento estático, diseño adaptable, navegación con teclado y hoja de impresión.

## Desarrollo local

No requiere npm ni dependencias de compilación. Desde la raíz:

```sh
python3 -m http.server 8000
```

Abre http://localhost:8000. También puede abrirse index.html directamente.

## Publicar en GitHub Pages

En Settings → Pages, selecciona **Deploy from a branch**, rama **main**, carpeta **/ (root)** y Save. La dirección esperada para este repositorio es https://arivas3008.github.io/La-revista-azul/ después de que GitHub confirme el despliegue. No se presupone que Pages ya esté activado.

## Editar contenido

`content.js` contiene las categorías, los textos y los datos del número piloto. Cada artículo tiene un identificador único, categoría, título, autor, entradilla y párrafos. Los textos originales de muestra están identificados explícitamente; sustituirlos por originales aprobados antes del lanzamiento. Añade cada edición a `window.AZUL.issues` con número, título, fecha, descripción y `articleIds`. El primer elemento de la lista es la edición actual; la hemeroteca muestra todas las ediciones. Cada artículo conserva un identificador único.

`styles.css` contiene la retícula, los colores y las reglas de adaptación. `app.js` gestiona las vistas y el buscador. `index.html` contiene la estructura global.

## Criterio editorial y referencias

- [The Paris Review](https://www.theparisreview.org/): número actual, archivo, géneros y firmas.
- [Letras Libres](https://letraslibres.com/): jerarquía de titulares, piezas recientes, sumarios y navegación por géneros.

Identidad v3: blanco puro, azul cobalto y negro; jerarquía editorial sobria, cubierta tipográfica vectorial local, columnas alineadas, sin tarjetas redondeadas ni gradientes decorativos.

## Recursos y derechos

- Katsushika Hokusai, *La gran ola de Kanagawa*, ca. 1829–1833. Art Institute of Chicago / [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Great_Wave_off_Kanagawa.png), CC0. La imagen se carga desde Wikimedia; el recurso no está alojado localmente todavía.
- Gustavo Adolfo Bécquer, *Rima XXI*, dominio público.
- DM Sans y Source Serif 4 se cargan mediante Google Fonts; existen alternativas locales Georgia y Arial.

## Antes del lanzamiento

Aprobar los textos y la identidad, establecer equipo editorial y correo, acordar normas y fechas de colaboración, habilitar Pages y comprobar visualmente en navegadores de escritorio y móvil. No se simulan registros, suscripciones ni recepción de manuscritos.

## Adaptación v3

- Android y móviles hasta 760 px: menú desplegable accesible, accesos directos a las tres bibliotecas, una columna, controles de 44–48 px, lectura fluida.
- Tablets de 761 a 1023 px: dos columnas de textos; PC desde 1024 px: tres columnas y portada editorial en dos columnas.
- Cubierta de escala proporcional, búsqueda con teclado y compatibilidad con orientación horizontal. Probar 320, 360, 412, 768, 1024, 1366 y 1920 px. Los cambios no alteran el corpus ni las rutas.
