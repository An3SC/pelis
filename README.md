# 📼 Videoclub · Pelis recomendadas

Web de recomendaciones de películas para amigos, pensada para abrirse desde el móvil con un QR.

- **Web pública:** https://an3sc.github.io/pelis/
- **Mostrador (admin):** https://an3sc.github.io/pelis/admin.html

Sin backend, sin frameworks y sin build: HTML, CSS y JS servidos por GitHub Pages.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Carrusel deslizable: cada tarjeta muestra la recomendación; al tocarla se abre la ficha completa (sinopsis, plataformas y enlace a JustWatch) con una ✕ para cerrar. |
| `admin.html` | Crear, editar y borrar tarjetas desde el móvil. |
| `styles.css` | Estilo videoclub retro compartido. |
| `cards.json` | Lista de tarjetas: `{id, titulo, genero, sinopsis, recomendacion, plataformas, imagen, fuente}`. El orden de la lista es el del carrusel (las nuevas, primero). |
| `img/` | Fotos de las tarjetas (el admin sube aquí JPG de máx. 1000 px). |
| `.nojekyll` | Le dice a Pages que publique los archivos tal cual. |

---

## 1. Activar GitHub Pages

1. Entra en el repo: https://github.com/An3SC/pelis
2. **Settings → Pages**.
3. En **Build and deployment → Source**, elige **Deploy from a branch**.
4. En **Branch**, elige `main` y la carpeta `/ (root)`. Pulsa **Save**.
5. Espera 1–2 minutos y abre https://an3sc.github.io/pelis/ (en esa misma página de Settings aparece el enlace cuando está listo).

Cada vez que se guarda algo desde el admin, Pages vuelve a publicar la web; por eso los cambios tardan **1–2 minutos** en verse.

## 2. Crear el token para Amanda (fine-grained)

El token es la "llave" que permite al admin guardar en el repo. **No se escribe nunca en el código**: se pega una vez en el móvil y se queda guardado solo en ese navegador.

1. En GitHub, con la cuenta **An3SC**: foto de perfil → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   (atajo: https://github.com/settings/personal-access-tokens/new).
2. **Token name:** `pelis-admin-amanda` (o similar).
3. **Expiration:** la que quieras (p. ej. 1 año). Cuando caduque, se crea otro y se pega de nuevo.
4. **Resource owner:** `An3SC`.
5. **Repository access → Only select repositories →** `pelis`.
6. **Permissions → Repository permissions → Contents → Read and write.**
   (GitHub añade *Metadata: Read-only* automáticamente; no hace falta nada más.)
7. **Generate token** y copia el valor (`github_pat_…`). Solo se muestra una vez.
8. Pásaselo a Amanda por un canal privado. En su móvil, que abra
   https://an3sc.github.io/pelis/admin.html, pegue el token y pulse **Entrar**.

Seguridad:

- El token solo puede tocar el contenido de este repo, nada más de la cuenta.
- En el admin está el botón **«Borrar token de este dispositivo»**.
- Si se pierde el móvil o el token se filtra: GitHub → Settings → Developer settings → Fine-grained tokens → el token → **Revoke**. Después se crea uno nuevo.

## 3. Generar el QR

La URL del QR es: **https://an3sc.github.io/pelis/**

Opciones (cualquiera vale):

- **Chrome (PC o Android):** abre la web, pulsa el icono de compartir/QR en la barra de direcciones → *Crear código QR* → *Descargar*.
- **Generador web:** cualquier generador de QR gratuito; pega la URL y descarga en PNG o SVG. Mejor uno que genere QR **estático** (que apunte directamente a la URL, sin redirecciones ni caducidad).

Comprueba el QR con la cámara del móvil antes de imprimirlo. Al ser la URL fija, el QR no cambia aunque se añadan o borren películas.

---

## Cómo usa Amanda el admin

1. Abre `admin.html`, pega el token (solo la primera vez).
2. **Nueva peli:** título, género (sale en la etiqueta amarilla de la carátula), sinopsis, por qué la recomienda y una foto → **Guardar**.
   - **🔎 Buscar sinopsis:** busca el título en Wikipedia en español; se elige la película correcta y se rellena la sinopsis, que luego se puede retocar. En la web aparece un pequeño crédito a Wikipedia (lo pide su licencia CC BY-SA).
   - **Dónde se puede ver:** casillas con las plataformas más habituales en España y un campo para otras. El enlace «Comprobar en JustWatch» ayuda a saber cuáles marcar.
   - La foto se reduce a 1000 px y se comprime en el propio móvil antes de subirla.
3. **Editar / Borrar** desde la lista «En la estantería».
4. Avisos abajo: amarillo = guardando, verde = guardado, rosa = error.
   Tras guardar, la web pública tarda 1–2 minutos en actualizarse.

## Detalles técnicos

- El admin lee y escribe `cards.json` con la API de contenidos de GitHub (`/repos/An3SC/pelis/contents/…`). Los textos se codifican en Base64 a partir de UTF-8 (`TextEncoder`), así que tildes, eñes y emojis se guardan bien.
- Cada guardado lee primero la versión actual y envía su `sha`. Si otra persona guardó a la vez (conflicto 409/422), se vuelve a leer y se reintenta automáticamente; si sigue fallando, se avisa.
- Al cambiar la foto de una tarjeta o borrarla, la imagen antigua también se borra de `img/`.
- La web pública lee `cards.json` desde Pages con `?v=<hora>` y `cache: "no-store"` para evitar la caché.
- La sinopsis se pide a la API pública de Wikipedia (`es.wikipedia.org/w/api.php`, sin claves). No se usa FilmAffinity porque no tiene API y bloquea las peticiones desde otras webs.
- Todo el texto se pinta con `textContent` (nunca `innerHTML`).

## Probar en local

Hace falta un servidor (con `file://` el navegador bloquea la carga de `cards.json`). Por ejemplo:

```powershell
npx serve .
```

El admin en local también guarda en el repo real de GitHub.
