# Stack 1 — Web sencilla (HTML + CSS + JS)

Plantilla de arranque para construir una **página web estática** con Claude Code. Sin frameworks, sin npm, sin nada raro. Tres archivos y a correr.

> Parte del módulo **Vibe Coding Profesional** de AIMAX Labs.

---

## Cuándo usar este stack

Cuando quieras construir:

- Una landing page para tu negocio o producto.
- Tu portfolio personal.
- Una página informativa.
- Cualquier web que enseñe contenido (no que guarde datos de usuarios).

Si tu idea tiene login, formularios que guardan cosas o usuarios que interactúan → usa el **Stack 2 (Next.js)**.

Si lo que quieres es automatizar una tarea en tu ordenador (no es web) → usa el **Stack 3 (Python)**.

---

## Cómo usar la plantilla

1. Descarga este repo (botón verde **Code → Download ZIP**, o usa **Use this template** si tienes cuenta de GitHub).
2. Descomprime la carpeta donde quieras tener tu proyecto.
3. Abre esa carpeta con la **app de escritorio de Claude**.
4. Copia el contenido de `prompts/arranque.md`, pégalo en el chat de Claude Code y rellena el hueco con tu idea.
5. Claude lee el `CLAUDE.md`, te enseña su plan en *plan mode*, y arranca cuando le des el OK.

---

## Qué hay dentro

```
.
├── README.md         ← esto que estás leyendo
├── CLAUDE.md         ← instrucciones que Claude lee siempre que abre el proyecto
├── index.html        ← la página principal
├── styles.css        ← estilos
├── app.js            ← lógica (si la necesitas)
├── prompts/
│   └── arranque.md   ← el prompt que le pegas a Claude para empezar
└── .gitignore
```

---

## Cómo lo pruebas en tu ordenador

Hacer doble clic en `index.html` lo abre en tu navegador. No necesitas servidor, ni instalar nada.

Si quieres simular cómo se verá en internet, le pides a Claude: *"levanta un servidor local con Python para ver la web"*. Él se encarga.

---

## Cómo lo publicas en internet

Cuando esté listo, en la **Clase 9** del módulo verás cómo subirlo gratis a **GitHub Pages**. Te quedan tres clics.
