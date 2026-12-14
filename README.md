# AVORA · Curated Lifestyle, Places & Experiences

Plataforma web comercial desarrollada con **HTML5 semántico**, **CSS3 editorial** y **Bootstrap 5.3**, diseñada bajo una estética de hospitalidad contemporánea y lujo silencioso (**beige arena, marfil, negro carbón y tonos café expreso**).

## Características de Producción

- **Arquitectura Multipágina (7 vistas funcionales):**
  1. `index.html` — Portada editorial con barra de búsqueda *Concierge*, métricas de curaduría, lugares destacados y colecciones.
  2. `explore.html` — Directorio por 4 categorías (*Gastronomy*, *Wine & Spirits*, *Places & Stays*, *Art & Design*) con filtrado instantáneo.
  3. `experiences.html` — Agenda de actividades y talleres con filtrado por tipo y modal interactivo de solicitud de disponibilidad.
  4. `collections.html` — Selecciones temáticas (*The Wine Edit*, *After Hours*, *Coffee Culture*, *Weekend Escape*) conectadas dinámicamente al catálogo.
  5. `search.html` — Buscador en tiempo real combinado con filtros de categoría, ubicación, presupuesto y calificación.
  6. `place-details.html` — Ficha completa del establecimiento con selector de galería, carrusel ampliado, mapa, notas del curador y modal de reservación.
  7. `saved-places.html` — Lista personal de favoritos persistente mediante `localStorage` con contador sincronizado en el encabezado.
- **Componentes Interactivos Bootstrap 5.3:**
  - **Popovers (`data-bs-toggle="popover"`)**: Fichas rápidas con horarios, consumo promedio, código de vestimenta y recomendaciones del curador.
  - **Tooltips (`data-bs-toggle="tooltip"`)**: Ayudas contextuales en acciones de guardado, navegación, miniaturas y enlaces externos.
  - **Modales, Carousels y Toasts**: Retroalimentación visual inmediata en cada acción del usuario.

## Despliegue en GitHub Pages

1. Sube el contenido de la carpeta `AVORA-Platform-v2` a tu repositorio en GitHub.
2. Ve a **Settings > Pages** y selecciona la rama `main` (`/root`).
3. Tu plataforma quedará publicada y lista para recibir tráfico real.
