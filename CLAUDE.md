# Mi landing page personal

## Proyecto

Landing de Douglas Polanía, desarrollador Full Stack freelance.
Objetivo: conseguir clientes que me contacten por WhatsApp y otros medios que serán agregados.

## Tecnología

- HTML5 y JavaScript puros. Los estilos usan Tailwind CSS v4 con su CLI (requisito del curso).
- No usar otras librerías ni CDN. npm solo se usa como herramienta de desarrollo (Tailwind).
- El HTML y el JavaScript (en `<script>`) están en `index.html`.
- Los estilos se escriben con clases de Tailwind en el HTML. En `estilos/entrada.css` va el CSS propio y `@apply` solo para elementos repetidos (botones, chips, tarjetas).
- `estilos/style.css` lo genera Tailwind: no editarlo a mano, pero sí subirlo a GitHub, porque GitHub Pages no ejecuta Tailwind. Antes de cada commit, ejecutar `npm run build`.
- No usar `<style>` ni atributos `style=""` en el HTML.

## Estilo

- Minimalista, paleta azul y blanco.
- Los colores y medidas del diseño están en `@theme` (en `estilos/entrada.css`); usar siempre esos valores y sus clases (`bg-azul-700`, `rounded-tarjeta`…). Los nuevos se añaden ahí.
- Comentarios en español, explicando el porqué.

## Reglas

- La web es bilingüe (ES/EN). El español está en el HTML con atributos data-i18n; el inglés, en el objeto ingles del script. Si cambias o añades un texto, actualiza los dos. La consola (F12) avisa de las traducciones que faltan.
- Muy importante conservar las buenas prácticas, los estilos accesibles y la accesibilidad en las etiquetas.
- El HTML debe ser semántico: nada de `<div>` si existe una etiqueta con significado.
- Las imágenes con contenido llevan `alt` descriptivo; las decorativas, `alt=""`.
- No cambiar el número de WhatsApp sin preguntarme.
- Las tareas pendientes están en `CHECKLIST-PUBLICACION.md`.
- Antes de hacer cambios grandes (varios archivos, una sección entera o la estructura), propón el plan y espera aprobación.
- Estas reglas pueden modificarse si el proyecto lo amerita, pero siempre debes preguntar antes de saltarte una regla.

## Cómo trabajo

- Estoy aprendiendo: explícame los pasos y déjame ejecutar los comandos de Git.
- Uso Git Bash como terminal.
