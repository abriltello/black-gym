# Checklist de entrega — Black Gym

Sitio web para Black Gym (gimnasio, sedes en Tucumán y Catamarca, Argentina). Single-page en `index.html`, HTML + Tailwind CSS (CDN), esquema de color blanco y negro.

## Verificado en QA

- [x] **Navegación por anclas**: los 7 links del menú (`#inicio`, `#clases`, `#sedes`, `#planes`, `#galeria`, `#nosotros`, `#contacto`), tanto en el menú de escritorio como en el mobile y en los botones "Sumate ahora" / "Quiero este plan", apuntan a ids que existen realmente en el documento. No se encontraron anclas rotas ni `href="#"` sueltos (el único `action="#"` es el placeholder intencional del formulario).
- [x] **Formulario de contacto**: los 4 campos (Nombre, Email o teléfono, Sede de interés, Mensaje) tienen `<label for="...">` correctamente asociado al `id` de su input/select/textarea. Los campos Nombre, Email/teléfono y Mensaje tienen `required`; el campo Email/teléfono usa `type="text"` a propósito (acepta email o WhatsApp) en vez de `type="email"`, ya que el placeholder invita a ingresar cualquiera de los dos formatos.
- [x] **Imágenes**: las 13 etiquetas `<img>` referencian archivos que existen en `img/` (`logo.jpg`, `sede-tucuman-1.jpg` a `4.jpg`); todas tienen `alt` descriptivo (los usos del logo tienen `alt="Black Gym"`, aceptable por tratarse de un isologo). `loading="lazy"` está presente en todas las imágenes salvo la imagen principal del hero (`sede-tucuman-2.jpg` en la sección `#inicio`) y el logo del header, ambas por encima del pliegue — correcto que carguen sin lazy loading.
- [x] **Botón flotante de WhatsApp**: el link `https://wa.me/549XXXXXXXXXX` está bien formado (prefijo `549` + número), es consistente en las 5 apariciones del sitio (hero, tarjeta Tucumán, tarjeta Catamarca, footer y botón flotante), y todos abren con `target="_blank" rel="noopener"`.
- [x] **Responsive**: las clases `sm:`/`md:`/`lg:` de Tailwind están presentes en todas las secciones principales (header, hero, stats, clases, sedes, planes, galería, nosotros, contacto, footer), con grillas que pasan de 1-2 columnas en mobile a 3-4 en desktop.
- [x] **Sin links rotos ni imágenes sin `alt`**: no se detectaron otros problemas de integridad más allá de los pendientes listados abajo.

## Pendientes del cliente antes de publicar

1. **Número real de WhatsApp/teléfono** — el sitio usa el placeholder `549XXXXXXXXXX` en el botón flotante y en todos los links de contacto (hero, tarjetas de sedes, footer).
2. **Email de contacto real** — el sitio usa `info@blackgym.com.ar` marcado explícitamente como ejemplo en el footer.
3. **Precios reales de los planes** (Mensual/Trimestral/Anual) — hoy son valores de ejemplo ($25.000 / $69.000 / $240.000) para que el cliente los confirme o ajuste.
4. **Foto real de la sede Catamarca** — hoy hay un placeholder visual (ícono/gradiente) en la tarjeta de la sede porque no se consiguió una foto de esas instalaciones.
5. **Conectar el formulario de contacto a un servicio real de envío** (Formspree, EmailJS, backend propio, etc.) — hoy el formulario es estático (`action="#"`) y no envía datos a ningún lado.
6. **Confirmar la dirección de la sede Catamarca** (Av. Misiones y Juan B. Justo) — se descartó otra dirección que figuraba en la bio de Instagram por parecer desactualizada; falta que el cliente la confirme.

## Datos de contacto usados en el sitio (referencia)

- **Sede Tucumán** — Av. Independencia & Baltazar Aguirres, San Miguel de Tucumán — Lunes a Viernes 7:00 a 22:00 | Sábados 10:00 a 18:00 — IG @blackgym.tuc
- **Sede Catamarca** — Av. Misiones y Juan B. Justo, San Fernando del Valle de Catamarca — Lunes a Viernes 7:00 a 23:00 | Sábados 9:00 a 17:00 — IG @blackgym.cta
