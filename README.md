# HUTA Construcciones

Web oficial de HUTA Construcciones — reformas integrales en Talavera de la Reina.

## Estructura

```
.
├── index.html           Página única con todas las secciones
├── styles.css           Hoja de estilos (paleta + tipografía)
├── script.js            Interacciones (menú, filtros, formulario)
├── favicon.svg          Favicon vectorial
└── img/                 Imágenes de la web
    ├── hero.jpg              Foto principal del hero
    ├── reforma-integral.jpg  Foto del servicio principal
    ├── fundador.jpg          Foto del fundador
    ├── trabajos/             Galería de trabajos (work-1.jpg ... work-8.jpg)
    └── FOTOS-A-SUBIR.txt     Guía de qué fotos subir y con qué nombre
```

## Desarrollo local

Abrir `index.html` directamente en el navegador, o servir con cualquier servidor estático:

```bash
python3 -m http.server 8000
# luego visitar http://localhost:8000
```

## Deploy

La web es 100% estática (HTML + CSS + JS). Se puede desplegar en cualquier hosting estático: GitHub Pages, Netlify, Vercel, Cloudflare Pages.

## Antes de lanzar a producción

1. Sustituir el teléfono `+34600000000` en `index.html` (aparece en varios sitios)
2. Subir las imágenes reales según la guía en `img/FOTOS-A-SUBIR.txt`
3. Conectar el formulario de contacto a un servicio (Formspree, EmailJS, etc.)
4. Personalizar los textos de los testimonios con casos reales
