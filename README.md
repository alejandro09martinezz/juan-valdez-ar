# Juan Valdez Argentina — Sitio Web

Rediseño del sitio argentino de Juan Valdez Café. Desarrollado con HTML5, CSS3 puro y JavaScript vanilla. Sin frameworks ni dependencias de build.

---

## Deploy en Vercel

### Opción 1 — Vercel CLI

```bash
# Instalar Vercel CLI (si no está instalado)
npm i -g vercel

# Desde la carpeta del proyecto
cd juan-valdez-ar
vercel

# Seguir las instrucciones en pantalla:
# - Set up and deploy: Y
# - Which scope: (tu usuario)
# - Link to existing project: N
# - Project name: juan-valdez-ar
# - Directory: ./
# - Override settings: N
```

### Opción 2 — Vercel Dashboard

1. Ir a [vercel.com](https://vercel.com) e iniciar sesión
2. Clic en **"Add New Project"**
3. Subir la carpeta `juan-valdez-ar` (drag & drop en "Deploy from folder")
4. Clic en **"Deploy"**

El sitio quedará en `https://juan-valdez-ar.vercel.app/`

---

## Estructura de archivos

```
juan-valdez-ar/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Todos los estilos
├── img/                # (crear carpeta y agregar imágenes)
│   ├── historia-colombia.jpg
│   └── og-image.jpg
└── README.md
```

---

## Qué personalizar antes del lanzamiento

### Datos de contacto
| Ubicación | Qué cambiar |
|-----------|-------------|
| `index.html` líneas ~89, 225, 232 | Reemplazar `XXXX-XXXX` con el teléfono real |
| `index.html` línea ~228 | Reemplazar `5491100000000` con el WhatsApp real |
| `index.html` líneas ~224, 233 | Reemplazar `Dirección del local, Buenos Aires` con la dirección real |
| `index.html` línea ~243 | Reemplazar `argentina@juanvaldez.com` con el email real |

### Tiendas (sección #tiendas)
- Actualizar nombre, dirección, horario y teléfono de cada local
- Cambiar los links `href="https://maps.google.com"` por links reales de Google Maps
- Agregar o quitar tarjetas de tienda según corresponda

### Precios del menú
- Actualizar los valores `Desde $X.XXX` en cada card de la sección #menu

### Imágenes
- Crear carpeta `img/` y agregar:
  - `historia-colombia.jpg` — Imagen del paisaje cafetero (recomendado: 520×440px o mayor)
  - `og-image.jpg` — Imagen para compartir en redes (recomendado: 1200×630px)
- Las imágenes ya tienen `alt`, `width`, `height` y `loading="lazy"` configurados

### Google Maps (sección de contacto)
- Reemplazar el `src` del `<iframe>` en la sección `#contacto` con el embed real del local principal

### Schema.org (SEO estructurado)
- En el bloque `<script type="application/ld+json">` dentro del `<head>`:
  - Actualizar `telephone`, `streetAddress`, `addressLocality`
  - Actualizar URLs de `sameAs` con los perfiles reales de redes sociales

### Formulario de contacto (Formspree)
- El action `https://formspree.io/f/xojroeyj` ya está configurado
- Para usar una cuenta Formspree propia: reemplazar `xojroeyj` por el ID del formulario

### Canonical y URLs
- Actualizar `<link rel="canonical" href="...">` si el dominio final es diferente a `juan-valdez-ar.vercel.app`
- Actualizar el mismo dominio en todas las `<meta property="og:...">` y en el Schema.org

### Logo
- Reemplazar el texto `Juan Valdez AR` en `.navbar-brand` y `.footer-brand` por una imagen `<img>` con el logo oficial si está disponible

---

## Checklist de Lighthouse

| Categoría | Técnica implementada |
|-----------|---------------------|
| SEO | `lang="es-AR"`, title descriptivo, meta description 150 chars, canonical, robots, Open Graph completo, Twitter Cards, H1/H2/H3 jerárquicos, Schema.org CafeOrCoffeeShop |
| Performance | CSS preload, Google Fonts con `display=swap`, `loading="lazy"` en imágenes (excepto hero: `eager`), `width`/`height` en todas las imágenes, scripts con `defer`, sin frameworks |
| Accesibilidad | Skip link, `aria-label` en nav, `for`/`id` en todos los inputs, `aria-required`, botones descriptivos, focus visible, contraste AA |
| Best Practices | Solo HTTPS, `charset="UTF-8"`, viewport meta, sin `href="#"`, sin scripts bloqueantes |

---

## Tecnologías utilizadas

- HTML5 semántico
- CSS3 (Custom Properties, Grid, Flexbox, clamp())
- JavaScript vanilla (menú hamburguesa, scroll listener)
- Fuentes: Playfair Display + Inter (Google Fonts)
- Formularios: Formspree
- Deploy: Vercel (static hosting)
