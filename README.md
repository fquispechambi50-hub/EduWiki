# Centro de Ayuda y Recursos Educativos (EduWiki)

Una plataforma web estática, limpia, moderna y completamente modular para recopilar, organizar y compartir apuntes de cursos, materias y guías públicas de estudio.

---

## Características Principales

- **Arquitectura Zero-Build:** Creada con HTML5 semántico, CSS3 moderno (Variables CSS) y JavaScript vainilla modular. No requiere Node.js, npm ni configuraciones complejas de compilación.
- **Modo Claro / Modo Oscuro:** Selector integrado con persistencia en `localStorage` y detección automática de preferencia del sistema operativo.
- **Navegación Modular y Escalable:** El menú lateral (sidebar) y las tarjetas del portal de inicio se alimentan desde un archivo de configuración central (`js/nav-data.js`). ¡Agregar un curso nuevo toma menos de un minuto!
- **Buscador Rápido Integrado:** Filtro en tiempo real por título de tema o etiquetas temáticas en la barra lateral.
- **Tabla de Contenidos Flotante ("En esta página"):** Indexa automáticamente los encabezados `<h2>` y `<h3>` de la lección y resalta la posición actual mientras el usuario hace scroll.
- **Bloques de Código con Botón de Copiado:** Formato oscuro moderno con etiqueta de lenguaje y copiado al portapapeles con confirmación visual.
- **Cajas de Notas Destacadas (Callouts):** Componentes visuales para consejos (*Tips*), avisos importantes (*Warnings*), conceptos clave (*Info*) y alertas.
- **Soporte Multimedia Optimizado:**
  - Contenedor responsivo con relación de aspecto 16:9 para videos incrustados de YouTube.
  - Contenedor de figuras para imágenes e infografías en alta resolución con pie de foto.
- **100% Responsivo:** Menú lateral deslizable tipo *drawer* en pantallas táctiles y dispositivos móviles.

---

## Estructura del Proyecto

```text
Web/
├── index.html                           # Portal de inicio (Hero, buscador, tarjetas de cursos)
├── README.md                            # Guía de uso y despliegue
├── css/
│   ├── variables.css                    # Variables de diseño (colores, sombras, tipografía, temas)
│   ├── styles.css                       # Layout general, cabecera, sidebar, tarjetas y responsive
│   └── content.css                      # Estilos de lectura (callouts, código, videos, imágenes, TOC)
├── js/
│   ├── nav-data.js                      # Configuración central de materias, cursos y temas
│   ├── theme.js                         # Alternador de tema claro/oscuro y persistencia
│   ├── sidebar.js                       # Generador dinámico del menú lateral y buscador
│   ├── bg.js                            # Fondo animado de figuras tecnológicas (canvas)
│   ├── toc.js                           # Generador automático de "En esta página"
│   └── main.js                          # Copiado de código, utilidades y tarjetas de inicio
├── courses/
│   └── web-dev/                         # Carpeta de ejemplo por materia/curso
│       ├── html-css-fundamentos.html    # Lección de ejemplo completa con video, infografía y código
│       └── plantilla-tema.html          # Plantilla base lista para duplicar
└── assets/
    └── images/
        └── infografia-ejemplo.svg       # Infografía vectorial de demostración
```

---

## Cómo Usar y Expandir la Plataforma

### 1. ¿Cómo crear un nuevo tema o apunte?
1. Dirígete a la carpeta de la materia (por ejemplo `courses/web-dev/`) o crea una nueva subcarpeta si es otra materia (por ejemplo `courses/algoritmos/`).
2. Duplica el archivo `plantilla-tema.html` y renómbralo (por ejemplo: `mi-nuevo-tema.html`).
3. Abre el archivo y edita los títulos y el contenido.
4. Vincula el nuevo archivo en `js/nav-data.js` para que aparezca automáticamente en la barra lateral de todas las páginas:

