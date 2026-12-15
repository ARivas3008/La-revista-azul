# La Revista Azul

Revista literaria digital en español. **Edición piloto**, no una publicación oficial todavía.

## Sitio
- Portada editorial: pieza principal, sumario, selección de lecturas y cubierta de la edición.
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

`content.js` contiene las categorías, los textos y los datos del número piloto. Cada artículo tiene un identificador único, categoría, título, autor, entradilla y párrafos. Los textos originales de muestra están identificados explícitamente; sustituirlos por originales aprobados antes del lanzamiento. El archivo y la portada del piloto están preparados para el número 01; al incorporar nuevas ediciones, extender el modelo de números y las rutas.

`styles.css` contiene la retícula, los colores y las reglas de adaptación. `app.js` gestiona las vistas y el buscador. `index.html` contiene la estructura global.

## Criterio editorial y referencias

- [The Paris Review](https://www.theparisreview.org/): número actual, archivo, géneros y firmas.
- [Letras Libres](https://letraslibres.com/): jerarquía de titulares, piezas recientes, sumarios y navegación por géneros.

Identidad propia: papel marfil, tinta azul, serif editorial, filetes, retícula asimétrica, cubierta rectangular, sin tarjetas redondeadas ni gradientes decorativos.

## Recursos y derechos

- Katsushika Hokusai, *La gran ola de Kanagawa*, ca. 1829–1833. Art Institute of Chicago / [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Great_Wave_off_Kanagawa.png), CC0. La imagen se carga desde Wikimedia; el recurso no está alojado localmente todavía.
- Gustavo Adolfo Bécquer, *Rima XXI*, dominio público.
- Libre Baskerville, Source Serif 4 e Inter se cargan mediante Google Fonts; existen alternativas locales Georgia y Arial.

## Antes del lanzamiento

Aprobar los textos y la identidad, establecer equipo editorial y correo, acordar normas y fechas de colaboración, habilitar Pages y comprobar visualmente en navegadores de escritorio y móvil. No se simulan registros, suscripciones ni recepción de manuscritos.
