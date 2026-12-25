# Audilu Web

Sitio web de presentación (*landing page*) del proyecto **Audilu**, una solución tecnológica inclusiva diseñada para asistir a padres sordos e hipoacúsicos en el cuidado de sus hijos.

Desarrollado como proyecto final del curso **"Programación Web: Frontend"** de **Potrero Digital (2023)**, aplicando estructura semántica, diseño visual, animaciones y componentes interactivos.

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/AOS-Animate_On_Scroll-6b50ab?style=flat-square" alt="AOS" />
</p>

## ✨ Secciones y funcionalidades

- **Header fijo dinámico:** barra de navegación con enlaces internos y cambio de fondo translúcido al hacer scroll (implementado con JavaScript).
- **Portada (Hero):** presentación principal con imagen flotante animada mediante `@keyframes` en CSS.
- **Acerca de y ¿Cómo funciona?:** explicación del proyecto en columnas y tarjetas paso a paso con efectos de elevación al pasar el cursor.
- **Galería de servicios:** grilla de imágenes del prototipo con descripción superpuesta en `:hover`.
- **Beneficios:** sección informativa acompañada de un carrusel interactivo de Bootstrap.
- **Nuestro equipo:** tarjetas con los integrantes y roles dentro del proyecto Audilu.
- **Footer:** enlaces directos a las redes sociales del proyecto y contacto vía Linktree.

## 🛠️ Tecnologías y librerías

- **HTML5:** estructura semántica (`header`, `nav`, `main`, `footer`).
- **CSS3:** variables personalizadas en `:root`, transiciones `:hover`, animaciones `@keyframes` y tipografía **Poppins** (Google Fonts).
- **JavaScript:** detección de evento `scroll` para el header e inicialización de animaciones.
- **Bootstrap 5.3.2:** carrusel, tarjetas y utilidades de maquetación (vía CDN).
- **AOS 2.3.4 (Animate On Scroll):** animaciones de entrada al desplazarse por las secciones.

## 📂 Estructura del repositorio

```text
audilu-web/
└── Proyecto Final/
    ├── index.html             # Estructura principal de la landing page
    └── public/
        ├── css/
        │   └── main.css       # Estilos, variables de color y animaciones
        ├── js/
        │   └── script.js      # Lógica de scroll del header e inicialización de AOS
        └── img/               # Logos, íconos, fotos del prototipo y slides del carrusel
```

## 🚀 Cómo verlo localmente

1. Cloná el repositorio:
   ```bash
   git clone [https://github.com/meel-dev/audilu-web.git](https://github.com/meel-dev/audilu-web.git)
   ```
2. Abrí el archivo `Proyecto Final/index.html` en tu navegador (o usá la extensión **Live Server** en VS Code).

## 🔗 Proyecto relacionado

- **App Android (Kotlin) + Firmware Arduino:** [meel-dev/audilu-repositorio](https://github.com/meel-dev/audilu-repositorio)

## 👩‍💻 Autora

Desarrollado por **Melanie Romero** para el curso *Programación Web: Frontend* — **Potrero Digital (2023)**.

<a href="https://www.linkedin.com/in/melanie-romero-5b4595303/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
