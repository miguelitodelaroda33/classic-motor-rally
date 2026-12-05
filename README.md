# I Rally & Concentración Histórica Classic Motor

Aplicación web SPA desarrollada con **Angular** (Standalone Components) para la gestión y difusión del **I Rally & Concentración Histórica Classic Motor**, una prueba de regularidad histórica organizada por el *Classic Motor Club*.

---

## Enlaces del Proyecto

* **URL de Producción (Vercel):** https://classic-motor-rally.vercel.app
* **Repositorio de Código (GitHub):** https://github.com/miguelitodelaroda33/classic-motor-rally

---

## Arquitectura y Decisiones Técnicas

El proyecto sigue una arquitectura modular, escalable y orientada a la accesibilidad y el rendimiento:

* **Framework y Enrutado:** Angular con componentes independientes (`standalone: true`) y carga perezosa (*Lazy Loading*) configurada mediante `provideRouter` en `app.routes.ts`.
* **Gestión de Estado Reactivo:** Uso nativo de **Angular Signals** (`signal()`, `computed()`, `input()`, `output()`) para el filtrado en tiempo real del catálogo de vehículos por categoría y búsqueda textual, así como para la gestión de modales y menús responsivos.
* **Arquitectura CSS (BEM + SCSS):**
  * Sistema centralizado de tokens de diseño en `src/styles/_variables.scss` (paleta cromática *British Racing Green*, burdeos clásico, cuero envejecido y papel pergamino; escala tipográfica y espaciados) y utilidades en `src/styles/_mixins.scss`.
  * Metodología **BEM** estricta en todos los componentes sin superar los 3 niveles de anidamiento.
  * Estrategia **Mobile-First** adaptada a los breakpoints `375px` (móvil), `768px` (tablet) y `1440px` (escritorio).
* **Accesibilidad (WCAG):** HTML5 semántico (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), etiquetas `aria-*`, contraste adecuado y foco visible (`:focus-visible`) en todos los controles interactivos.
* **Formularios Reactivos:** Validación en cliente con `ReactiveFormsModule`, control de estados y mensajes de error accesibles (`role="alert"`).

---

## Estructura de Rutas

| Ruta | Vista | Descripción |
| :--- | :--- | :--- |
| `/` | **Inicio** | Banner principal del evento, vehículos destacados y mapa del punto de encuentro. |
| `/catalogo` | **Catálogo** | Parque cerrado con filtrado reactivo (Signals) por categoría/texto y modal de ficha técnica. |
| `/itinerario` | **Itinerario** | Cronograma oficial de actividades, tramos de regularidad y mapa del recorrido. |
| `/inscripcion` | **Inscripción** | Boletín oficial con formulario reactivo y validación de datos del piloto y vehículo. |
| `/guia-estilo` | **Guía de Estilo** | Documentación interactiva de tokens SCSS, paleta HEX, tipografías y componentes BEM. |