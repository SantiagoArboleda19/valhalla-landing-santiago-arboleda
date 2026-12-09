# Valhalla — Landing Page

## Información del proyecto

| Dato | Información |
| --- | --- |
| Proyecto | Prueba Técnica Frontend · Coder Junior |
| Nombre | Santiago Arboleda |
| Clan | [Nombre de tu clan] |
| Cohorte | [Nombre de tu cohorte] |
| Versión | 1.0.0 |
| Fecha | Diciembre de 2026 |

## Descripción

Valhalla es una startup de Medellín que audita la calidad y seguridad del software de pequeñas y medianas empresas latinoamericanas.

Este proyecto consiste en desarrollar una landing page de una sola página, utilizando HTML5 semántico y CSS3, siguiendo el diseño de referencia y los requisitos establecidos en la prueba técnica.

La página presenta los servicios de Valhalla, explica cómo funciona el proceso de auditoría, responde preguntas frecuentes y muestra testimonios de clientes.

## Enlaces del proyecto

- **Repositorio GitHub:** [\[REPOSITORIO\]](https://github.com/SantiagoArboleda19/valhalla-landing-santiago-arboleda)
- **Sitio publicado en GitHub Pages:** [\[PAGES\]](https://github.com/SantiagoArboleda19/valhalla-landing-santiago-arboleda/deployments/github-pages)

## Tecnologías utilizadas

- **HTML5:** estructura semántica y accesible.
- **CSS3:** estilos, diseño responsive, Flexbox y CSS Grid.
- **Google Fonts:** tipografía Inter.
- **Git:** control de versiones.
- **GitHub:** alojamiento del repositorio y gestión de ramas y Pull Requests.
- **GitHub Pages:** publicación del sitio web.

No se utiliza JavaScript. Las interacciones se desarrollaron con funcionalidades nativas de HTML y CSS.

## Estructura del proyecto

```text
valhalla-landing-santiago-arboleda/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── assets/
│   ├── img/
│   └── icons/
│
└── README.md
```

## Secciones desarrolladas

### 1. Header

Encabezado con el logotipo de Valhalla y navegación hacia las diferentes secciones de la página.

El menú móvil utiliza un checkbox y CSS para mostrar u ocultar los enlaces sin necesidad de JavaScript.

### 2. Hero

Sección principal con el mensaje de presentación de Valhalla y un formulario para ingresar el correo electrónico.

Se utiliza la validación nativa de HTML mediante `type="email"` y `required`.

### 3. Nosotros

Presentación de la empresa, sus servicios de auditoría y una imagen relacionada con el desarrollo de software.

Incluye un enlace que dirige a la sección de servicios.

### 4. Cómo funciona

Presenta tres servicios principales:

- **Publicación:** planea, revisa y publica cada versión con controles de calidad automáticos.
- **Analítica:** mide el rendimiento de tu aplicación y recibe reportes fáciles de entender.
- **Acompañamiento:** un auditor asignado resuelve tus dudas y revisa contigo cada hallazgo.

### 5. Preguntas frecuentes y boletín

Incluye tres preguntas frecuentes implementadas con las etiquetas nativas `<details>` y `<summary>`.

También contiene un formulario de suscripción al boletín.

### 6. Testimonios

Muestra tres opiniones de clientes mediante tarjetas organizadas en un carrusel horizontal.

Se utiliza `overflow-x`, `scroll-snap` y enlaces internos para navegar entre los testimonios sin JavaScript.

### 7. Footer

Pie de página con los derechos reservados, enlaces a las secciones principales y un enlace para volver al inicio.

## Diseño y responsive

El proyecto utiliza un enfoque **mobile-first**, comenzando por los estilos para dispositivos móviles y agregando ajustes para pantallas más grandes.

Se utiliza una media query a partir de `913px` para adaptar la distribución de las secciones.

Las principales herramientas de distribución utilizadas son:

- **Flexbox:** navegación, formularios, indicadores y distribución de elementos.
- **CSS Grid:** organización de secciones en columnas.
- **Media Queries:** adaptación del diseño a diferentes tamaños de pantalla.
- **Scroll Snap:** navegación y desplazamiento entre testimonios.

### Sistema de diseño

| Token | Valor | Uso |
| --- | --- | --- |
| `--color-bg` | `#0D121C` | Fondo general |
| `--color-surface` | `#1C2333` | Tarjetas de testimonios |
| `--color-footer` | `#1E293B` | Pie de página |
| `--color-accent` | `#D6F98A` | Botones, etiquetas y elementos destacados |
| `--color-text` | `#FFFFFF` | Títulos y texto principal |
| `--color-muted` | `#8A93A6` | Párrafos secundarios |
| `--color-on-accent` | `#0D121C` | Texto sobre el color de acento |
| `--color-error` | `#FF6B6B` | Estados de error |

**Tipografía:** Inter, cargada desde Google Fonts.

**Radio de elementos:**
- Botones, inputs y etiquetas: `999px`.
- Tarjetas e imágenes: `24px`.

## Decisiones técnicas

### 1. Uso de etiquetas semánticas

Se utilizaron etiquetas como `<header>`, `<main>`, `<section>`, `<article>`, `<nav>` y `<footer>` para organizar el contenido según su función.

Esto facilita la comprensión de la estructura del documento, mejora la accesibilidad y evita utilizar `<div>` para todos los elementos.

### 2. Uso de CSS Grid y Flexbox

Se eligió Grid para organizar las secciones que necesitan distribuir su contenido en columnas, como Nosotros, Cómo funciona y Preguntas frecuentes.

Flexbox se utilizó para alinear elementos en una misma dirección, como los enlaces de navegación y los formularios.

### 3. Interacciones sin JavaScript

Se utilizaron funcionalidades nativas de HTML y CSS:

- Checkbox y `:checked` para el menú móvil.
- `<details>` y `<summary>` para las preguntas frecuentes.
- `overflow-x` y `scroll-snap` para el carrusel de testimonios.
- Enlaces internos para navegar entre los testimonios.

Estas decisiones permiten cumplir el requisito de desarrollar la página sin JavaScript.

## Control de versiones

El desarrollo se realizó utilizando Git y GitHub, trabajando con ramas independientes para cada sección.

Se utilizaron commits con el estándar Conventional Commits y Pull Requests para integrar los cambios en la rama principal.

Principales ramas de trabajo:

- `feature/header`
- `feature/hero`
- `feature/about`
- `feature/services`
- `feature/faq`
- `feature/testimonials`
- `feature/footer`
- `feature/desktop-responsive`

## Evidencias de funcionamiento

Agrega aquí las capturas reales del proyecto una vez publicado y probado.

### Vista móvil — 375px

![Vista móvil de Valhalla](assets/img/captura-mobile.png)

### Vista escritorio — 1440px

![Vista escritorio de Valhalla](assets/img/captura-desktop.png)

### Validación W3C

![Resultado de validación W3C](assets/img/validacion-w3c.png)

## Validación y pruebas

Antes de la entrega se debe comprobar:

- Visualización correcta desde 320px hasta 1440px o más.
- Navegación mediante teclado.
- Funcionamiento de los enlaces internos.
- Funcionamiento de los formularios y su validación nativa.
- Desplazamiento del carrusel de testimonios.
- Ausencia de desbordamientos horizontales.
- Validación del HTML mediante W3C.

**Nota:** las capturas de evidencias deben corresponder a pruebas realizadas sobre la versión final del proyecto.

## Uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo durante el desarrollo para resolver dudas sobre HTML, CSS, diseño responsive, accesibilidad y organización del código.

La implementación se realizó de manera progresiva, revisando las secciones y comprendiendo las decisiones técnicas utilizadas.

## Autor

**Santiago Arboleda**

Coder Junior — Riwi

Proyecto desarrollado como parte de la Prueba Técnica Frontend.