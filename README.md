# Soy Valdemar Social · portal público

Sitio estático informativo en español e inglés. Está separado de la aplicación local VSM-002 y no contiene su código, credenciales, bases de datos ni estadísticas. No tiene JavaScript, rastreadores, formularios ni cookies configuradas por este sitio.

## Archivos publicables

Solo `index.html`, `terms.html`, `privacy.html`, `styles.css` y `assets/icon.png`. `README.md` documenta la publicación. Los enlaces son relativos y funcionan bajo una ruta de proyecto de GitHub Pages. El portal **no** recibe callbacks OAuth; la autorización Desktop usa únicamente el loopback local documentado en VSM-002.

## Revisión local

Abrir `index.html` en el navegador o servir esta carpeta localmente con un servidor estático de desarrollo. Revisar escritorio y móvil, idioma, enlaces y contenido legal. Confirmar que no se añadió ningún archivo privado antes de publicar.

## Publicación futura en GitHub Pages, solo tras confirmación de Valdemar

1. Crear **un repositorio nuevo e independiente** llamado `soy-valdemar-social-public`; con GitHub Free debe ser público para Pages. No cambiar la visibilidad de repositorios existentes. Subir únicamente los cinco archivos del sitio indicados arriba y este README.
2. En el repositorio nuevo, abrir **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Elegir la rama publicada y la carpeta **/(root)**; guardar.
3. Verificar que `https://valdemar-97.github.io/soy-valdemar-social-public/`, `/terms.html` y `/privacy.html` responden con el contenido esperado.
4. Solo después de verificar las páginas, registrar sus URLs públicas en TikTok for Developers. El redirect OAuth de la aplicación local se configura por separado y **no** apunta a GitHub Pages.

GitHub documenta [Pages desde una rama](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) y que, en GitHub Free, [el repositorio debe ser público](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site). Las páginas publicadas son accesibles públicamente; revisar su contenido antes de subirlo. Este procedimiento no ejecuta `git push` ni crea el repositorio.

## Pendiente antes de publicar

Valdemar debe revisar el contenido legal final y decidir si TikTok solicita un canal de contacto público. No se incluye correo personal sin autorización. Las URLs finales se confirman después de activar Pages.
