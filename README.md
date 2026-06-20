# Anshin Corredores de Seguros — sitio estático

4 páginas construidas a partir de tu `DESIGN.md` y `code.html`:

- `index.html` — Home (hero + formulario de cotización rápida)
- `cotizacion.html` — Flujo de cotización, paso 1 (selección de servicio, interactivo)
- `sectores.html` — Especialistas en Riesgos por Sector
- `soluciones.html` — Catálogo de productos con tabs Personas / Negocio (interactivo)

Mismo design system en las 4 (colores, tipografía Inter, spacing, radii) vía Tailwind CDN — no requiere build step.

## Cómo correrlo en tu localhost

1. Descarga esta carpeta a tu computadora.
2. Abre una terminal dentro de la carpeta `anshin-site`.
3. Corre:

   ```bash
   python3 -m http.server 8000
   ```

4. Abre tu navegador en **http://localhost:8000**

(Si no tienes Python, alternativas equivalentes: `npx serve .` con Node, o la extensión "Live Server" de VS Code.)

## Notas
- Las fotos usan Unsplash como placeholder — reemplázalas con fotografía real de la marca cuando la tengas.
- La navegación entre páginas y el flujo de cotización ya están conectados (botones "Cotizar Ahora" → `cotizacion.html`, tarjetas de sector/producto → `cotizacion.html`).
- Todo es HTML + Tailwind CDN, sin dependencias de build, así que puedes editar directamente y refrescar el navegador.