```javascript
// En js/nav-data.js:
{
  title: "Mi Nuevo Tema",
  path: "courses/algoritmos/mi-nuevo-tema.html",
  badge: "Nuevo",
  readingTime: "7 min",
  tags: ["Lógica", "Apuntes"]
}
```

### 2. ¿Cómo agregar un nuevo curso o materia completa?
En `js/nav-data.js`, añade un nuevo objeto al arreglo `COURSES_DATA`:

```javascript
{
  id: "mi-nuevo-curso",
  title: "Nombre del Curso",
  icon: "",
  description: "Breve descripción de los temas que se cubren en este curso.",
  topics: [
    // Agrega aquí los temas pertenecientes a este curso
  ]
}
```

¡Listo! La nueva materia aparecerá tanto en la página principal como en el menú lateral.

---

## Componentes de Contenido Disponibles

### Cajas Destacadas (Callouts)
```html
<!-- Consejo / Tip -->
<div class="callout callout-tip">
  <div class="callout-body">
    <div class="callout-title">Tip de Estudio</div>
    <p>Usa la propiedad flexbox para centrar elementos rápidamente.</p>
  </div>
</div>

<!-- Advertencia / Warning -->
<div class="callout callout-warning">
  <div class="callout-body">
    <div class="callout-title">Atención</div>
    <p>No olvides cerrar siempre tus etiquetas.</p>
  </div>
</div>

<!-- Informativo -->
<div class="callout callout-info">
  <div class="callout-body">
    <div class="callout-title">Dato Curioso</div>
    <p>El estándar HTML5 fue publicado oficialmente en 2014.</p>
  </div>
</div>
```

### Bloques de Código
Simplemente escribe tu bloque `<pre><code class="language-xyz">...</code></pre>`. El script `main.js` le agregará la barra superior con el botón de "Copiar" automáticamente:

```html
<pre><code class="language-javascript">const mensaje = "¡Aprender es genial!";
console.log(mensaje);</code></pre>
```

### Banner Interactivo con Enlace Directo a YouTube (Recomendado)
Abre el video directamente en la web de YouTube en una pestaña nueva, mostrando el logo oficial, título, descripción y URL visible:

```html
<div class="youtube-banner-card">
  <div class="youtube-banner-left">
    <div class="youtube-icon-box">
      <svg width="28" height="20" viewBox="0 0 28 20" fill="none">
        <rect width="28" height="20" rx="6" fill="#FF0000"/>
        <polygon points="11,5 19,10 11,15" fill="#FFFFFF"/>
      </svg>
    </div>
    <div class="youtube-banner-content">
      <div class="youtube-banner-tag">YouTube &bull; Video Formativo</div>
      <h3 class="youtube-banner-title">Título de la Sesión o Video</h3>
      <p class="youtube-banner-desc">Breve descripción del contenido que se verá en el video.</p>
      <div class="youtube-url-box">
        <span>https://youtu.be/TU_ENLACE</span>
      </div>
    </div>
  </div>
  <div class="youtube-banner-right">
    <a href="https://youtu.be/TU_ENLACE" target="_blank" rel="noopener noreferrer" class="btn-youtube">
      <span>Abrir video en YouTube</span>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="7" y1="17" x2="17" y2="7"></line>
        <polyline points="7 7 17 7 17 17"></polyline>
      </svg>
    </a>
  </div>
</div>
```

### Reproductor Incrustado Tradicional (Iframe 16:9)
Solo reemplaza el ID del video dentro de la etiqueta `iframe`:

```html
<div class="video-wrapper">
  <iframe 
    src="https://www.youtube.com/embed/TU_ID_DE_VIDEO" 
    title="Título del video" 
    allowfullscreen>
  </iframe>
</div>
```

### Imágenes e Infografías
Guarda tu archivo en `assets/images/` y usa el contenedor estilizado:

```html
<div class="figure-container">
  <div class="figure-image-card">
    <img src="../../assets/images/mi-imagen.png" alt="Descripción">
  </div>
  <p class="figure-caption">Figura 1: Explicación del diagrama.</p>
</div>
```

---

