<template>
  <div id="app" :class="isDarkMode ? 'dark-theme' : 'light-theme'">
    <a class="skip-link" href="#main">{{ t.skip }}</a>

    <!-- Cabecera -->
    <header class="header" role="banner">
      <div class="container header__inner">
        <a class="logo" href="#inicio" :aria-label="t.logoLabel">EC<span>.</span></a>
        <nav id="nav" class="nav" :class="{ 'nav--open': menuVisible }" :aria-label="t.navLabel">
          <ul>
            <li v-for="item in t.menu" :key="item.href">
              <a :href="item.href" @click="closeMenu">{{ item.label }}</a>
            </li>
          </ul>
        </nav>
        <div class="header__controls">
          <button type="button" class="icon-btn" @click="toggleTheme" :aria-label="t.themeToggle" :title="t.themeToggle">
            <i :class="isDarkMode ? 'fa-solid fa-sun' : 'fa-solid fa-moon'" aria-hidden="true"></i>
          </button>
          <button type="button" class="icon-btn icon-btn--text" @click="toggleLanguage" :aria-label="t.languageToggle" :title="t.languageToggle">
            {{ currentLanguage === 'es' ? 'EN' : 'ES' }}
          </button>
          <button type="button" class="icon-btn nav-toggle" @click="menuVisible = !menuVisible"
                  :aria-label="t.menuToggle" aria-controls="nav" :aria-expanded="menuVisible">
            <i :class="menuVisible ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'" aria-hidden="true"></i>
          </button>
        </div>
      </div>
    </header>

    <main id="main">
      <!-- Portada -->
      <section id="inicio" class="hero">
        <div class="container hero__inner">
          <div class="hero__text" data-aos="fade-up">
            <div class="hero__badges">
              <p class="eyebrow"><i class="fa-solid fa-location-dot eyebrow__icon" aria-hidden="true"></i>{{ t.hero.eyebrow }}</p>
              <!-- Disponibilidad: quitar este bloque cuando ya no se busque empleo -->
              <p class="eyebrow"><i class="fa-solid fa-laptop-house eyebrow__icon" aria-hidden="true"></i><span>{{ t.hero.availability }} <span class="nowrap">· {{ availabilityDate }}</span></span></p>
            </div>
            <h1>Estefanía Canales</h1>
            <p class="hero__role"><template v-for="(part, i) in t.hero.role.split(' · ')" :key="part"><span v-if="i" class="hero__sep" aria-hidden="true"> · </span><span class="nowrap">{{ part }}</span></template></p>
            <p class="hero__focus">{{ t.hero.focus }}</p>
            <p class="hero__lead">{{ t.hero.lead }}</p>
            <div class="hero__actions">
              <a class="btn btn--primary" href="#proyectos">{{ t.hero.ctaProjects }} <i class="fa-solid fa-arrow-down" aria-hidden="true"></i></a>
              <a class="btn btn--ghost" href="#contacto">{{ t.hero.ctaContact }}</a>
            </div>
            <ul class="social" :aria-label="t.socialLabel">
              <li><a href="https://github.com/ecanalesn" target="_blank" rel="noopener noreferrer" aria-label="GitHub"><i class="fa-brands fa-github" aria-hidden="true"></i></a></li>
              <li><a href="https://www.linkedin.com/in/ecanalesn/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn"><i class="fa-brands fa-linkedin-in" aria-hidden="true"></i></a></li>
              <li><a href="mailto:estefania.canalesn@gmail.com" aria-label="Email"><i class="fa-solid fa-envelope" aria-hidden="true"></i></a></li>
            </ul>
          </div>
          <div class="hero__photo" data-aos="zoom-in" data-aos-delay="150">
            <img src="/images/estefania.png" alt="Estefanía Canales" width="420" height="420">
          </div>
        </div>
      </section>

      <!-- Sobre mí -->
      <section id="sobremi" class="section">
        <div class="container" data-aos="fade-up">
          <p class="section__kicker">01</p>
          <h2>{{ t.about.title }}</h2>
        </div>
        <div class="container about">
          <div data-aos="fade-up">
            <p v-for="(paragraph, i) in t.about.paragraphs" :key="i" class="about__text">{{ paragraph }}</p>
          </div>
          <div class="education" data-aos="fade-up" data-aos-delay="100">
            <h3 class="education__title">{{ t.about.educationTitle }}</h3>
            <ul class="facts">
              <li v-for="ed in t.about.education" :key="ed.title" class="fact">
                <i :class="ed.icon" aria-hidden="true"></i>
                <div>
                  <strong>{{ ed.title }}</strong>
                  <span>{{ ed.school }}</span>
                  <span class="fact__date">{{ ed.date }}</span>
                </div>
              </li>
            </ul>
          </div>
        </div>

        <div class="container experience">
          <div class="experience__head" data-aos="fade-up">
            <h3>{{ t.about.experienceTitle }}</h3>
          </div>
          <div class="experience__grid">
            <article v-for="(area, i) in t.about.experience" :key="area.title" class="exp-card" :class="{ 'exp-card--wide': area.wide }" data-aos="fade-up" :data-aos-delay="(i % 2) * 80">
              <h4><i :class="area.icon" aria-hidden="true"></i>{{ area.title }}</h4>
              <ul class="exp-card__list">
                <li v-for="item in area.items" :key="item">{{ item }}</li>
              </ul>
              <ul class="chips chips--sm" :aria-label="t.about.toolsLabel">
                <li v-for="tool in area.tools" :key="tool">{{ tool }}</li>
              </ul>
              <a v-if="area.link" class="link exp-card__link" :href="area.link.url" target="_blank" rel="noopener noreferrer">
                <i class="fa-brands fa-github" aria-hidden="true"></i> {{ area.link.label }}
              </a>
            </article>
          </div>
        </div>
      </section>

      <!-- Proyectos -->
      <section id="proyectos" class="section section--alt">
        <div class="container">
          <div data-aos="fade-up">
            <p class="section__kicker">02</p>
            <h2>{{ t.projects.title }}</h2>
            <p class="section__intro">{{ t.projects.intro }}</p>
          </div>

          <div class="featured">
            <article v-for="(project, i) in t.projects.featured" :key="project.name" class="card card--featured"
                     data-aos="fade-up" :data-aos-delay="i * 100">
              <a class="card__media" :href="project.demo || project.code" target="_blank" rel="noopener noreferrer" tabindex="-1" aria-hidden="true">
                <img :src="project.image" alt="" loading="lazy">
              </a>
              <div class="card__body">
                <h3>{{ project.name }}</h3>
                <p>{{ project.description }}</p>
                <ul class="tags">
                  <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
                </ul>
                <div class="card__links">
                  <a v-if="project.demo" class="link" :href="project.demo" target="_blank" rel="noopener noreferrer">
                    <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> {{ t.projects.demo }}
                    <span class="visually-hidden">{{ project.name }}</span>
                  </a>
                  <a v-if="project.code" class="link" :href="project.code" target="_blank" rel="noopener noreferrer">
                    <i class="fa-brands fa-github" aria-hidden="true"></i> {{ project.codeLabel ? t.projects[project.codeLabel] : t.projects.code }}
                    <span class="visually-hidden">{{ project.name }}</span>
                  </a>
                </div>
              </div>
            </article>
          </div>

          <h3 class="subheading" data-aos="fade-up">{{ t.projects.toolsTitle }}</h3>
          <div class="tools-grid">
            <article v-for="(tool, i) in t.projects.tools" :key="tool.name" class="card tool-card" :class="{ 'tool-card--wide': tool.wide }" data-aos="fade-up" :data-aos-delay="i * 100">
              <div class="tool-card__head">
                <i :class="tool.icon" aria-hidden="true"></i>
                <h3>{{ tool.name }}</h3>
              </div>
              <p>{{ tool.description }}</p>
              <ul class="tags">
                <li v-for="tag in tool.tags" :key="tag">{{ tag }}</li>
              </ul>
              <div class="card__links">
                <a v-if="tool.demo" class="link" :href="tool.demo" target="_blank" rel="noopener noreferrer">
                  <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> {{ t.projects.demo }}
                  <span class="visually-hidden">{{ tool.name }}</span>
                </a>
                <a class="link" :href="tool.code" target="_blank" rel="noopener noreferrer">
                  <i class="fa-brands fa-github" aria-hidden="true"></i> {{ t.projects.code }}
                  <span class="visually-hidden">{{ tool.name }}</span>
                </a>
              </div>
            </article>
          </div>

          <h3 class="subheading" data-aos="fade-up">{{ t.projects.moreTitle }}</h3>
          <ul class="more">
            <li v-for="(project, i) in t.projects.more" :key="project.name" data-aos="fade-up" :data-aos-delay="(i % 3) * 80">
              <a class="card card--small" :href="project.url" target="_blank" rel="noopener noreferrer">
                <span class="card__media"><img :src="project.image" alt="" loading="lazy"></span>
                <span class="card__body">
                  <strong>{{ project.name }}</strong>
                  <span>{{ project.tech }}</span>
                </span>
              </a>
            </li>
          </ul>
        </div>
      </section>

      <!-- Habilidades -->
      <section id="skills" class="section">
        <div class="container">
          <div data-aos="fade-up">
            <p class="section__kicker">03</p>
            <h2>{{ t.skills.title }}</h2>
          </div>
          <div class="skills">
            <div v-for="(group, i) in t.skills.groups" :key="group.title" class="skill-group" :class="{ 'skill-group--wide': group.wide }" data-aos="fade-up" :data-aos-delay="(i % 3) * 80">
              <h3><i :class="group.icon" aria-hidden="true"></i>{{ group.title }}</h3>
              <ul class="chips">
                <li v-for="item in group.items" :key="item">{{ item }}</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Contacto -->
      <section id="contacto" class="section section--alt">
        <div class="container contact">
          <div class="contact__info" data-aos="fade-up">
            <p class="section__kicker">04</p>
            <h2>{{ t.contact.title }}</h2>
            <p class="section__intro">{{ t.contact.intro }}</p>
            <ul class="contact__list">
              <li>
                <i class="fa-solid fa-envelope" aria-hidden="true"></i>
                <a href="mailto:estefania.canalesn@gmail.com">estefania.canalesn@gmail.com</a>
              </li>
              <li>
                <i class="fa-solid fa-phone" aria-hidden="true"></i>
                <a href="tel:+34616471534">616 47 15 34</a>
              </li>
              <li>
                <i class="fa-brands fa-linkedin-in" aria-hidden="true"></i>
                <a href="https://www.linkedin.com/in/ecanalesn/" target="_blank" rel="noopener noreferrer">linkedin.com/in/ecanalesn</a>
              </li>
              <li>
                <i class="fa-brands fa-github" aria-hidden="true"></i>
                <a href="https://github.com/ecanalesn" target="_blank" rel="noopener noreferrer">github.com/ecanalesn</a>
              </li>
              <li>
                <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
                <span>{{ t.contact.location }}</span>
              </li>
            </ul>
          </div>

          <form class="form" name="contact" method="POST" data-netlify="true" netlify-honeypot="bot-field"
                :aria-label="t.contact.formLabel" @submit.prevent="handleContactSubmit" data-aos="fade-up" data-aos-delay="100">
            <input type="hidden" name="form-name" value="contact" />
            <p hidden><label>Don't fill this out: <input name="bot-field" /></label></p>
            <div class="form__row">
              <label>
                <span>{{ t.contact.name }}</span>
                <input type="text" name="name" autocomplete="name" required />
              </label>
              <label>
                <span>{{ t.contact.email }}</span>
                <input type="email" name="email" autocomplete="email" required @invalid="onEmailInvalid" @input="clearCustomValidity" />
              </label>
            </div>
            <div class="form__row">
              <label>
                <span>{{ t.contact.phone }} <em>{{ t.contact.optional }}</em></span>
                <input type="tel" name="phone" autocomplete="tel" pattern="[0-9]{9}" :title="t.contact.phoneInvalid" @invalid="onPhoneInvalid" @input="clearCustomValidity" />
              </label>
              <label>
                <span>{{ t.contact.subject }}</span>
                <input type="text" name="subject" required />
              </label>
            </div>
            <label>
              <span>{{ t.contact.message }}</span>
              <textarea name="message" rows="6" required></textarea>
            </label>
            <button class="btn btn--primary" type="submit" :disabled="formStatus === 'sending'">
              {{ formStatus === 'sending' ? t.contact.sending : t.contact.send }}
              <i class="fa-regular fa-paper-plane" aria-hidden="true"></i>
            </button>
            <p v-if="formStatus === 'success'" class="form-status form-status--success" role="status">{{ t.contact.successMessage }}</p>
            <p v-else-if="formStatus === 'error'" class="form-status form-status--error" role="alert">{{ t.contact.errorMessage }}</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container footer__inner">
        <p>© {{ year }} Estefanía Canales</p>
        <a href="#inicio" class="icon-btn" :aria-label="t.backToTop"><i class="fa-solid fa-arrow-up" aria-hidden="true"></i></a>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const menuVisible = ref(false)
