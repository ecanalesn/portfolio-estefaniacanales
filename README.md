# 👩‍💻 Portfolio Estefanía Canales: Full Stack Developer

![Vue 3](https://img.shields.io/badge/Vue-3-42b883)
![Vite 5](https://img.shields.io/badge/Vite-5-646cff)
![CSS3](https://img.shields.io/badge/CSS3-responsive-1572b6)
[![Netlify](https://img.shields.io/badge/Netlify-desplegado-00c7b7)](https://portfolio-estefaniacanales.netlify.app)

> 🌐 [**Ver el portfolio**](https://portfolio-estefaniacanales.netlify.app): desplegado en Netlify.

## 📋 Descripción del Proyecto
Portfolio personal de **Estefanía Canales, Full Stack Developer**. Presenta mi perfil, mis proyectos destacados con su demo y su código, mis habilidades agrupadas por áreas y un formulario de contacto. Es una single-page app en Vue 3, bilingüe (español e inglés) y con tema claro y oscuro.

> [!NOTE]
> Los seis proyectos destacados son aplicaciones completas y desplegadas: [Clavea](https://github.com/ecanalesn/clavea-presentacion) (React, TypeScript y Supabase), [NuestraDespensa](https://github.com/ecanalesn/nuestradespensa) (React, TypeScript y Supabase), [Tu Aula Musical](https://github.com/ecanalesn/tuaulamusical) (Vue 3 y asistente de IA con Gemini), [Mapa Musical Córdoba](https://github.com/ecanalesn/mapa-musical-cordoba) (Angular y Leaflet), [SoporteSalud](https://github.com/ecanalesn/soportesalud) (Java y Spring Boot) y [Forma-T](https://github.com/ecanalesn/forma-t) (Laravel y React).

## ✨ Características Principales
- 🧭 **Portada con llamadas a la acción**: presentación, rol, enlaces directos a proyectos y contacto, y redes.
- 🗂️ **Proyectos destacados**: tarjetas con captura, descripción, tecnologías y enlaces a la demo y al código (o a la presentación, si el código es privado); el resto de proyectos en una galería secundaria.
- 💼 **Sobre mí con formación y experiencia**: estudios con centro y fechas, y trayectoria desde 2022 en seis áreas (desarrollo web, análisis funcional, integraciones, automatización, sistemas y soporte), con las herramientas usadas en cada una.
- 🧩 **Habilidades por áreas**: frontend, backend y APIs, datos y automatización, integraciones y plataformas, sistemas y Microsoft 365, calidad y despliegue, seguridad y habilidades profesionales.
- ✉️ **Formulario de contacto**: con Netlify Forms, enviado sin recargar la página y con validación en el idioma activo.
- 🌗 **Tema claro y oscuro** y 🌍 **español e inglés**, con la preferencia guardada en el navegador.
- ♿ **Accesibilidad**: enlace para saltar al contenido, foco visible, menú móvil con `aria-expanded` y respeto a `prefers-reduced-motion`.
- 🔍 **SEO**: meta etiquetas, Open Graph, Twitter Cards y URL canónica.
- 📱 **Diseño Responsive**: maquetación con CSS Grid adaptada a móvil, tablet y escritorio.

## 🛠️ Tecnologías Utilizadas
- **Frontend**: Vue 3 (Composition API con `<script setup>`), Vite 5
- **Estilos**: CSS3 con variables por tema, CSS Grid y Flexbox; tipografías Sora y Work Sans
- **Librerías**: Font Awesome (iconos) y AOS (animaciones de entrada), cargadas por CDN
- **Formularios**: Netlify Forms
- **Despliegue**: Netlify
- **Control de versiones**: Git

## 📦 Requisitos Previos
- Node.js 20+ y npm
- Git

## 📁 Estructura del Proyecto
```text
portfolio-estefaniacanales/
├── index.html           # Meta etiquetas SEO, CDN y formulario oculto para Netlify Forms
├── netlify.toml         # Build, redirección SPA y cabeceras de seguridad y caché
├── public/
│   ├── favicon.ico
│   └── images/          # Foto y capturas de los proyectos (img01 a img10)
└── src/
    ├── App.vue          # Secciones, estado, textos en español e inglés y envío del formulario
    ├── main.js          # Punto de entrada
    └── css/
        └── styles.css   # Estilos con variables para los temas claro y oscuro
```

Es una single-page app sin router: la navegación usa anclas (`#sobremi`, `#proyectos`, `#skills`, `#contacto`).

## 🗄️ Datos
No hay base de datos. Los proyectos, las habilidades y los textos en los dos idiomas están en `App.vue`. Para añadir un proyecto basta con incluirlo en `featuredBase` o `moreBase` y añadir su captura en `public/images/`.

## 🚀 Instalación y Ejecución

### 1. Clonar el repositorio
```bash
git clone https://github.com/ecanalesn/portfolio-estefaniacanales.git
cd portfolio-estefaniacanales
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Ejecutar en modo desarrollo
```bash
npm run dev
```
Portfolio disponible en `http://localhost:5173`.

### 4. Generar la build de producción
```bash
npm run build      # genera dist/
npm run preview    # sirve la build en local para probarla
```

## 🌐 Despliegue en Netlify
El `netlify.toml` define el comando de build (`npm run build`), la carpeta publicada (`dist`), Node 22, la redirección de la SPA y cabeceras de seguridad y de caché.

El formulario de contacto incluye una copia oculta en `index.html` con los mismos campos para que Netlify lo detecte al compilar. Para recibir un email por cada mensaje: *Site configuration → Forms → Form notifications → Add notification → Email notification*.

**Desarrollado por**: Estefanía Canales
**Fecha**: 15/07/2025
