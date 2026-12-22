# MedIA Suite — Landing

Página de presentación de [MedIA Suite](https://github.com/modarox28/triage-ia), app web de triage de urgencias con apoyo de IA.

- **Landing:** https://modarox28.github.io/medai-lander/
- **App:** https://media-suite-6f432.web.app · [demo sin registro](https://media-suite-6f432.web.app/?demo=1)

Un solo `index.html` sin dependencias externas: las fuentes (Familjen Grotesk y JetBrains Mono) y las capturas de la app están en `assets/`. Las capturas son de la app real en modo demo, con datos ficticios.

Para actualizar las capturas, toma pantallazos del modo demo a 390×844 (celular) o 1440×900 (escritorio) y guárdalos en `assets/img/` en formato WebP.

## Animaciones de scroll

- [Lenis](https://github.com/darkroomengineering/lenis) (MIT) suaviza el desplazamiento con mouse y trackpad; en celular se usa el scroll nativo.
- [GSAP + ScrollTrigger](https://gsap.com) (licencia estándar gratuita) mueve los elementos según el scroll: el hero, el teléfono fijo que cambia de pantalla en "Funciones", la frase que se ilumina palabra por palabra y los teléfonos de día y noche.
- Ambas librerías están copiadas en `assets/vendor/`; la lógica está en `assets/scroll.js`.
- Con "reducir movimiento" activado en el sistema, la página se muestra sin animaciones.

Cada vez que cambies `assets/scroll.js`, sube el número de `?v=` en la etiqueta `<script>` de `index.html` y de `en/index.html`; así los navegadores no usan la copia anterior guardada en caché (GitHub Pages la guarda 10 minutos).

## Versión en inglés

`en/index.html` es la misma página traducida (enlaces `ES`/`EN` en la barra superior y etiquetas `hreflang` para buscadores). Los textos que genera `assets/scroll.js` (simulador, carrusel) cambian solos según `<html lang="en">`. Si editas un texto en `index.html`, cámbialo también en `en/index.html`. Los botones de demo de la versión en inglés abren la app con `?lang=en`.

## Video del recorrido

`assets/video/recorrido.webm` y `recorrido.mp4` (28 s, sin sonido) muestran la app en modo demo. Se reproduce solo cuando entra en pantalla, con botón de pausa; con "reducir movimiento" no arranca solo.

## Contador de visitas

[GoatCounter](https://www.goatcounter.com) (gratis, sin cookies, no requiere aviso de cookies) está activo con la cuenta `m0d4r0x`: las estadísticas se ven en https://m0d4r0x.goatcounter.com. El código está al final de `index.html` y `en/index.html`.

## Páginas legales, SEO y 404

- `legal.html` y `en/legal.html`: aviso legal, privacidad y cookies de esta página (no usa cookies, por eso no hay banner). Enlazadas desde el pie.
- Datos estructurados (JSON-LD: `WebPage`, `WebApplication`, `Person`) en el `<head>` de `index.html` y `en/index.html`. Si cambias la descripción de la app, cámbiala también ahí.
- `sitemap.xml` con las cuatro páginas y sus versiones en otro idioma. Súbelo en Google Search Console. `robots.txt` no sirve en un sitio de proyecto de GitHub Pages (solo se lee en la raíz del dominio).
- `404.html`: página de error con la marca (usa rutas absolutas `/medai-lander/...` porque GitHub la muestra en cualquier ruta).
- Las capturas tienen una versión reducida (`-600.webp`, `d-dash-1000.webp`) que el navegador elige con `srcset` en celular. Al cambiar una imagen o el video, sube su `?v=` en ambos HTML (y en `assets/scroll.js` para "Míralo de cerca"). Si cambias una captura, regenera también su versión reducida.

## Seguridad

GitHub Pages no permite enviar cabeceras HTTP, así que la página declara su política de seguridad con etiquetas `<meta>` en `index.html` y `en/index.html`: Content-Security-Policy (solo scripts, estilos, fuentes y video propios, más GoatCounter si se activa) y Referrer-Policy. Si agregas un recurso de otro dominio, inclúyelo en la CSP de ambos archivos o el navegador lo bloqueará.
