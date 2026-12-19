# PRO SKILL by Alex — Landing Page

Landing page comercial estática (HTML + CSS + JS puro, sin video pesado ni dependencias) lista para subir a **GitHub** y publicar en **Vercel**.

## Archivos que se suben a GitHub

```text
pro-skill-landing/
├── index.html       (página completa: secciones 1 a 9 + footer + favicon/OG)
├── vercel.json      (configuración de URLs limpias y caché de imágenes)
├── .gitignore       (evita subir archivos basura del sistema)
├── README.md        (esta guía)
└── assets/
    ├── logo.jpg
    ├── principal.png
    ├── inicio.jpg
    ├── banner.jpg
    └── banner-1.jpg
```

Peso total: **5,39 MB** (muy por debajo del límite de GitHub).

## Pasos para publicar (simple)

1. Crea un repositorio nuevo en [github.com](https://github.com) (público o privado).
2. Sube **todos** los archivos y la carpeta `assets/` que están dentro de `pro-skill-landing/` (puedes arrastrarlos con *Add file → Upload files* y presionar *Commit changes*).
3. Entra a [vercel.com](https://vercel.com) → **Add New → Project**.
4. Elige tu repositorio de GitHub y haz clic en **Deploy** (no cambies ninguna configuración).

## 3 cosas para tener en cuenta

- **Video integrado:** ambos recuadros verticales `9:16` (Secciones 4 y 7) ya cargan el YouTube Short (`https://youtube.com/shorts/MWwWDejLqhY?feature=share`) con portada liviana y reproducción al hacer clic.
- **Imagen `assets/principal.png`:** revisa el texto original que dice `EXLUSIVO` en lugar de `EXCLUSIVO`.
- **Enlace de pago:** todos los botones llevan a `https://compra.impultienda.ar`.
