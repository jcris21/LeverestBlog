# AI Leverest Academy — Blog

Blog bilingüe (ES/EN) construido con [Hugo](https://gohugo.io), desplegado gratis en GitHub Pages vía GitHub Actions, con SEO y AEO (optimización para motores de respuesta/IA) integrados desde el diseño.

🌐 **Sitio:** https://blog.aileverest.online
🔗 **Proyecto principal:** https://aileverest.online

---

## ¿Por qué Hugo + GitHub Pages?

- **Costo: $0.** GitHub Pages es gratis en repos públicos, y GitHub Actions con runners estándar es **gratis e ilimitado en repos públicos** (confirmado en la documentación oficial de billing de GitHub, dic. 2026). Los únicos límites son generosos y no-bloqueantes para un blog: 1 GB de tamaño publicado, ~100 GB/mes de ancho de banda (soft limit), y 10 min máx. por build.
- **Cero servidor que mantener.** Cada `git push` a `main` dispara el build (`.github/workflows/hugo.yml`) y publica automáticamente.
- **Markdown puro.** Escribir un post = crear un archivo `.md`. Nada de bases de datos, nada de CMS backend que parchear.

## Publicar un post nuevo

1. Crea la carpeta/archivo en **ambos idiomas**, con el mismo *slug* (nombre de carpeta) en los dos lados — así Hugo los empareja automáticamente como traducciones:
   ```
   content/es/posts/mi-nuevo-post/index.md
   content/en/posts/mi-nuevo-post/index.md
   ```
2. Usa el archetype como plantilla: `hugo new content/es/posts/mi-nuevo-post/index.md` (genera el front matter con todos los campos de SEO/AEO).
3. Rellena el front matter:
   - `summary`: 2-3 frases que respondan la pregunta del post directamente (esto alimenta el TL;DR visible Y el `description` de SEO).
   - `faq`: lista opcional de preguntas/respuestas — se renderiza como sección visible **y** como `FAQPage` JSON-LD (Google y los answer engines pueden citarlo directo).
   - `tags`, `categories`: para taxonomías/descubrimiento.
4. Escribe el cuerpo **respuesta-primero**: la primera oración debe responder la pregunta del título, antes de explicar el porqué. Así citan mejor los answer engines (ChatGPT, Perplexity, AI Overviews de Google, Claude).
5. `git add -A && git commit -m "post: mi-nuevo-post" && git push` — el deploy es automático (~1-2 min).

## Qué incluye el SEO/AEO

| Elemento | Dónde | Qué hace |
|---|---|---|
| Meta description, canonical, OG, Twitter cards | `layouts/partials/seo-head.html` | SEO básico por página |
| `hreflang` alternates ES↔EN | mismo partial | Evita contenido duplicado entre idiomas ante Google |
| JSON-LD `Article` + `FAQPage` | mismo partial | Datos estructurados — lo que los answer engines leen para citar directo |
| `llms.txt` | `static/llms.txt` | Convención emergente: un resumen del sitio pensado para que lo lean agentes/LLMs |
| `robots.txt` que **permite explícitamente** GPTBot, ClaudeBot, PerplexityBot, etc. | `layouts/robots.txt` | Sin esto, muchos sitios bloquean sin querer a los crawlers de IA — contraproducente si el objetivo es AEO |
| TL;DR visible en cada post | `layouts/_default/single.html` (campo `summary`) | Da una respuesta directa extraíble tanto para lectores como para snippets/IA |
| Sitemap bilingüe | automático (`/sitemap.xml`, `/es/sitemap.xml`, `/en/sitemap.xml`) | Descubrimiento rápido de contenido nuevo |

## Dominio personalizado (pendiente de tu lado)

El repo ya incluye `static/CNAME` apuntando a `blog.aileverest.online`. Para activarlo:

1. En tu proveedor de DNS (donde administras `aileverest.online`), agrega un registro:
   ```
   Tipo: CNAME
   Nombre: blog
   Valor: jcris21.github.io
   ```
2. En GitHub → Settings → Pages del repo, confirma que el dominio personalizado quedó reconocido y activa **Enforce HTTPS** (puede tardar unos minutos en estar disponible tras la propagación de DNS).

## Desarrollo local

```bash
hugo server -D   # servidor local con auto-reload en http://localhost:1313
```

## Notas técnicas (por si algo falla)

- **Hugo pineado a v0.168.0** en el workflow de Actions (`HUGO_VERSION`). Si lo subes de versión, probá primero local con `hugo server` antes de hacer push.
- El multilenguaje usa `contentDir` **explícito** por idioma en `hugo.toml` (`content/es`, `content/en`). Esto es intencional: la convención implícita de Hugo causaba una colisión de páginas entre idiomas en pruebas locales. No lo quites.
- Las traducciones se emparejan por **mismo path relativo** dentro de cada `content/<idioma>/`. Si el slug no coincide exactamente entre ES y EN, Hugo no los va a enlazar como traducciones (no vas a ver el selector de idioma en esa página).

<!-- redeploy trigger: force fresh CDN purge after custom domain re-verification 2026-12-18T20:49:55Z -->
