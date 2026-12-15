# La Revista Azul

Revista literaria digital en español. **Edición piloto**, no una publicación oficial todavía.

## Sitio
- Portada institucional con presentación de la revista, edición actual, colaboradores, información y formulario de propuestas. El formulario descarga un borrador local y no envía información.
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

Identidad v5: portada institucional, azul, blanco y negro; presentación, edición actual, colaboradores, información editorial, formulario y footer.

## Recursos y derechos

- Katsushika Hokusai, *La gran ola de Kanagawa*, ca. 1829–1833. Art Institute of Chicago / [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Great_Wave_off_Kanagawa.png), CC0. La imagen se carga desde Wikimedia; el recurso no está alojado localmente todavía.
- Gustavo Adolfo Bécquer, *Rima XXI*, dominio público.
- Tipografías del sistema: Georgia y Arial, con alternativas nativas; sin fuentes web remotas.

## Antes del lanzamiento

Aprobar los textos y la identidad, establecer equipo editorial y correo, acordar normas y fechas de colaboración, habilitar Pages y comprobar visualmente en navegadores de escritorio y móvil. No se simulan registros, suscripciones ni recepción de manuscritos.

## Adaptación v5

Consulta [el estudio responsive](docs/estudio-responsive.md) para fuentes, decisiones y alcance de validación.

## Formulario

El sitio estático permite preparar y descargar una propuesta literaria como TXT, sin almacenamiento ni transmisión. No hay convocatoria abierta ni receptor confirmado; para recepción real se requiere un servicio de formularios o backend autorizado y una política de privacidad.

## Colaboradores

La portada presenta un círculo con retrato y nombre debajo. Los perfiles se administran en `window.AZUL.contributors` de `content.js`. Agregar objetos con `name` y `photo` (ruta local opcional). Hasta contar con nombres confirmados se muestran cuatro espacios provisionales; no se inventan colaboradores ni fotografías.
