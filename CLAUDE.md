# CLAUDE.md

Este archivo da contexto a Claude Code (claude.ai/code) para trabajar en este repositorio.

## Qué es

Sitio personal estático de Rudys Acosta (ncrousset.dev): portada/bio, blog y página de proyectos.
HTML + CSS escritos a mano, **sin build, sin framework, sin JavaScript propio**. Se sirve con Nginx dentro de Docker.

## Comandos

```bash
# Levantar el sitio en http://localhost:8080
docker compose up -d --build

# Ver logs / detener
docker compose logs -f web
docker compose down

# Vista rápida sin Docker (rutas absolutas como /assets/... funcionan si se sirve desde site/)
python3 -m http.server 8080 -d site
```

No hay tests, linter ni gestor de paquetes. Para verificar un cambio, abrir la página en el navegador.
El contenido de `site/` se copia dentro de la imagen (no hay volumen montado), así que tras editar hay que reconstruir con `--build`.

## Estructura

```
site/                     # Raíz pública (→ /usr/share/nginx/html)
  index.html              # Home: bio y stack técnico
  projects.html           # Lista de proyectos (<article class="post">)
  blog/index.html         # Índice del blog (lista manual de posts)
  blog/<slug>.html        # Un archivo HTML por post
  assets/css/style.css    # Única hoja de estilos del sitio
  assets/img/             # favicon.ico y la imagen del header de la home
nginx/default.conf        # try_files, gzip y caché de 7 días para estáticos
Dockerfile                # nginx:alpine + copia de config y site/
docker-compose.yml        # servicio "web", contenedor "mi-blog", puerto 8080:80
```

## Convenciones

- **Cada página es autocontenida**: `<head>`, `<header>` (nav) y `<footer>` están duplicados en todos los HTML. Si cambias el nav, el footer, las fuentes o los CDN, actualiza **todos** los archivos `.html`.
- Usar rutas absolutas desde la raíz (`/assets/css/style.css`, `/blog/`, `/projects.html`).
- El contenido visible del sitio está en **inglés**.
- Tipografía: Google Fonts *Dosis*. Colores: fondo `#e1fff1`, `h1` `darkorange`, `h2`/`h3`/enlaces `#5386E4`.
- Enlaces externos de contenido usan `class="my-link"` y `target="_blank"`.
- Resaltado de código con Prism.js desde cdnjs: `<pre><code class="language-java">…</code></pre>`. Para otros lenguajes, añadir el componente correspondiente (`prism-<lang>.min.js`) en esa página.
- Dentro de `<code>`/`<pre>` hay que escapar HTML a mano: `&lt;`, `&gt;` (p. ej. `Consumer&lt;T&gt;`, `-&gt;`).
- Clases útiles en `style.css`: `.post` (bloque con separador inferior), `.post-title`, `.post-desc`, `.note` (texto aclaratorio en cursiva), `.emojin`.

## Añadir contenido

**Nuevo post de blog**
1. Copiar `site/blog/consumer-foreach-peek.html` como plantilla a `site/blog/<slug>.html` (slug en kebab-case).
2. Escribir el contenido dentro de `<main class="container"><article>…</article></main>` y actualizar `<title>`.
3. Añadir una entrada en `site/blog/index.html`:
   ```html
   <div class="post">
     <h2 class="post-title"><a href="/blog/<slug>.html">Título</a></h2>
     <p class="post-desc">Descripción corta.</p>
   </div>
   ```

**Nuevo proyecto**: añadir un `<article class="post">` en `site/projects.html` con `<h3>` título, descripción, línea `<strong>Stack:</strong>` y enlaces Demo | Repository.

## Peculiaridades conocidas

- Los separadores del nav/footer usan clases tipo Tailwind (`hidden lg:block`), pero **Tailwind no está cargado**: esas clases no tienen efecto y el separador siempre se ve.
- `.post-title a` usa `var(--color-link)` y `var(--color-link-hover)`, que no están definidas.
- Versiones de Prism mezcladas: CSS del tema en 1.24.1 y JS en 1.29.0.
- `index.html` y las páginas del blog declaran `lang="es"` aunque el contenido es en inglés (`projects.html` usa `lang="en"`).
- Hay archivos con indentación inconsistente (2/4 espacios); no reformatear archivos enteros salvo que se pida.
