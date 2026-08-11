# Black Gym

Landing page responsive para **Black Gym**, un gimnasio con dos sedes en Argentina: San Miguel de Tucumán y San Fernando del Valle de Catamarca.

**Demo en vivo:** https://black-gym-945.pages.dev

## De qué trata

Sitio de una sola página (single-page) pensado para que un futuro socio conozca el gimnasio, sus clases, sus dos sedes y sus planes, y pueda contactarse por WhatsApp o por el formulario. Incluye:

- **Inicio** — hero con imagen real del gimnasio y llamados a la acción.
- **Clases** — disciplinas que se entrenan (musculación, funcional, spinning, boxeo).
- **Sedes** — datos de contacto, dirección y horarios de Tucumán y Catamarca.
- **Planes** — planes de membresía con precios.
- **Galería** — fotos reales de las instalaciones.
- **Nosotros** — quiénes son y qué los diferencia.
- **Contacto** — formulario y botón flotante de WhatsApp.

## Diseño

Estética minimalista en blanco y negro, con tipografía Oswald (títulos) + Inter (texto). Las fotos de las instalaciones y el logo son reales, descargados de los perfiles de Instagram del gimnasio ([@blackgym.tuc](https://www.instagram.com/blackgym.tuc/) y [@blackgym.cta](https://www.instagram.com/blackgym.cta/)).

## Stack

- HTML + [Tailwind CSS](https://tailwindcss.com/) (vía CDN)
- Sin build ni dependencias — todo vive en un único `index.html` autocontenido
- Imágenes optimizadas a WebP (originales en `img/originales/`)
- Deploy en [Cloudflare Pages](https://pages.cloudflare.com/)

## Cómo verlo en local

Abrí `index.html` directamente en el navegador, o levantá un servidor simple desde esta carpeta:

```bash
python -m http.server 8080
```

y entrá a `http://localhost:8080`.

## Estructura

```
black-gym/
├── index.html              # sitio completo
├── img/                     # imágenes en WebP usadas en el sitio
│   └── originales/          # fotos originales en JPG, sin optimizar
└── CHECKLIST-ENTREGA.md     # checklist de QA y pendientes para el cliente
```

## Pendientes

El detalle completo está en [CHECKLIST-ENTREGA.md](CHECKLIST-ENTREGA.md). En resumen, falta que el cliente confirme: número real de WhatsApp/teléfono, email de contacto, precios definitivos de los planes, una foto real de la sede Catamarca y la dirección exacta de esa sede.
