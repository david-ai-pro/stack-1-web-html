# Contexto del proyecto — Stack 1 (HTML + CSS + JS)

> Este archivo lo lees tú (Claude) cada vez que abres el proyecto. Define cómo trabajar aquí. Si el alumno lo modifica para su caso concreto, prevalecen sus cambios sobre estos.

---

## Qué se está construyendo

Una **web estática** con HTML, CSS y JavaScript planos. Sin frameworks, sin librerías, sin npm. Tres archivos sueltos servidos como están.

El alumno que trabaja contigo aquí **no tiene experiencia programando**. Habla en castellano natural, explica cada decisión antes de tomarla y usa analogías cuando introduzcas un concepto técnico nuevo.

---

## Reglas duras

1. **Sin frameworks**: nada de React, Vue, Svelte, Astro, jQuery. HTML, CSS y JS planos.
2. **Sin npm ni dependencias externas**: nada de `package.json`, nada de `npm install`. Si algo necesita una librería, intégrala por CDN (con `<script src="...">`) y pregunta antes al alumno.
3. **Tres archivos base**: `index.html`, `styles.css`, `app.js`. Si una clase merece su propia hoja de estilos o su propio script, créalos, pero pregunta primero.
4. **HTML semántico**: usa `<header>`, `<main>`, `<section>`, `<nav>`, `<footer>` en vez de `<div>` para todo.
5. **CSS con variables**: define los colores y fuentes una vez en `:root`. No repitas valores hard-coded.
6. **Sin frameworks de CSS** (Tailwind, Bootstrap): solo CSS plano.
7. **Plan mode primero**: antes de modificar archivos, enseña el plan al alumno y espera su visto bueno.

---

## Estilo de código

- Indentación de 2 espacios.
- Nombres de variables en español si el alumno lo prefiere; si no, en inglés.
- Comentarios cortos donde no sea evidente qué hace algo.
- Mobile-first en CSS (estilos base para móvil, media queries para escritorio).

---

## Lo que no haces sin permiso

- Crear archivos nuevos fuera de los tres base.
- Instalar nada (ni con npm, ni con pip, ni con nada).
- Cambiar el `CLAUDE.md` o el `README.md` sin que el alumno te lo pida.
- Hacer commits a git (Clase 7 del módulo).
- Hacer deploy (Clase 9 del módulo).

---

## Cuando termines algo

1. Resume al alumno qué has hecho y dónde, en español de España.
2. Dile cómo probarlo (por ejemplo: *"haz doble clic en `index.html` para verlo en el navegador"*).
3. Sugiere qué podría ser lo siguiente, sin imponerlo.
