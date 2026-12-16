# Volumen Propio: estado del sitio (traspaso)

## Qué es
Sitio de la marca Volumen Propio (logo "VP"), impresión 3D a medida. Tres líneas: llaveros personalizados, identidad corporativa y organizadores de cocina, baño y hogar.

## Dónde vive
- Este repo (rama `main`) es la fuente del sitio: `index.html`, `img/`, favicon e íconos, y `marca/` (logos, isotipo, perfil y portada de WhatsApp).
- Hosting: GitHub Pages desde `main` / root, con dominio propio `volumenpropio.com` (archivo `CNAME`) y HTTPS activo.
- El dominio se compró en Netlify y su DNS sigue ahí: 4 registros A 185.199.108-111.153 y CNAME `www` → `francomiacargo.github.io`. Netlify ya no publica el sitio (se agotó el crédito del plan gratis).
- Cada push a `main` publica en 1 o 2 minutos.

## Cómo se agregan fotos
- Las fotos las genera Franco (Gemini) y las manda una por una, con el nombre del producto.
- Se recortan a 1240×800 (`img/f_*_wide.jpg`). Si la foto es cuadrada o alta, se extiende el fondo a los costados en vez de recortar.
- Se agregan al arreglo de su línea en `index.html`: GL (Llaveros), GC (Identidad corporativa), GO (Organizadores), GE (Eventos). Formato: `['archivo','Título',0,1,'Grupo opcional']`.
- El 5º elemento agrupa productos parecidos para que no se repitan en la lista del formulario.

## Reglas de estilo
- Fondo blanco y limpio. Botones color logo `#17222b`, con hover azul oscuro `#163a8c`.
- Paleta de 42 colores, con un máximo de 4 por pieza. No mencionar PLA ni PETG.
- Solo fotos propias de Franco: nada de marcas ni personajes de terceros.

## Formulario
- Tiene 3 pasos y arma un mensaje de WhatsApp estandarizado con referencia `VP-AAMMDD-HHMM`.
- "Pedir presupuesto" lleva al formulario.

## Pendientes
- Precios.
- Casilla de mail info@volumenpropio.com (sugerido Zoho Mail gratis).
- Foto "mascota de regalo".