const isDarkMode = ref(true)
const currentLanguage = ref('es')
const year = new Date().getFullYear()
// Mes y año actuales, en el idioma activo (p. ej. «nov 2026»)
const availabilityDate = computed(() =>
  new Date().toLocaleDateString(currentLanguage.value === 'es' ? 'es-ES' : 'en-GB', { month: 'short', year: 'numeric' })
)

// Proyectos destacados: datos comunes a los dos idiomas
const featuredBase = [
  {
    name: 'Clavea',
    image: '/images/img01.png',
    demo: 'https://clavea.onrender.com/',
    code: 'https://github.com/ecanalesn/clavea-presentacion',
    codeLabel: 'presentation',
    tags: ['React 19', 'TypeScript', 'Supabase', 'PWA', 'Web Push', 'Vitest']
  },
  {
    name: 'NuestraDespensa',
    image: '/images/img11.png',
    demo: 'https://nuestradespensa.onrender.com/',
    code: 'https://github.com/ecanalesn/nuestradespensa',
    tags: ['React 19', 'TypeScript', 'Tailwind CSS 4', 'Supabase', 'PWA', 'IndexedDB', 'OCR']
  },
  {
    name: 'Tu Aula Musical',
    image: '/images/img05.png',
    demo: 'https://tuaulamusical.com',
    code: 'https://github.com/ecanalesn/tuaulamusical',
    tags: ['Vue 3', 'Gemini API', 'Netlify Functions', 'GA4', 'GTM', 'SEO']
  },
  {
    name: 'Mapa Musical Córdoba',
    image: '/images/img02.png',
    demo: 'https://mapa-musical-cordoba.onrender.com/',
    code: 'https://github.com/ecanalesn/mapa-musical-cordoba',
    tags: ['Angular 20', 'TypeScript', 'Leaflet', 'GeoJSON', 'API REST', 'Jasmine']
  },
  {
    name: 'SoporteSalud',
    image: '/images/img03.png',
    demo: 'https://soportesalud.onrender.com/',
    code: 'https://github.com/ecanalesn/soportesalud',
    tags: ['Java 21', 'Spring Boot 4', 'JPA', 'Chart.js', 'JUnit', 'Docker']
  },
  {
    name: 'Forma-T',
    image: '/images/img04.png',
    demo: 'https://forma-t.onrender.com/',
    code: 'https://github.com/ecanalesn/forma-t',
    tags: ['Laravel 12', 'React 19', 'Sanctum', 'Tailwind CSS', 'Docker']
  }
]

