# Nova AI Studio 🤖

Sitio web institucional para una empresa **ficticia** de soluciones de inteligencia artificial y automatización de procesos. Proyecto final del curso de Desarrollo Web en Coderhouse.

🔗 **Sitio en vivo:** [agregar link de Vercel]
💻 **Repositorio:** [agregar link de GitHub]

<!-- Agregar una captura del sitio: ![Vista previa](./assets/img/preview.png) -->

---

## Sobre el proyecto

Nova AI Studio presenta los servicios, las soluciones por industria y la propuesta de valor de la marca en una experiencia clara, moderna y adaptable a distintos dispositivos.

El proyecto recorre el proceso completo: **identidad visual → sistema de diseño → wireframes → desarrollo → despliegue**. La idea fue diseñar pensando en cómo se construye, y traducir decisiones de diseño a código ordenado y reutilizable.

## Páginas

| Página | Descripción |
|---|---|
| Inicio | Propuesta de valor, servicios destacados, beneficios y proceso de trabajo |
| Servicios | Los 5 servicios principales |
| Soluciones | Casos de uso por industria y beneficios |
| Nosotros | Historia, misión y valores, equipo |
| Contacto | Formulario, datos de contacto y preguntas frecuentes |

## Tecnologías

- HTML5
- CSS3 con **SASS/SCSS**
- **Bootstrap 5.3** (grilla y utilidades en la página de inicio)
- JavaScript vanilla (menú responsive)
- Tipografía Inter e íconos Material Symbols (Google Fonts)
- Git y GitHub
- Vercel (despliegue)

## Sistema de diseño

Los tokens están definidos como variables en `scss/abstract/_variables.scss`.

**Colores**

| Token | Valor | Uso |
|---|---|---|
| `$primary` | `#2A49DF` | Acciones y acentos |
| `$primary-dark` | `#08112B` | Header, hero y footer |
| `$primary-light` | `#4965F9` | Hover y detalles |
| `$background` | `#FAF8FF` | Fondo general |
| `$surface` | `#FFFFFF` | Tarjetas |
| `$text-color` | `#131B2E` | Texto principal |
| `$text-secondary` | `#444655` | Texto secundario |
| `$outline-variant` | `#C5C5D8` | Bordes sutiles |
| `$secondary-container` | `#D4DBFF` | Fondo de íconos |

**Tipografía:** Inter (pesos 400 a 800)
**Radios:** 8, 16 y 24 px, y pill
**Espaciado:** escala de 4 a 64 px

## Arquitectura de estilos

Los estilos están organizados en parciales SCSS, con variables, mixins y anidado, y una nomenclatura inspirada en BEM:

```
scss/
├── abstract/    # variables, mixins, extend
├── base/        # reset, global, tipografía
├── components/  # botones, navbar, footer
├── layout/      # hero, beneficios, CTA
├── pages/       # inicio, servicios, soluciones, nosotros, contacto
└── styles.scss  # archivo principal
```

## Estructura del proyecto

```
Nova_AI_Studio/
├── index.html
├── pages/
│   ├── services.html
│   ├── solutions.html
│   ├── about.html
│   └── contact.html
├── css/        # CSS compilado
├── scss/       # código fuente de estilos
├── js/         # menú responsive
├── assets/
│   └── img/
└── README.md
```

## Cómo correrlo localmente

```bash
git clone [link del repositorio]
cd [carpeta del proyecto]

# Compilar SASS (requiere Sass instalado: npm install -g sass)
sass --watch scss/styles.scss css/styles.css
```

Después abrí `index.html` en el navegador, o con la extensión Live Server de VS Code.

## Responsive

El sitio se adapta a desktop, tablet y mobile. Los breakpoints principales están en 576, 767 y 991 px. En pantallas chicas la navegación pasa a un menú hamburguesa.

## Qué aprendí

- Traducir un sistema de diseño a variables y componentes reutilizables.
- Estructurar estilos escalables con SASS.
- Evaluar la viabilidad de una decisión de diseño al implementarla.
- Comunicarme con más criterio con equipos de desarrollo.

## Próximos pasos

- [ ] Conectar el formulario de contacto a un servicio real (hoy es demostrativo)
- [ ] Mejorar accesibilidad: foco visible, asociación de etiquetas en el formulario
- [ ] Agregar meta descriptions y etiquetas Open Graph
- [ ] Optimizar imágenes (por ejemplo, formato WebP)

## Autora

**Melanie Trachsler**, diseñadora UX/UI con base en diseño web y frontend
📍 La Plata, Buenos Aires, Argentina
🔗 [LinkedIn](agregar-link) · [Portfolio](agregar-link)

---

*Nova AI Studio es una marca ficticia creada con fines educativos.*
