# CITRA — Sitio web

Sitio de una sola página (`index.html` + carpeta `assets/`), sin dependencias de servidor. Funciona abriendo el archivo directamente o subiéndolo a cualquier hosting estático.

## Publicarlo gratis en GitHub Pages (obtener tu link en ~5 minutos)

1. **Crea una cuenta en GitHub** (si no tienes una): https://github.com/signup

2. **Crea un repositorio nuevo**
   - Ve a https://github.com/new
   - Nombre sugerido: `citra-website`
   - Selecciónalo como **Public**
   - Click en **Create repository**

3. **Sube los archivos**
   - En la página del repo recién creado, click en **"uploading an existing file"**
   - Arrastra **todo el contenido** de esta carpeta: `index.html`, `README.md` y la carpeta `assets` completa (con las 15 imágenes)
   - Abajo, click en **Commit changes**

4. **Activa GitHub Pages**
   - Ve a la pestaña **Settings** del repositorio
   - En el menú lateral, click en **Pages**
   - En "Build and deployment" → **Source**, selecciona **Deploy from a branch**
   - En **Branch**, selecciona `main` y la carpeta `/ (root)` → **Save**

5. **Espera 1-2 minutos y recarga la página de Settings → Pages**
   - GitHub mostrará tu link público, algo como:
     `https://tu-usuario.github.io/citra-website/`
   - Ese es el URL que puedes pegar en el diagnóstico del Startup Garden.

## Cambios rápidos que puedes hacer tú misma

- **Foto de "Don José"**: es una foto ilustrativa de Unsplash (gratuita, uso comercial permitido). Para cambiarla, reemplaza la línea con `sup-figure` en `index.html` por tu propia imagen dentro de `assets/`.
- **Correo de contacto**: busca `hola@citra.mx` en `index.html` y cámbialo por su correo real.
- **Fotos de producto/equipo**: están en `assets/`, con nombres descriptivos (`product-*.jpg`, `team-*.jpg`). Puedes reemplazar cualquiera manteniendo el mismo nombre de archivo, o cambiar el `src` en el HTML.
- **Colores del muestrario**: si cambian de nombre o quieren ajustar tonos, busca `.sw-1` a `.sw-4` en el `<style>` del `index.html`.

## Estructura

```
citra-website/
├── index.html          ← todo el sitio (HTML + CSS + JS en un solo archivo)
├── README.md            ← este archivo
└── assets/
    ├── hero-editorial.jpg
    ├── product-*.jpg     (6 fotos de catálogo)
    ├── process-*.jpg      (fotos de proceso)
    ├── team-*.jpg         (4 fotos del equipo)
    └── material-sheet.jpg
```