const moreBase = [
  { name: 'Roomio', image: '/images/img06.png', url: 'https://landingroomio.netlify.app/', tech: 'React' },
  { name: 'Footlily', image: '/images/img07.png', url: 'https://footlily.netlify.app/', tech: 'React' },
  { name: 'PasapalabraDaw', image: '/images/img08.png', url: 'https://pasapalabradaw.netlify.app/', tech: 'JavaScript' },
  { name: 'Musimemory', image: '/images/img09.png', url: 'https://musimemory.netlify.app/', tech: 'JavaScript' },
  { name: 'Numerix', image: '/images/img10.png', url: 'https://calculadoranumerix.netlify.app/', tech: 'JavaScript' }
]

// Habilidades: los nombres propios se comparten; los términos genéricos se traducen
const skillItemsFor = (es) => ({
  frontend: ['HTML5', 'CSS3 / Sass', 'JavaScript', 'TypeScript', 'Vue 3', 'React', 'Next.js', 'Angular', 'Tailwind CSS', 'Bootstrap', 'Leaflet', 'Chart.js', 'PWA', 'Web Push', 'IndexedDB'],
  backend: ['Java', 'Spring Boot', 'PHP', 'Laravel', 'Node.js', 'Python', 'C#', 'ASP.NET Core', 'Deluge', 'Netlify Functions', es ? 'APIs REST' : 'REST APIs'],
  data: ['MySQL', 'PostgreSQL', 'Supabase', 'Oracle', 'PL/SQL', 'SQLite', 'JPA / Hibernate', 'pandas', 'openpyxl', 'ETL', es ? 'Expresiones regulares' : 'Regular expressions', 'n8n', 'PowerShell', 'GeoJSON', es ? 'IA generativa (ChatGPT, Claude, Gemini)' : 'Generative AI (ChatGPT, Claude, Gemini)', es ? 'API de Gemini' : 'Gemini API'],
  integrations: ['ERP', 'HubSpot', 'Bitrix24', 'Zoho CRM', 'Clientify', 'Holded', 'WooCommerce', 'WordPress', 'Elementor Pro', 'LearnDash', 'AffiliateWP', 'Code Snippets', 'Moodle', 'eXeLearning', 'SCORM', 'H5P', 'Edwiser Bridge', 'Zoho SalesIQ', 'Zoho Flow', 'Zoho Forms', 'Superchat', 'WhatsApp Business', es ? 'Pasarelas de pago' : 'Payment gateways'],
  systems: ['Zoho Desk', 'Freshdesk', 'osTicket', 'Microsoft 365', 'Entra ID (Azure AD)', 'Exchange Online', 'Teams', 'SharePoint', 'OneDrive', es ? 'Hosting y dominios' : 'Hosting & domains', es ? 'Copias de seguridad' : 'Backups', 'Varnish Cache'],
  tools: ['Git', 'GitHub Actions', 'Jira', 'Docker', 'Maven', 'JUnit', 'Mockito', 'Jasmine', 'Vitest', 'xUnit', 'Netlify', 'Vercel', 'Render', es ? 'SEO técnico' : 'Technical SEO', 'GA4', 'Google Tag Manager', 'Meta Events', 'JSON-LD', 'Core Web Vitals'],
  security: [es ? 'Autenticación y autorización' : 'Authentication & authorization', 'Supabase Auth', 'Laravel Sanctum', 'Row Level Security (RLS)', es ? 'Permisos por rol' : 'Role-based access control', es ? 'Mínimo privilegio' : 'Least privilege', es ? 'Gestión de credenciales y claves API' : 'Credential & API key management', 'Entra ID', 'PGP (GnuPG / Kleopatra)', 'Consent Mode v2']
})
const skillsEs = skillItemsFor(true)
const skillsEn = skillItemsFor(false)

// Herramientas usadas en cada área de experiencia
const expTools = {
  integration: ['WooCommerce', 'Holded', 'Zoho CRM', 'Zoho SalesIQ', 'ChatGPT', 'Deluge', 'Moodle', 'Edwiser Bridge', 'Superchat', 'BBVA Consumer Finance', 'GnuPG / Kleopatra'],
  analysis: ['Jira', 'Scrum', 'Claude', 'Gemini'],
  web: ['Vue 3', 'Vue Router', 'Next.js', 'Supabase Auth', 'Vercel', 'Gemini API', 'Netlify Functions', 'WordPress', 'Elementor Pro', 'LearnDash', 'WooCommerce', 'PHP', 'AffiliateWP', 'Code Snippets', 'GA4', 'Google Tag Manager', 'Meta Events', 'Consent Mode v2', 'JSON-LD', 'Core Web Vitals', 'Netlify Forms'],
  automation: ['Python', 'pandas', 'openpyxl', 'PostgreSQL', 'Excel', 'Regex', 'Zoho Flow', 'n8n', 'PowerShell'],
  systems: ['Microsoft 365', 'Entra ID', 'Exchange Online', 'Teams', 'SharePoint', 'OneDrive', 'PostgreSQL', 'Row Level Security'],
  support: ['ERP', 'Bitrix24', 'Zoho Desk', 'Freshdesk', 'osTicket', 'Varnish Cache']
}

