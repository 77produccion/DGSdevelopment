# DGS Development · Woods Bridge Road Collection

Prototipo del sitio web de **DGS Development** (Commerce, Georgia), hecho por 77 Studio. Es un HTML estático, bilingüe (EN/ES), que sirve de referencia visual y de contenido para el desarrollo final en WordPress (Hostinger).

## Cómo verlo

Abre `index.html` en el navegador, o activa GitHub Pages (Settings → Pages → rama `main`, carpeta `/`).

## Estructura

```
index.html   Todo el sitio: HTML, CSS y JS en un solo archivo
img/         Renders, recortes de detalle y logos (versión optimizada para web)
```

Las 6 páginas son vistas dentro del mismo archivo y se navegan por el hash de la URL:

| Vista | URL en el prototipo | URL prevista en WordPress |
|---|---|---|
| Home | `#home` | `/` |
| Woods Bridge Road (destino del QR del letrero) | `#woods-bridge-road` | `/woods-bridge-road` |
| Monarch | `#monarch` | `/monarch` |
| Black Creek | `#black-creek` | `/black-creek` |
| About | `#about` | `/about` |
| Contact | `#contact` | `/contact` |

## Marca

- Verde principal `#1A9C3E`, verde oscuro `#1F5A2E` / `#123A1D`, dorado `#B08A2E` y degradado del logo `#CB9A3C → #ECC862 → #E0C761`.
- Tipografía: **Jost** (equivalente gratuito de Futura, la que usa DGS Group) para títulos, menú y botones; **Montserrat** para texto. Si hay licencia de Futura PT (Adobe Fonts), se puede cambiar en la variable `--serif`.
- Logo: falta la versión en vector (AI, SVG o PDF).

## Pendiente para la versión WordPress

- **Formularios:** hoy validan y muestran el mensaje de gracias, pero no envían nada. Conectar al correo o CRM donde está el comentario `WordPress build: send the lead...` en el script. Hay un solo formulario (plantilla `#tf`) que se repite en Home, Woods Bridge Road, Monarch, Black Creek, Contact y el panel lateral.
- **WhatsApp:** se dejó fuera a propósito (en EE. UU. se usa el formulario). Se agrega cuando haya número confirmado.
- **Español:** la traducción es un borrador; falta aprobación.
- **SEO e IA:** el `<head>` ya trae Schema (Organization, residencias, FAQPage). Falta hreflang, sitemap, llms.txt, Search Console, Bing Webmaster Tools, píxel de Meta y Google Analytics.
- **Video:** el bloque "The Woods Bridge Road film" espera el video final.

## Datos sin confirmar (no publicar hasta que DGS los confirme)

- Qué casa va en qué lote, direcciones y acres por lote.
- El granero de la Monarch.
- El 30.7% de crecimiento de Jackson County (sin fuente).
- Acabados reales (piedra, pisos, gabinetes, luminarias).
- Aprobación para publicar pies² y precios estimados (hoy van con aviso de "sujeto a cambio").

Todas las imágenes son renders ilustrativos.
