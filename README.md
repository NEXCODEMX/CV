# Ragknos Demian — Portfolio CV

> Arquitectura de referencia para vibecoding, mantenimiento con IA y evolución del proyecto.

---

## Indice

1. [Vision del Proyecto](#vision)
2. [Estructura de Archivos](#estructura)
3. [Arquitectura React (Actual)](#arquitectura-react)
4. [Diseno y Tokens de Diseno](#diseno)
5. [Secciones del CV — Guia de Modificacion](#secciones)
6. [Datos Modificables (DATA layer)](#datos)
7. [Animaciones y Motion](#animaciones)
8. [Migracion a Vite + React (Siguiente Paso)](#migracion)
9. [Stack de Produccion Recomendado](#stack-produccion)
10. [Despliegue en Vercel](#deploy)
11. [Guia para IA / Vibecoding](#vibecoding)

---

## Vision del Proyecto {#vision}

El CV es una **experiencia de producto digital** que demuestra en si mismo las capacidades del autor:

- **Data Eng**: GitHub stats en tiempo real, integracion de APIs externas
- **Full-Stack**: Arquitectura React con hooks personalizados, scroll-driven animations
- **UX/UI 2026**: Cursor personalizado, parallax, microinteracciones, glassmorphism
- **Arte**: Identidad visual coherente con paleta Navy Executive + tipografia serif/sans refinada

El archivo principal `cv-react.html` es un **single-file React app** que corre directamente en el browser sin necesidad de build step, usando React 18 via CDN y Babel Standalone para JSX. Esto permite:

- Cero dependencias de instalacion para ver resultados
- Compatibilidad total con la estructura de carpetas existente (`Logos/`, `Certificados/`, `pdfs/`, `images/`)
- Facil migracion a Vite + React en el futuro

---

## Estructura de Archivos {#estructura}

```
CV/
├── cv-react.html          # ARCHIVO PRINCIPAL — App React completa (este archivo)
├── index.html             # Version legacy (mantener como backup)
├── README.md              # Este archivo
│
├── css/                   # Estilos legacy (no usados en cv-react.html)
│   ├── animate.min.css
│   ├── bootstrap.min.css
│   ├── font-awesome.min.css
│   ├── jquery.fullPage.css
│   └── style.css
│
├── fonts/                 # Fuentes locales FontAwesome + Glyphicons
│   ├── fontawesome-webfont.*
│   └── glyphicons-halflings-regular.*
│
├── images/                # Imagenes del hero, proyectos, arquitectura Azure
│   ├── home-bg.jpg
│   ├── normal.jpg         # Foto principal del hero
│   ├── hover.jpg          # Foto hover effect del hero
│   ├── project-youtube.jpg
│   ├── project-cuceimart.jpg
│   ├── project-spotify.jpg
│   └── ArquitecturaTemplate-Architecture PR.drawio.png
│
├── Logos/                 # Logos de herramientas y plataformas
│   ├── Adobe_logo.png
│   ├── AdobeAfterEffects.png
│   ├── AdobeAuditionLogo.png
│   ├── AdobellustratorLogo.png
│   ├── AdobeLigthRoomLogo.png
│   ├── AdobePhotoshopLogo.png
│   ├── AdobePremiereLogo.png
│   ├── BandLab_logo.svg.png
│   ├── BlenderLogo.png
│   ├── CanvaLogo.jpg
│   ├── CapcutLogo.webp
│   ├── DavinciResolveLogo.webp
│   ├── Databricks_Logo.png
│   ├── DeltaLake.png
│   ├── ExcelLogo.png
│   ├── FLSTUDIOLogo.png
│   ├── FramerLogo.webp
│   ├── Microsoft Azure Logo.png
│   ├── MicrosoftLogo.jpg
│   ├── PlatziLogo.png
│   ├── PowerBiLogo.png
│   ├── PowerPointLogo.jpg
│   ├── REAPERLogo.jpg
│   ├── Udemy_logo.svg.png
│   └── WordLogo.png
│
├── Certificados/          # Imagenes JPG de diplomas (nombre: diploma-*_page-0001.jpg)
│   ├── diploma-analisis-datos-python_page-0001.jpg
│   ├── diploma-azure-az900_page-0001.jpg
│   └── ... (ver lista completa en la seccion Certificaciones)
│
├── pdfs/                  # PDFs originales de diplomas
│   ├── diploma-analisis-datos-python.pdf
│   └── ...
│
└── js/                    # Scripts legacy (no usados en cv-react.html)
    ├── bootstrap.min.js
    ├── custom.js
    ├── jquery.fullPage.js
    ├── jquery.js
    ├── jquery.simple-text-rotator.js
    ├── smoothscroll.js
    └── wow.min.js
```

---

## Arquitectura React (Actual) {#arquitectura-react}

`cv-react.html` contiene todo en un unico archivo con esta estructura interna:

```
cv-react.html
├── <head>
│   ├── Google Fonts: Playfair Display + Source Sans 3 + JetBrains Mono
│   ├── Font Awesome 6 (CDN)
│   ├── React 18 + ReactDOM (CDN)
│   ├── Babel Standalone (JSX transpilation)
│   └── <style> — Design System completo con CSS Custom Properties
│
└── <body>
    ├── <div id="root"> — Mount point React
    └── <script type="text/babel">
        │
        ├── DATA LAYER
        │   ├── NAV_ITEMS[]         — Configuracion del menu de navegacion
        │   ├── ROLES[]             — Frases del typewriter en el hero
        │   ├── SKILLS_DATA{}       — Skills por categoria (tabs)
        │   ├── SKILLS_BARS[]       — Barras de progreso con porcentajes
        │   ├── EXPERIENCE[]        — Historial laboral
        │   ├── PROJECTS[]          — Tarjetas de proyectos
        │   ├── CERTS[]             — Certificaciones con imagen y PDF
        │   └── CONTACTS[]          — Links de contacto y redes sociales
        │
        ├── CUSTOM HOOKS
        │   ├── useScrollReveal()   — IntersectionObserver para fade-in
        │   ├── useTypewriter()     — Efecto typewriter con borrado
        │   └── useActiveSection()  — Detecta seccion activa para navbar
        │
        └── COMPONENTS
            ├── Cursor              — Cursor personalizado con hover effect
            ├── Navbar              — Barra de navegacion fija con mobile menu
            ├── RevealWrapper       — HOC para scroll animations
            ├── HeroSection         — Hero con typewriter, moving band, CTAs
            ├── AboutSection        — Perfil con stats y cards
            ├── SkillsSection       — Tabs + skill icons + progress bars
            ├── ExperienceSection   — Timeline de experiencia laboral
            ├── ProjectsSection     — Grid de proyectos con cards animadas
            ├── CertificationsSection — Galeria filtrable de certificados
            ├── GithubSection       — GitHub stats via API de readme-stats
            ├── ContactSection      — Links de contacto + social + Platzi
            └── Footer
```

---

## Diseno y Tokens de Diseno {#diseno}

### Paleta Navy Executive (2026)

| Variable CSS         | Valor        | Uso                                      |
|----------------------|--------------|------------------------------------------|
| `--navy`             | `#1B263B`    | Fondos de cards oscuros, bordes          |
| `--navy-mid`         | `#415A77`    | Texto secundario oscuro                  |
| `--slate`            | `#778DA9`    | Iconos, texto terciario                  |
| `--accent`           | `#D43F52`    | CTA, highlights, acentos                 |
| `--accent-soft`      | `#E8758A`    | Hover de accent                          |
| `--gold`             | `#C9A96E`    | Detalles premium (cursor hover, etc.)    |
| `--bg`               | `#0A0D13`    | Fondo principal                          |
| `--bg-card`          | `#111827`    | Fondo de cards                           |
| `--bg-glass`         | `rgba(...)` | Glassmorphism                            |
| `--text-hi`          | `#F0F4F8`    | Titulos y texto prominente               |
| `--text-mid`         | `#A8BCCF`    | Cuerpo de texto                          |
| `--text-lo`          | `#5C7089`    | Texto secundario / labels                |

Para **cambiar la paleta de colores completa**, edita SOLO las variables CSS en `:root {}`. Todo el sitio las hereda automaticamente.

### Tipografia

| Rol        | Fuente           | Uso                                |
|------------|------------------|------------------------------------|
| Titulos    | Playfair Display | `h1`, `h2`, `.section-title`      |
| Cuerpo     | Source Sans 3    | Texto general, nav, botones        |
| Codigo/Mono| JetBrains Mono   | Labels, fechas, porcentajes        |

Para cambiar fuentes: actualiza el `<link>` de Google Fonts en `<head>` y las variables `--font-serif`, `--font-sans`, `--font-mono` en `:root`.

---

## Secciones del CV — Guia de Modificacion {#secciones}

### Hero Section (`HeroSection`)

**Que modifica el comportamiento:**
- `ROLES[]` — Lista de frases del typewriter
- El h1 con el nombre — editar directamente en el JSX
- Los botones CTA — editar href y texto en `hero-ctas`

**Para agregar foto de perfil:**
```jsx
// Dentro de HeroSection, despues de hero-content, agregar:
<div style={{
  width: '160px', height: '160px',
  borderRadius: '50%',
  border: '3px solid var(--accent)',
  overflow: 'hidden',
  margin: '0 auto 2rem'
}}>
  <img src="images/normal.jpg" style={{ width: '100%', height: '100%', objectFit: 'cover' }} />
</div>
```

---

### About Section (`AboutSection`)

- Editar los tres parrafos de `about-text` con el texto del perfil
- Modificar los 4 `stat-card` con tus estadisticas actuales
- Los 4 `about-card` representan tus 4 pilares profesionales — editar titulo y texto

---

### Skills Section (`SkillsSection`)

Las tabs y sus items se controlan 100% desde `SKILLS_DATA`:

```js
const SKILLS_DATA = {
  'Data Engineering': [
    { name: 'Azure', icon: 'fa-brands fa-microsoft', color: '#0078D4' },  // con Font Awesome
    { name: 'Databricks', img: 'Logos/Databricks_Logo.png' },              // con imagen local
  ],
  // Agregar nueva categoria:
  'Nueva Categoria': [
    { name: 'Tool Name', icon: 'fa-solid fa-code', color: '#fff' },
  ],
};
```

Para agregar un skill: push al array correspondiente con `{ name, icon, color }` o `{ name, img }`.

---

### Experience Section (`ExperienceSection`)

Datos desde `EXPERIENCE[]`:

```js
{
  role: 'Titulo del Puesto',
  company: 'Empresa',
  period: 'Mes Ano — Mes Ano',
  bullets: [
    'Responsabilidad o logro 1.',
    'Responsabilidad o logro 2.',
  ],
  tags: ['Tag1', 'Tag2'],
}
```

---

### Projects Section (`ProjectsSection`)

Datos desde `PROJECTS[]`:

```js
{
  title: 'Nombre del Proyecto',
  role: 'Rol | Descripcion corta',
  desc: 'Descripcion del proyecto.',
  url: 'https://...',
  icon: 'fa-solid fa-code',    // Font Awesome icon class
  color1: '#0A0D13',           // Color inicio gradiente
  color2: '#D43F52',           // Color fin gradiente (define el acento visual)
  badge: 'Activo',
  badgeColor: '#22c55e',
}
```

---

### Certifications Section (`CertificationsSection`)

Datos desde `CERTS[]`:

```js
{
  name: 'Nombre del Certificado',
  platform: 'Plataforma',
  img: 'Certificados/nombre-imagen.jpg',  // ruta relativa
  pdf: 'pdfs/nombre-diploma.pdf',         // ruta al PDF
  cat: 'Data',  // 'Data' | 'Cloud' | 'Dev' | 'Gestion'
}
```

Para agregar una categoria nueva al filtro, agrega el string al array `cats` en `CertificationsSection`.

---

### GitHub Section (`GithubSection`)

Cambia los usernames en el array dentro del componente:

```js
{ title: 'Mi Perfil', user: 'TuUsernameGitHub' },
{ title: 'Mi Organizacion', user: 'TuOrgGitHub' },
```

La API `github-readme-stats.vercel.app` genera las imagenes dinamicamente.

---

### Contact Section (`ContactSection`)

Datos desde `CONTACTS[]`:

```js
{ icon: 'fa-brands fa-linkedin', label: 'LinkedIn', sub: 'Texto descriptivo', url: 'https://...' }
```

Los botones sociales en `.contact-social` se configuran en el array inline dentro del componente.

---

## Datos Modificables (DATA Layer) {#datos}

Todos los datos del CV estan definidos como constantes JavaScript **al inicio del `<script type="text/babel">`**, antes de los componentes. Este patron permite:

1. Modificar el CV **sin tocar logica ni estilos**
2. Que una IA modifique solo la seccion de datos para actualizar contenido
3. Facil migracion a un CMS o JSON externo

**Jerarquia de archivos para modificacion:**

```
Para cambiar CONTENIDO:  editar constantes DATA en <script>
Para cambiar ESTILOS:    editar :root{} o clases CSS en <style>
Para cambiar ESTRUCTURA: editar componentes JSX en <script>
Para cambiar FUENTES:    editar <link> en <head> + --font-* en :root
```

---

## Animaciones y Motion {#animaciones}

### Sistema de Animaciones Implementado

| Animacion            | Implementacion                       | Donde aplica                        |
|----------------------|--------------------------------------|-------------------------------------|
| Scroll Reveal        | IntersectionObserver + CSS           | Todas las secciones                 |
| Typewriter           | Hook personalizado con state         | Hero roles                          |
| Progress Bars        | CSS transition width en visible      | Skills section                      |
| Hover magnético      | mousemove event en botones           | Todos los `.btn`                    |
| Moving Band          | CSS animation `bandScroll`           | Hero background texto               |
| Cursor personalizado | mousemove event global               | Todo el sitio                       |
| Glassmorphism        | `backdrop-filter: blur()`            | Navbar, skill items, contact links  |
| Timeline hover       | CSS transform translateX             | Experience items                    |

### Parametros de Easing (no cambiar sin razon)

```css
--ease-out:    cubic-bezier(0.16, 1, 0.3, 1);   /* entradas premium */
--ease-in-out: cubic-bezier(0.45, 0, 0.55, 1);  /* transiciones simetricas */
```

Duraciones: entre **200ms** (micro) y **900ms** (reveal principal). Nunca superar 1s para elementos UI.

### Accesibilidad de Movimiento

Incluido `@media (prefers-reduced-motion: reduce)` que desactiva todas las animaciones para usuarios sensibles al movimiento.

---

## Migracion a Vite + React (Siguiente Paso) {#migracion}

Cuando quieras una arquitectura de produccion completa con hot-reload, TypeScript y optimizacion de bundles:

### Estructura recomendada con Astro (mejor opcion 2026)

```
cv-astro/
├── astro.config.mjs
├── package.json
├── public/
│   ├── Logos/
│   ├── Certificados/
│   ├── pdfs/
│   └── images/
└── src/
    ├── components/
    │   ├── Navbar.tsx
    │   ├── Hero.tsx
    │   ├── About.tsx
    │   ├── Skills.tsx
    │   ├── Experience.tsx
    │   ├── Projects.tsx
    │   ├── Certifications.tsx
    │   ├── Github.tsx
    │   └── Contact.tsx
    ├── data/
    │   ├── skills.ts         # SKILLS_DATA separado
    │   ├── experience.ts     # EXPERIENCE separado
    │   ├── projects.ts       # PROJECTS separado
    │   └── certifications.ts # CERTS separado
    ├── hooks/
    │   ├── useScrollReveal.ts
    │   ├── useTypewriter.ts
    │   └── useActiveSection.ts
    ├── layouts/
    │   └── BaseLayout.astro
    ├── pages/
    │   └── index.astro
    └── styles/
        ├── global.css        # Design tokens
        └── animations.css    # Keyframes
```

### Comandos de migracion

```bash
# Crear proyecto Astro
npm create astro@latest cv-astro

# Agregar React
npx astro add react

# Agregar Tailwind (opcional)
npx astro add tailwind

# Mover assets
cp -r CV/Logos cv-astro/public/
cp -r CV/Certificados cv-astro/public/
cp -r CV/images cv-astro/public/

# Separar los datos en archivos .ts y los componentes en .tsx
# Copiar los hooks (useScrollReveal, useTypewriter, useActiveSection) como archivos separados
```

### Librerias a agregar en migracion

```json
{
  "dependencies": {
    "gsap": "^3.12",
    "@gsap/react": "^2.1",
    "lenis": "^1.1",
    "framer-motion": "^11"
  }
}
```

---

## Stack de Produccion Recomendado {#stack-produccion}

| Capa             | Actual (Single-File)      | Produccion (Astro)              |
|------------------|---------------------------|----------------------------------|
| Framework        | React 18 CDN + Babel      | Astro 5 + React Islands          |
| Estilos          | CSS puro en `<style>`     | Tailwind CSS + CSS Modules       |
| Animaciones      | CSS + IntersectionObserver| GSAP + ScrollTrigger + Lenis     |
| Fonts            | Google Fonts CDN          | Self-hosted via `fontsource`     |
| Iconos           | Font Awesome 6 CDN        | Font Awesome 6 CDN o `lucide`    |
| CMS              | Constantes JS             | Sanity.io o Contentlayer         |
| Deploy           | Cualquier hosting statico  | Vercel con CI/CD                 |
| Analytics        | —                         | Vercel Analytics                 |

---

## Despliegue en Vercel {#deploy}

### Metodo 1: Single-File (actual)

1. Sube la carpeta CV completa a un repositorio en GitHub
2. Conecta el repo en vercel.com
3. Framework preset: `Other` (static)
4. Root directory: `/` (raiz del repo)
5. Output: el archivo principal es `cv-react.html` — renombrar a `index.html` para que Vercel lo sirva como raiz

### Metodo 2: Con Astro (recomendado)

```bash
# En el proyecto Astro
npm run build

# Vercel detecta Astro automaticamente
vercel --prod
```

### Variables de entorno (si agregas CMS en el futuro)

```env
SANITY_PROJECT_ID=xxxx
SANITY_DATASET=production
GITHUB_TOKEN=xxxx
```

---

## Guia para IA / Vibecoding {#vibecoding}

Esta seccion es un manual de instrucciones para que una IA pueda modificar el CV correctamente.

### Reglas de modificacion

1. **NUNCA** borrar variables CSS en `:root{}` sin reemplazarlas
2. **SIEMPRE** editar datos en las constantes (`NAV_ITEMS`, `SKILLS_DATA`, etc.) antes de tocar JSX
3. **NO** agregar librerias externas sin verificar compatibilidad con CDN de Babel Standalone
4. Para cambiar colores: SOLO editar valores en `:root {}`
5. Para cambiar fuentes: editar el `<link>` en head Y las variables `--font-*` en `:root`

### Prompts de referencia para IA

**Agregar un nuevo proyecto:**
```
Agrega al array PROJECTS[] en cv-react.html un nuevo objeto con:
title: "Nombre", role: "Rol", desc: "Descripcion", url: "https://...",
icon: "fa-solid fa-code", color1: "#0A0D13", color2: "#COLOR_ACENTO",
badge: "Label", badgeColor: "#COLOR"
```

**Cambiar paleta de colores:**
```
En cv-react.html, dentro del bloque <style>, en :root{},
cambia los valores de --accent, --accent-soft a los nuevos colores.
El resto del sitio se actualizara automaticamente.
```

**Agregar certificacion:**
```
En el array CERTS[], agrega:
{ name: "Nombre", platform: "Plataforma", img: "Certificados/archivo.jpg",
  pdf: "pdfs/archivo.pdf", cat: "Data" }
Categorias validas: 'Data', 'Cloud', 'Dev', 'Gestion'
```

**Agregar habilidad:**
```
En SKILLS_DATA['Categoria'], agrega:
{ name: "Nombre", icon: "fa-brands fa-icon-name", color: "#HEX" }
o con imagen local:
{ name: "Nombre", img: "Logos/archivo.png" }
```

**Cambiar experiencia laboral:**
```
En EXPERIENCE[], cada objeto tiene: role, company, period, bullets[], tags[].
Edita el objeto correspondiente o agrega uno nuevo al inicio del array
para que aparezca primero en la timeline.
```

### Componentes criticos — no modificar sin entender

- `useScrollReveal()` — depende de IntersectionObserver API
- `Cursor` — usa `document.querySelector` directo, sensible a timing de render
- `ProgressBar` — el width animado depende del estado `visible` del hook

---

*Ultimo update: 2026 · Ragknos Demian Fernandez Agraz Rodriguez · Guadalajara, Mexico*