const translations = {
  es: {
    skip: 'Saltar al contenido',
    logoLabel: 'Estefanía Canales, ir al inicio',
    navLabel: 'Navegación principal',
    themeToggle: 'Cambiar tema',
    languageToggle: 'Switch to English',
    menuToggle: 'Abrir o cerrar el menú',
    socialLabel: 'Redes y contacto',
    backToTop: 'Volver arriba',
    menu: [
      { href: '#sobremi', label: 'Sobre mí' },
      { href: '#proyectos', label: 'Proyectos' },
      { href: '#skills', label: 'Habilidades' },
      { href: '#contacto', label: 'Contacto' }
    ],
    hero: {
      eyebrow: 'Córdoba, España',
      availability: 'Abierta a oportunidades 100 % remoto',
      role: 'Full Stack Developer · Analista Técnico Funcional',
      focus: 'Integración de sistemas · Automatización · Desarrollo web',
      lead: 'Desarrollo aplicaciones web completas, de la base de datos a la interfaz, con Java/Spring Boot, PHP/Laravel, Angular, React, Next.js y Vue, e integro y automatizo los sistemas de negocio. Priorizo el rendimiento, la accesibilidad y la fiabilidad en producción.',
      ctaProjects: 'Ver proyectos',
      ctaContact: 'Contactar'
    },
    about: {
      title: 'Sobre mí',
      paragraphs: [
        'Soy Full Stack Developer y Analista Técnico Funcional, especializada en integración de sistemas y automatización de procesos, y Técnico Superior en Desarrollo de Aplicaciones Web. Llevo años creando y manteniendo webs con SEO técnico y analítica, y desde 2022 he trabajado en proyectos de los sectores de formación y sanidad: integración de plataformas mediante APIs, automatización de procesos y datos, administración de Microsoft 365, implantación de CRM, ERP y sistemas de tickets, soporte de aplicaciones y desarrollo de aplicaciones internas con Next.js y Supabase.',
        'Mi objetivo es que los sistemas compartan un mismo dato, que las tareas manuales se conviertan en procesos automáticos y que las incidencias se resuelvan desde su origen para que no vuelvan a repetirse.',
        'Antes de centrarme en la tecnología trabajé en docencia y en coordinación de formación: era el nexo con empresas del sector STEM para la formación de sus empleados, detectaba sus necesidades formativas y elaboraba su plan anual, diseñaba cursos e itinerarios e-learning con eXeLearning, SCORM y H5P, administraba Moodle, elaboraba KPIs de participación y finalización y realizaba el seguimiento del alumnado con HubSpot. También desempeñé funciones de administración: contabilidad, emisión de presupuestos y facturas en Holded, nóminas, contratos, control horario, reducción de costes y diseño de embudos de venta y campañas de email marketing en Clientify. Esta trayectoria me permite entender a fondo los procesos de negocio que automatizo y comunicar lo técnico con claridad a perfiles no técnicos.'
      ],
      experienceTitle: 'Experiencia',
      toolsLabel: 'Herramientas utilizadas',
      experience: [
        {
          title: 'Desarrollo web, SEO y analítica',
          icon: 'fa-solid fa-globe',
          wide: true,
          items: [
            'Diseñar, desarrollar y mantener la web de mi proyecto personal de clases particulares de música: SPA con Vue 3 y Vue Router, responsive y accesible, centrada en la experiencia de usuario y la captación de alumnado, con un asistente de IA integrado con la API de Gemini mediante Netlify Functions que resuelve dudas, deriva a WhatsApp y mide su embudo en GA4.',
            'Implantar la autenticación en servidor con Supabase SSR y middleware de Next.js en una aplicación interna con Next.js 14 y TypeScript, y desbloquear su despliegue en Vercel.',
            'Desarrollar a medida en WordPress y WooCommerce con PHP: plugin propio para la venta multidivisa, reglas en mu-plugins y funcionalidades con Code Snippets (precios y moneda por país, métodos de pago por producto).',
            'Implantar AffiliateWP para el programa de afiliados, con desarrollo a medida en PHP.',
            'Mantener las webs de una escuela online: España con WordPress y Elementor Pro, y Latinoamérica con LearnDash.',
            'Aplicar SEO técnico: estructura y enlazado interno, metadatos por ruta, Open Graph, datos estructurados JSON-LD (MusicSchool, LocalBusiness y FAQPage), velocidad y Core Web Vitals.',
            'Implementar el tracking con GA4, Google Tag Manager, Meta Events y UTMs, con Consent Mode v2 (banner de cookies propio y consentimiento denegado por defecto) y páginas vistas virtuales enviadas al dataLayer desde Vue Router.',
            'Medir las conversiones con eventos de negocio en GA4 (clics en WhatsApp y teléfono, envío de formularios y visualización de precios), depurados con la Vista Previa de GTM y Tag Assistant y documentados en un plan de medición.',
            'Implementar formularios de contacto y matrícula con Netlify Forms, con validación y confirmación de envío al usuario.'
          ],
          tools: expTools.web
        },
        {
          title: 'Análisis funcional y gestión de proyectos',
          icon: 'fa-solid fa-clipboard-list',
          wide: true,
          items: [
            'Recoger en reuniones con dirección y áreas académicas sus necesidades y traducirlas en requisitos claros para el equipo técnico y los proveedores.',
            'Redactar en Jira las historias de usuario y los criterios de aceptación de cada evolutivo, participar en el refinamiento del backlog y en la planificación y revisión de los sprints (Scrum) y resolver las dudas funcionales del equipo de desarrollo.',
            'Diseñar y ejecutar las pruebas funcionales en preproducción, validar cada entrega antes del paso a producción y hacer seguimiento de las incidencias hasta su cierre.',
            'Definir el sistema de avisos de entregas del alumnado, en la plataforma y por correo (a los 7 días, a los 3 días y el mismo día), y adaptar el calendario a la identidad de la empresa.',
            'Utilizar IA generativa (Claude, Gemini) para elaborar requisitos, documentación y casos de prueba.'
          ],
          tools: expTools.analysis
        },
        {
          title: 'Integración de sistemas y APIs',
          icon: 'fa-solid fa-diagram-project',
          items: [
            'Integrar la tienda con contabilidad y facturación (Holded) y con el CRM, con el SKU como clave única para garantizar la trazabilidad del dato.',
            'Automatizar procesos con Zoho e integrar ChatGPT en el asistente conversacional de Zoho SalesIQ, programado en Deluge, con búsqueda de estudiantes en el CRM.',
            'Diseñar y consumir APIs REST con autenticación, paginación y reintentos, y conectar la tienda con Moodle mediante Edwiser Bridge para automatizar la matrícula tras la compra.',
            'Desarrollar en Python la extracción automatizada del historial de conversaciones de WhatsApp Business mediante la API de Superchat, con exportación estructurada para su análisis.',
            'Implantar el plugin de financiación al consumo de BBVA en WooCommerce, con entorno de pruebas y validación del pago de extremo a extremo, y establecer el intercambio cifrado de ficheros con la entidad mediante PGP.',
            'Auditar conexiones y claves API, retirando flujos obsoletos y credenciales sin uso para reducir el riesgo de seguridad.'
          ],
          tools: expTools.integration
        },
        {
          title: 'Automatización de procesos y datos',
          icon: 'fa-solid fa-robot',
          items: [
            'Automatizar con Python y Excel los informes para dirección: previsión de ingresos a plazos a doce meses, ventas semanales e impagos por formación, edición y plataforma (España y Latinoamérica), con multimoneda, lógica incremental y reanudable y salida en Excel con formato.',
            'Diseñar y mantener procesos ETL multitienda y multidivisa, con clasificación de productos por expresiones regulares para informes por categoría.',
            'Automatizar procesos con Zoho Flow y n8n, como los avisos de impago por email, y tareas de mantenimiento con PowerShell.',
            'Auditar la calidad de cerca de 500 registros entre base de datos y Excel, localizar 49 incidencias de integridad y generar con Python (openpyxl) una tabla de validación para normalizar más de 170 variantes de valores en un catálogo único.'
          ],
          tools: expTools.automation,
          link: { label: 'Ver versión anonimizada en GitHub', url: 'https://github.com/ecanalesn/automation-reports' }
        },
        {
          title: 'Administración de sistemas',
          icon: 'fa-solid fa-server',
          items: [
            'Administrar Microsoft 365: usuarios y grupos en Entra ID, altas y bajas, permisos, acceso a aplicaciones e inventario de licencias.',
            'Gestionar Exchange Online, Teams, SharePoint y OneDrive, definiendo los permisos por nivel de acceso.',
            'Auditar las políticas de Row Level Security de PostgreSQL, corregir una escalada de privilegios e implantar permisos por rol.',
            'Gestionar el hosting y los dominios corporativos, las copias de seguridad y los entornos de producción y pruebas.'
          ],
          tools: expTools.systems
        },
        {
          title: 'Implantación, soporte y servicio',
          icon: 'fa-solid fa-headset',
          items: [
            'Implantar ERP en clínicas y centros médicos: toma de requisitos, ajuste y configuración para cada centro, reuniones con el cliente, formación del personal y soporte posterior a la implantación.',
            'Analizar la viabilidad e implantar Bitrix24 como CRM corporativo.',
            'Implantar y configurar los sistemas de tickets en Zoho Desk y Freshdesk, con sus flujos y reglas de clasificación, y gestionar y resolver tickets en Zoho Desk, Freshdesk y osTicket.',
            'Coordinar el soporte de nivel 1 y elaborar informes mensuales para dirección con tiempos de respuesta y resolución.',
            'Analizar la causa raíz de incidencias recurrentes y darles solución definitiva: matrículas fallidas, errores en pagos, correos no entregados y lentitud en picos de matrícula, resuelta con Varnish Cache.',
            'Elaborar documentación técnica y manuales de procedimiento y formar al equipo en Moodle, WooCommerce y Zoho.'
          ],
          tools: expTools.support
        }
      ],
      educationTitle: 'Formación',
      education: [
        { icon: 'fa-solid fa-laptop-code', title: 'Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web (DAW)', school: 'iLERNA', date: '2025' },
        { icon: 'fa-solid fa-chalkboard-user', title: 'Máster en Profesorado de ESO y Bachillerato, FP y Enseñanza de Idiomas', school: 'Universidad de Córdoba', date: '2020' },
        { icon: 'fa-solid fa-music', title: 'Licenciatura en Música, especialidad Flamencología', school: 'Conservatorio Superior de Música «Rafael Orozco»', date: '2015' }
      ]
    },
    projects: {
      title: 'Proyectos',
      intro: 'Aplicaciones en producción que puedes probar en directo y cuyo código puedes revisar en GitHub.',
      demo: 'Ver demo',
      code: 'Código',
      presentation: 'Ver presentación',
      toolsTitle: 'Backend, bases de datos y automatización',
      tools: [
        {
          name: 'Report Automation Toolkit',
          icon: 'fa-brands fa-python',
          description: 'Scripts en Python que convierten exportaciones de WooCommerce en informes de Excel con formato: ventas semanales por categoría, previsión de cobros a plazos, detección de impagos y exportación incremental y reanudable de conversaciones, con descargas concurrentes desde la API.',
          tags: ['Python', 'pandas', 'openpyxl', 'requests', 'Regex', 'PHP'],
          code: 'https://github.com/ecanalesn/automation-reports'
        },
        {
          name: 'Automation Reports Java',
          icon: 'fa-brands fa-java',
          description: 'Migración a Java de los informes de ventas y previsión de cobros: lectura de CSV de WooCommerce, importes con BigDecimal, validación de divisas y generación del Excel. 56 tests y CI en Linux y Windows.',
          tags: ['Java 21', 'Maven', 'Apache POI', 'OpenCSV', 'JUnit 5', 'GitHub Actions'],
          code: 'https://github.com/ecanalesn/automation-reports-java'
        },
        {
          name: 'SoporteSalud .NET',
          icon: 'fa-solid fa-database',
          wide: true,
          description: 'Versión de SoporteSalud en C# y ASP.NET Core MVC con la lógica de negocio en Oracle: un paquete PL/SQL con procedimientos almacenados para crear, poner en curso, resolver y reabrir tickets, bloqueo optimista, listados paginados con SYS_REFCURSOR y errores propios que la API REST traduce a respuestas RFC 9457. Oracle 23ai en Docker con datos de demostración, tests con xUnit y CI con GitHub Actions.',
          tags: ['C#', 'ASP.NET Core', '.NET 10', 'Oracle', 'PL/SQL', 'ODP.NET', 'xUnit', 'Docker'],
          code: 'https://github.com/ecanalesn/soportesalud-net'
        }
      ],
      moreTitle: 'Otros proyectos',
      featured: [
        { description: 'Agenda de clases para academias, instalable en el móvil: anotaciones de progreso con gráfica mensual, temporizador con avisos, control de pagos con clases anuladas y festivos, y una cuenta de solo lectura para cada alumno/a o su familia, con notificaciones push 24 h y 1 h antes de cada clase. Supabase con RLS, modo sin conexión, 82 tests y demo sin cuenta.' },
        { description: 'Despensa, lista de la compra y gasto de una casa, compartidos entre varios móviles y usables sin conexión. Escáner de códigos de barras, importación de tickets con OCR y comparación de precios por kilo o litro. Tiene demo sin cuenta.' },
        { description: 'Web de mis clases particulares de música en Córdoba, con un asistente de IA hecho con Gemini que responde dudas sobre clases, precios y horarios y, cuando detecta interés, lleva a WhatsApp. La clave de la API queda en una Netlify Function y los precios se leen de los mismos JSON que la web. Embudo del chat medido en GA4, Consent Mode v2 y SEO con páginas prerenderizadas.' },
        { description: 'Web GIS con los conservatorios, escuelas de música y salas de concierto de Córdoba en capas temáticas, búsqueda sin tildes, filtro por estilo y ortofoto del IGN. Análisis funcional con 9 historias de usuario y criterios de aceptación, y plan de pruebas documentado.' },
        { description: 'Gestión de incidencias técnicas para una red de clínicas: SLA por prioridad, panel de indicadores e informe mensual. 63 tests y CI con GitHub Actions.' },
        { description: 'Plataforma de formación musical con catálogo de cursos, matrículas y roles de administrador y estudiante. API REST con autenticación por tokens.' }
      ]
    },
    skills: {
      title: 'Habilidades',
      groups: [
        { title: 'Frontend', icon: 'fa-solid fa-display', items: skillsEs.frontend },
        { title: 'Backend y APIs', icon: 'fa-solid fa-code', items: skillsEs.backend },
        { title: 'Datos y automatización', icon: 'fa-solid fa-database', items: skillsEs.data },
        { title: 'CRM, ERP e integraciones', icon: 'fa-solid fa-diagram-project', items: skillsEs.integrations },
        { title: 'Service desk y sistemas', icon: 'fa-solid fa-server', items: skillsEs.systems },
        { title: 'Calidad, despliegue y web', icon: 'fa-solid fa-gears', items: skillsEs.tools },
        { title: 'Seguridad', icon: 'fa-solid fa-shield-halved', wide: true, items: skillsEs.security },
        { title: 'Profesionales', icon: 'fa-solid fa-people-group', wide: true, items: ['Análisis funcional', 'Toma de requisitos', 'Historias de usuario', 'Criterios de aceptación', 'Pruebas funcionales', 'Gestión de proyectos', 'Estudios de viabilidad', 'Implantación de herramientas', 'Tests A/B', 'Análisis de causa raíz', 'Coordinación de equipos', 'Informes para dirección', 'Reducción de costes', 'Documentación técnica', 'Formación a usuarios', 'Mejora de procesos', 'Comunicación', 'Scrum y Kanban', 'Planes de formación', 'Diseño instruccional'] }
      ]
    },
    contact: {
      title: 'Contacto',
      intro: '¿Tienes un proyecto o una oferta? Escríbeme y te responderé lo antes posible.',
      location: 'Córdoba, España',
      formLabel: 'Formulario de contacto',
      name: 'Nombre',
      email: 'Email',
      phone: 'Teléfono',
      optional: '(opcional)',
      subject: 'Asunto',
      message: 'Mensaje',
      send: 'Enviar mensaje',
      sending: 'Enviando…',
      successMessage: '¡Gracias! Tu mensaje se ha enviado correctamente.',
      errorMessage: 'No se pudo enviar el mensaje. Inténtalo de nuevo o escríbeme a estefania.canalesn@gmail.com.',
      phoneInvalid: 'Introduce un teléfono de 9 dígitos (ej. 600123456).',
      emailInvalid: 'Introduce un email válido (ej. usuario@dominio.com).'
    }
  },
  en: {
    skip: 'Skip to content',
    logoLabel: 'Estefanía Canales, go to top',
    navLabel: 'Main navigation',
    themeToggle: 'Toggle theme',
    languageToggle: 'Cambiar a español',
    menuToggle: 'Open or close the menu',
    socialLabel: 'Social and contact',
    backToTop: 'Back to top',
    menu: [
      { href: '#sobremi', label: 'About' },
      { href: '#proyectos', label: 'Projects' },
      { href: '#skills', label: 'Skills' },
      { href: '#contacto', label: 'Contact' }
    ],
    hero: {
      eyebrow: 'Córdoba, Spain',
      availability: 'Open to 100% remote roles',
      role: 'Full Stack Developer · Technical Functional Analyst',
      focus: 'Systems integration · Automation · Web development',
      lead: 'I build complete web applications, from the database to the interface, with Java/Spring Boot, PHP/Laravel, Angular, React, Next.js and Vue. I also integrate and automate business systems. I prioritise performance, accessibility and reliability in production.',
      ctaProjects: 'See projects',
      ctaContact: 'Get in touch'
    },
    about: {
      title: 'About me',
      paragraphs: [
        "I'm a Full Stack Developer and Technical Functional Analyst specialising in systems integration and process automation, with a Higher Technician degree in Web Application Development. I have been building and maintaining websites with technical SEO and analytics for years, and since 2022 I have worked on projects in the education and healthcare sectors: platform integration through APIs, process and data automation, Microsoft 365 administration, CRM, ERP and ticketing system rollouts, application support and internal application development with Next.js and Supabase.",
        "My goal is for systems to share the same data, for manual tasks to become automated processes, and for incidents to be solved at their root so they don't happen again.",
        'Before focusing on technology I worked in teaching and as a training coordinator: I was the link with STEM-sector companies for their employees’ training, identified their training needs and drew up their annual plans, designed e-learning courses and learning paths with eXeLearning, SCORM and H5P, administered Moodle, produced participation and completion KPIs and tracked students with HubSpot. I also handled administrative duties: accounting, issuing quotes and invoices in Holded, payroll, contracts, time tracking, cost reduction and designing sales funnels and email marketing campaigns in Clientify. This background gives me a deep understanding of the business processes I automate and helps me communicate technical matters clearly to non-technical audiences.'
      ],
      experienceTitle: 'Experience',
      toolsLabel: 'Tools used',
      experience: [
        {
          title: 'Web development, SEO and analytics',
          icon: 'fa-solid fa-globe',
          wide: true,
          items: [
            'Design, build and maintain the website of my personal private music lessons project: a Vue 3 and Vue Router SPA, responsive and accessible, focused on user experience and student acquisition, with an AI assistant built on the Gemini API through Netlify Functions that answers questions, hands off to WhatsApp and measures its funnel in GA4.',
            'Implement server-side authentication with Supabase SSR and Next.js middleware in an internal Next.js 14 and TypeScript application, and unblock its deployment on Vercel.',
            'Develop custom WordPress and WooCommerce features in PHP: an in-house plugin for multi-currency sales, rules in mu-plugins and features with Code Snippets (prices and currency by country, payment methods by product).',
            'Roll out AffiliateWP for the affiliate programme, with custom PHP development.',
            'Maintain the websites of an online school: Spain with WordPress and Elementor Pro, and Latin America with LearnDash.',
            'Apply technical SEO: site structure and internal linking, per-route metadata, Open Graph, JSON-LD structured data (MusicSchool, LocalBusiness and FAQPage), speed and Core Web Vitals.',
            'Implement tracking with GA4, Google Tag Manager, Meta Events and UTMs, with Consent Mode v2 (custom cookie banner, consent denied by default) and virtual page views pushed to the dataLayer from Vue Router.',
            'Measure conversions with business events in GA4 (WhatsApp and phone clicks, form submissions and price views), debugged with GTM Preview and Tag Assistant and documented in a measurement plan.',
            'Build contact and enrolment forms with Netlify Forms, with validation and submission confirmation.'
          ],
          tools: expTools.web
        },
        {
          title: 'Functional analysis and project management',
          icon: 'fa-solid fa-clipboard-list',
          wide: true,
          items: [
            'Gather needs from management and academic teams in meetings and turn them into clear requirements for the technical team and vendors.',
            'Write user stories and acceptance criteria in Jira for each enhancement, take part in backlog refinement and sprint planning and review (Scrum), and answer the development team’s functional questions.',
            'Design and run functional tests in pre-production, validate each delivery before release and follow incidents through to closure.',
            'Define the student assignment reminder system, on the platform and by email (7 days, 3 days and on the day), and adapt the calendar to the company’s brand identity.',
            'Use generative AI (Claude, Gemini) to draft requirements, documentation and test cases.'
          ],
          tools: expTools.analysis
        },
        {
          title: 'Systems and API integration',
          icon: 'fa-solid fa-diagram-project',
          items: [
            'Integrate the store with accounting and invoicing (Holded) and the CRM, using the SKU as a unique key to ensure data traceability.',
            'Automate processes with Zoho and integrate ChatGPT into the Zoho SalesIQ chatbot, written in Deluge, with student lookup in the CRM.',
            'Design and consume REST APIs with authentication, pagination and retries, and connect the store to Moodle via Edwiser Bridge to automate enrolment after purchase.',
            'Develop automated Python extraction of the WhatsApp Business conversation history through the Superchat API, with structured export for analysis.',
            'Roll out the BBVA consumer financing plugin in WooCommerce, with a test environment and end-to-end payment validation, and set up encrypted file exchange with the bank using PGP.',
            'Audit connections and API keys, removing obsolete flows and unused credentials to reduce security risk.'
          ],
          tools: expTools.integration
        },
        {
          title: 'Process and data automation',
          icon: 'fa-solid fa-robot',
          items: [
            'Automate management reports with Python and Excel: twelve-month instalment revenue forecast, weekly sales and missed payments by course, edition and platform (Spain and Latin America), multi-currency, with incremental, resumable logic and formatted Excel output.',
            'Design and maintain multi-store, multi-currency ETL processes with regex-based product classification for category reports.',
            'Automate processes with Zoho Flow and n8n, such as missed-payment email alerts, and maintenance tasks with PowerShell.',
            'Audit the quality of nearly 500 records across a database and Excel, locate 49 integrity issues and generate a validation table with Python (openpyxl) to normalise more than 170 value variants into a single catalogue.'
          ],
          tools: expTools.automation,
          link: { label: 'See the anonymised version on GitHub', url: 'https://github.com/ecanalesn/automation-reports' }
        },
        {
          title: 'Systems administration',
          icon: 'fa-solid fa-server',
          items: [
            'Administer Microsoft 365: Entra ID users and groups, onboarding and offboarding, permissions, app access and licence inventory.',
            'Manage Exchange Online, Teams, SharePoint and OneDrive, defining permissions by access level.',
            'Audit PostgreSQL Row Level Security policies, fix a privilege escalation and implement role-based permissions.',
            'Manage corporate hosting and domains, backups, and production and test environments.'
          ],
          tools: expTools.systems
        },
        {
          title: 'Implementation, support and service',
          icon: 'fa-solid fa-headset',
          items: [
            'Implement ERP systems in clinics and medical centres: requirements gathering, adjustment and configuration for each centre, client meetings, staff training and post-implementation support.',
            'Assess feasibility and roll out Bitrix24 as the corporate CRM.',
            'Implement and configure ticketing systems in Zoho Desk and Freshdesk, with their workflows and classification rules, and manage and resolve tickets in Zoho Desk, Freshdesk and osTicket.',
            'Coordinate level 1 support and produce monthly management reports on response and resolution times.',
            'Analyse the root cause of recurring incidents and fix them for good: failed enrolments, payment errors, undelivered emails and slowness at enrolment peaks, solved with Varnish Cache.',
            'Write technical documentation and procedure manuals and train the team in Moodle, WooCommerce and Zoho.'
          ],
          tools: expTools.support
        }
      ],
      educationTitle: 'Education',
      education: [
        { icon: 'fa-solid fa-laptop-code', title: 'Higher Vocational Diploma in Web Application Development (DAW)', school: 'iLERNA', date: '2025' },
        { icon: 'fa-solid fa-chalkboard-user', title: "Master's Degree in Secondary Education, Vocational Training and Language Teaching", school: 'University of Córdoba', date: '2020' },
        { icon: 'fa-solid fa-music', title: 'Degree in Music, Flamenco Studies', school: 'Conservatorio Superior de Música «Rafael Orozco»', date: '2015' }
      ]
    },
    projects: {
      title: 'Projects',
      intro: 'Live applications you can try out, with source code you can review on GitHub.',
      demo: 'Live demo',
      code: 'Code',
      presentation: 'See overview',
      toolsTitle: 'Backend, databases & automation',
      tools: [
        {
          name: 'Report Automation Toolkit',
          icon: 'fa-brands fa-python',
          description: 'Python scripts that turn WooCommerce exports into formatted Excel reports: weekly sales by category, instalment collections forecast, missed-payment detection and incremental, resumable conversation export, with concurrent API downloads.',
          tags: ['Python', 'pandas', 'openpyxl', 'requests', 'Regex', 'PHP'],
          code: 'https://github.com/ecanalesn/automation-reports'
        },
        {
          name: 'Automation Reports Java',
          icon: 'fa-brands fa-java',
          description: 'Java port of the sales and collections forecast reports: WooCommerce CSV parsing, BigDecimal amounts, currency validation and Excel generation. 56 tests and CI on Linux and Windows.',
          tags: ['Java 21', 'Maven', 'Apache POI', 'OpenCSV', 'JUnit 5', 'GitHub Actions'],
          code: 'https://github.com/ecanalesn/automation-reports-java'
        },
        {
          name: 'SoporteSalud .NET',
          icon: 'fa-solid fa-database',
          wide: true,
          description: 'SoporteSalud rebuilt in C# and ASP.NET Core MVC with the business logic in Oracle: a PL/SQL package with stored procedures to create, start, resolve and reopen tickets, optimistic locking, paginated listings with SYS_REFCURSOR and custom errors that the REST API maps to RFC 9457 responses. Oracle 23ai in Docker with demo data, xUnit tests and CI with GitHub Actions.',
          tags: ['C#', 'ASP.NET Core', '.NET 10', 'Oracle', 'PL/SQL', 'ODP.NET', 'xUnit', 'Docker'],
          code: 'https://github.com/ecanalesn/soportesalud-net'
        }
      ],
      moreTitle: 'More projects',
      featured: [
        { description: 'Class planner for academies, installable on mobile: progress notes with a monthly chart, lesson timer with alerts, payment tracking with cancelled lessons and holidays, and a read-only account for each student or their family, with push notifications 24 h and 1 h before every lesson. Supabase with RLS, offline mode, 82 tests and a demo with no account.' },
        { description: 'Pantry, shopping list and household spending, shared across several phones and usable offline. Barcode scanner, receipt import with OCR and price comparison per kilo or litre. Includes a demo with no account.' },
        { description: 'Website for my private music lessons in Córdoba, with a Gemini-powered AI assistant that answers questions about lessons, prices and availability and, when it detects interest, hands off to WhatsApp. The API key stays in a Netlify Function and prices are read from the same JSON files as the site. Chat funnel measured in GA4, Consent Mode v2 and SEO with prerendered pages.' },
        { description: 'Web GIS with the conservatories, music schools and concert venues of Córdoba in thematic layers, accent-insensitive search, style filter and IGN orthophoto. Functional analysis with 9 user stories and acceptance criteria, plus a documented test plan.' },
        { description: 'Technical incident management for a network of clinics: SLAs by priority, KPI dashboard and monthly report. 63 tests and CI with GitHub Actions.' },
        { description: 'Music learning platform with a course catalogue, enrolments and admin and student roles. REST API with token authentication.' }
      ]
    },
    skills: {
      title: 'Skills',
      groups: [
        { title: 'Frontend', icon: 'fa-solid fa-display', items: skillsEn.frontend },
        { title: 'Backend & APIs', icon: 'fa-solid fa-code', items: skillsEn.backend },
        { title: 'Data & automation', icon: 'fa-solid fa-database', items: skillsEn.data },
        { title: 'CRM, ERP & integrations', icon: 'fa-solid fa-diagram-project', items: skillsEn.integrations },
        { title: 'Service desk & systems', icon: 'fa-solid fa-server', items: skillsEn.systems },
        { title: 'Quality, deployment & web', icon: 'fa-solid fa-gears', items: skillsEn.tools },
        { title: 'Security', icon: 'fa-solid fa-shield-halved', wide: true, items: skillsEn.security },
        { title: 'Professional', icon: 'fa-solid fa-people-group', wide: true, items: ['Functional analysis', 'Requirements gathering', 'User stories', 'Acceptance criteria', 'Functional testing', 'Project management', 'Feasibility studies', 'Tool implementation', 'A/B testing', 'Root cause analysis', 'Team coordination', 'Management reporting', 'Cost reduction', 'Technical documentation', 'User training', 'Process improvement', 'Communication', 'Scrum & Kanban', 'Training plans', 'Instructional design'] }
      ]
    },
    contact: {
      title: 'Contact',
      intro: 'Have a project or a role in mind? Write to me and I will get back to you as soon as possible.',
      location: 'Córdoba, Spain',
      formLabel: 'Contact form',
      name: 'Name',
      email: 'Email',
      phone: 'Phone',
      optional: '(optional)',
      subject: 'Subject',
      message: 'Message',
      send: 'Send message',
      sending: 'Sending…',
      successMessage: 'Thank you! Your message has been sent.',
      errorMessage: 'The message could not be sent. Please try again or email me at estefania.canalesn@gmail.com.',
      phoneInvalid: 'Enter a 9-digit phone number (e.g. 600123456).',
      emailInvalid: 'Enter a valid email address (e.g. user@domain.com).'
    }
  }
}

