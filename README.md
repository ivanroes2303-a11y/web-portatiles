# NovaTech · Tienda de portátiles

Web estática y responsive de una tienda ficticia de portátiles, maquetada con **HTML5, Bootstrap 5 y Sass**. Proyecto de la asignatura de Diseño de Interfaces Web (2.º DAW).

**Demo:** https://ivanroes2303-a11y.github.io/web-portatiles/

## Páginas

| Página | Contenido |
| `index.html` | Inicio con portada, ofertas de Black Friday y accesos a la tienda |
| `tienda.html` | Catálogo de portátiles en tarjetas, con migas de pan y paginación |
| `contacto.html` | Formulario de contacto y datos de la tienda (dirección, teléfono, email y horario) |

## Tecnologías

- **HTML5** semántico
- **Bootstrap 5.3** (rejilla, navbar, cards, formularios, breadcrumb, paginación)
- **Bootstrap Icons**
- **Sass (SCSS)**: variables de color y tipografía, y mixins para personalizar los botones de Bootstrap

## Características

- Diseño **responsive**: se adapta a móvil, tablet y escritorio.
- Barra de navegación común con menú desplegable en móvil y buscador.
- Estilos propios compilados desde `styles.scss` a `styles.css`.

## Estructura

```
├── index.html
├── tienda.html
├── contacto.html
├── styles.scss       # estilos fuente (Sass)
├── styles.css        # estilos compilados
├── img/              # logo, imágenes e iconos
└── docs/
    └── documentacion.pdf
```

## Cómo verla en local

No necesita instalación: descarga el repositorio y abre `index.html` en el navegador.

Para recompilar los estilos tras editar el SCSS:

```bash
sass styles.scss styles.css
```

## Autor

**Iván Romero Espejo** · Estudiante de 2.º de Desarrollo de Aplicaciones Web
