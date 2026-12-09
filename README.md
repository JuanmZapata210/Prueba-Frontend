# Valhalla - Landing Page

Página web informativa (Landing Page) para **Valhalla**, un servicio especializado en auditar código, detectar riesgos de seguridad y ayudar a equipos de desarrollo a lanzar software confiable.

El proyecto está construido únicamente con **HTML5 y CSS3**, priorizando un diseño moderno, oscuro, responsivo y fácil de mantener.

---

## Secciones de la página

- **Barra de navegación (`header`):** Menú superior con enlaces internos para desplazarse directamente a cada sección de la página.
- **Inicio / Hero (`#home`):** Presentación principal del servicio y un formulario de suscripción por correo electrónico.
- **Nosotros (`#nosotros`):** Descripción de cómo funciona la auditoría de software, acompañada de un botón de acción y una ilustración.
- **Servicios (`#servicios`):** Presentación de los tres pilares del servicio (**Publicación**, **Analítica** y **Acompañamiento**), cada uno acompañado de un ícono.
- **Preguntas frecuentes (`#preguntas`):** Lista de dudas comunes de los clientes junto a un segundo formulario para suscribirse al boletín.
- **Testimonios (`#testimonios`):** Carrusel interactivo con reseñas reales de clientes que permite avanzar entre opiniones sin necesidad de JavaScript.
- **Pie de página (`footer`):** Información de derechos de autor y enlaces rápidos.

---

## ¿Cómo está construido? (Detalles técnicos)

- **Variables CSS (`:root`):** Toda la paleta de colores está centralizada (fondo oscuro `#0D121C`, color de acento verde lima `#D6F98A` y textos claros) para facilitar cambios de diseño en todo el sitio.
- **Maquetación moderna:** Se combina **Flexbox** (para menús, formularios y alineaciones verticales) con **CSS Grid** (para dividir secciones en columnas y organizar el footer).
- **Carrusel 100% en CSS:** Funciona ocultando botones `input[type="radio"]` y conectándolos mediante etiquetas `<label>`. Con el selector `:checked ~`, el navegador muestra únicamente el testimonio seleccionado.
- **Diseño Responsivo (Media Queries):** La página se adapta automáticamente a distintos tamaños de pantalla:
  - **Hasta `1200px` (tablets y pantallas medianas):** Las secciones de dos columnas pasan a una sola columna para evitar desbordamientos.
  - **Hasta `600px` (celulares):** El menú se apila verticalmente, los textos reducen su tamaño y los formularios se ajustan al ancho completo de la pantalla.

---

## Tecnologías y recursos utilizados

- **HTML5:** Estructura semántica (`header`, `nav`, `main`, `section`, `article`, `footer`).
- **CSS3:** Estilos, variables, Flexbox, Grid y Media Queries.
- **Google Fonts:** Tipografía principal `Inter`.
- **Google Material Symbols:** Íconos vectoriales usados en servicios y testimonios.

---

## Estructura del proyecto

```text
valhalla/
├── index.html
├── css/
│   └── style.css
└── assets/
    └── imagen/
        └── programadorPortada.png