// Une los datos comunes con los textos del idioma activo
const t = computed(() => {
  const tr = translations[currentLanguage.value]
  return {
    ...tr,
    projects: {
      ...tr.projects,
      featured: featuredBase.map((p, i) => ({ ...p, ...tr.projects.featured[i] })),
      more: moreBase
    }
  }
})

const closeMenu = () => { menuVisible.value = false }

const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value
  try { localStorage.setItem('theme', isDarkMode.value ? 'dark' : 'light') } catch (e) { /* almacenamiento no disponible */ }
}

const toggleLanguage = () => {
  currentLanguage.value = currentLanguage.value === 'es' ? 'en' : 'es'
  document.documentElement.lang = currentLanguage.value
  try { localStorage.setItem('language', currentLanguage.value) } catch (e) { /* almacenamiento no disponible */ }
}

// Formulario: mensajes de validación en el idioma activo
const clearCustomValidity = (event) => event.target.setCustomValidity('')
const onPhoneInvalid = (event) => event.target.setCustomValidity(t.value.contact.phoneInvalid)
const onEmailInvalid = (event) => event.target.setCustomValidity(t.value.contact.emailInvalid)

// Envío a Netlify Forms con fetch, sin salir de la página
const formStatus = ref('idle')

const handleContactSubmit = async (event) => {
  const form = event.target
  formStatus.value = 'sending'
  try {
    const response = await fetch('/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams(new FormData(form)).toString()
    })
    if (!response.ok) throw new Error(`Netlify form submission failed: ${response.status}`)
    formStatus.value = 'success'
    form.reset()
  } catch (error) {
    console.error(error)
    formStatus.value = 'error'
  }
}

onMounted(() => {
  // Preferencias guardadas: tema oscuro y español por defecto
  try {
    const savedTheme = localStorage.getItem('theme')
    const savedLanguage = localStorage.getItem('language')
    isDarkMode.value = savedTheme ? savedTheme === 'dark' : true
    currentLanguage.value = savedLanguage === 'en' ? 'en' : 'es'
  } catch (e) { /* almacenamiento no disponible */ }
  document.documentElement.lang = currentLanguage.value

  // Animaciones de entrada (desactivadas si el sistema pide reducir el movimiento)
  if (window.AOS) {
    window.AOS.init({
      duration: 700,
      easing: 'ease-out-cubic',
      once: true,
      offset: 60,
      disable: () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
    })
  }
})
</script>
