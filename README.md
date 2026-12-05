# Fideliza – sitio web

Página comercial de Fideliza (HTML, CSS y JavaScript en un solo archivo, sin dependencias ni paso de compilación).

## Publicar en GitHub Pages
1. Creá un repositorio nuevo en GitHub y subí el contenido de esta carpeta (`index.html`, `.nojekyll`, `README.md`, `.gitignore`).
2. En el repositorio: **Settings → Pages**.
3. En **Build and deployment** elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guardá.
4. A los pocos minutos la web queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Qué completar en `index.html`
- **Instagram / WhatsApp:** buscá `var INSTAGRAM=` y `WHATSAPP=` al final del archivo. Instagram ya está cargado. Para WhatsApp poné el número con código de país, solo dígitos (por ejemplo `5493415551234`).
- **Responsable legal:** buscá `[completar nombre o razón social y CUIT]` y reemplazalo por tus datos reales.
- **Textos legales:** son una base genérica para Argentina (Ley 25.326). Hacelos revisar por un abogado antes de vender.

## Seguridad
- La página es estática: no tiene claves, tokens ni servidor.
- Incluye una política CSP (`<meta http-equiv="Content-Security-Policy">`) que bloquea conexiones y scripts externos. Solo permite las tipografías de Google Fonts.
- Si agregás analítica, píxeles, formularios con servidor o pagos, actualizá la CSP y las políticas de privacidad y cookies, y pedí consentimiento antes de activarlos.
- Activá la verificación en dos pasos en tu cuenta de GitHub y de Instagram.

## Notas
- Las pantallas, nombres y datos que se muestran son ilustrativos.
- Respeta `prefers-reduced-motion` (sin animaciones automáticas para quienes lo piden).