## Asistente Virtual con IA (EduBot) y Seguridad de la Clave de API

La plataforma incluye un widget de tutor virtual con Inteligencia Artificial (`EduBot`) capaz de responder dudas de los estudiantes sobre los 5 módulos de estudio.

### 🔒 ¿Cómo se mantiene segura tu clave de API al subir el proyecto a GitHub?

Para evitar exponer tu clave de OpenAI en repositorios públicos, el proyecto cuenta con un sistema de doble protección:

1. **Archivo de configuración local (`.gitignore`):**
   - El archivo `js/ai-config.local.js` contiene tu clave real para tus pruebas locales.
   - El archivo `.gitignore` **bloquea e ignora** automáticamente cualquier archivo `*.local.js` y `*.env`. Cuando hagas `git push`, **este archivo nunca se subirá a GitHub**.
   - Se incluye un archivo de plantilla pública seguro: `js/ai-config.example.js` (con la clave vacía) para que otros colaboradores sepan cómo estructurarlo.

2. **Almacenamiento privado en el navegador (`localStorage`):**
   - Cualquier usuario o estudiante puede hacer clic en el botón **⚙️ (Ajustes)** en la cabecera del chat y guardar su propia clave de API.
   - Dicha clave se guarda **únicamente en su navegador personal** y jamás se almacena en el código fuente ni se transmite a terceros.

---

## Cómo Probar Localmente

Puedes abrir la web de dos formas:
1. **Doble Clic directo:** Abre el archivo `index.html` con cualquier navegador (Chrome, Edge, Firefox, Safari).
2. **Con un servidor local ligero (Opcional):**
   - Con VS Code: Clic derecho en `index.html` > *Open with Live Server*.
   - Con Python: Ejecuta `python -m http.server 8000` en la terminal y abre `http://localhost:8000`.

---

## Despliegue Gratuito en la Nube

### Opción A: GitHub Pages (Recomendado)
1. Crea un nuevo repositorio en [GitHub](https://github.com).
2. Sube todos los archivos de esta carpeta a la rama principal (`main`).
3. En GitHub, ve a **Settings** > **Pages**.
4. En **Build and deployment > Branch**, selecciona `main` y la carpeta `/ (root)`. Haz clic en **Save**.
5. ¡En 1 minuto tu sitio estará público con dirección `https://tu-usuario.github.io/tu-repo/`!

### Opción B: Vercel
1. Ingresa a [Vercel](https://vercel.com).
2. Conecta tu repositorio de GitHub o arrastra la carpeta del proyecto directamente a la interfaz de Vercel.
3. Presiona **Deploy**. Tu sitio se publicará al instante con certificado SSL y CDN global.

## Palabras flotantes de la portada

El fondo del inicio muestra palabras al azar tomadas de los módulos. Cada una es un enlace a la sección del módulo con el que más se relaciona.

- Las palabras están en `js/keywords.js`. Para agregar una, escribe `{ w: 'palabra', m: 3, a: 'id-de-la-seccion' }`: `m` es el módulo (1 a 5) y `a` el `id` del título (`<h2 id="...">`) donde se explica. Si `a` va vacío, abre el inicio de la lección.
- El comportamiento (cuántas aparecen, cuánto duran, cómo se colocan) está en `js/keyword-field.js`; el estilo, al final de `css/styles.css`.
- Con "reducir movimiento" activado en el sistema, se muestran fijas y sin deriva.

## Cuestionarios por módulo

Cada módulo termina con una sección "Pon a prueba lo aprendido" (`<section class="quiz" data-module="N">`).
- Las preguntas están en `js/quiz-data.js` (la primera opción de cada pregunta es la correcta; se mezclan en cada intento).
- `js/quiz.js` dibuja el formulario, califica, muestra aciertos/errores, retroalimentación por pregunta, enlaces para repasar y el botón "Intentar de nuevo" (intentos ilimitados). Guarda la mejor nota en el navegador.
- Para editar preguntas, modifica solo `js/quiz-data.js`.
