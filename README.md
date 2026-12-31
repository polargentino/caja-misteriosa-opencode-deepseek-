# 🎁 Caja Misteriosa del Día

Experimento de **vibecoding** creado con **OpenCode** y el modelo **DeepSeek V4.1 Flash** (modelo `deepseek-v4.1-flash-free`, proveedor `opencode`).

Una página web sencilla (HTML + CSS + JavaScript vanilla) que, al hacer clic en un botón, conecta a **4 APIs públicas y gratuitas** (no se necesita tarjeta de crédito ni registro) y muestra sorpresas aleatorias:

| Sorpresa | API gratuita usada |
|----------|--------------------|
| 😂 Chiste de Chuck Norris | [Chuck Norris API](https://api.chucknorris.io/) |
| 🐕 Foto de perrito aleatorio | [Dog CEO API](https://dog.ceo/dog-api/) |
| 🐾 Pokémon misterioso con imagen | [PokeAPI](https://pokeapi.co/) |
| 🌍 País aleatorio con bandera | [FIRST Countries API](https://api.first.org/) + [FlagCDN](https://flagcdn.com/) |

## Cómo usarlo localmente

1. Abre el archivo `index.html` en tu navegador favorito.
2. Haz clic en **"¡Dame una sorpresa!"**.
3. Cada tarjeta cargará contenido de una API diferente.

> Nota: Algunas APIs bloquean peticiones si abres el archivo directamente (`file://`). Si ves errores de CORS, sirve el archivo con una extensión como **Live Server** de VS Code o con Python:
> ```bash
> python -m http.server 8000
> ```
> y abre `http://localhost:8000`.

## Publicar en GitHub Pages (gratis)

1. Crea un repositorio nuevo en GitHub llamado `caja-misteriosa-opencode-deepseek`.
2. Sube este código:
   ```bash
   git init
   git add .
   git commit -m "feat: caja misteriosa con APIs gratuitas"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/caja-misteriosa-opencode-deepseek.git
   git push -u origin main
   ```
3. Ve a **Settings → Pages** en tu repositorio.
4. En **Build and deployment → Source**, selecciona **Deploy from a branch** y elige la rama `main` (carpeta `/root`).
5. Guarda. En unos minutos tu página estará online en:
   `https://TU_USUARIO.github.io/caja-misteriosa-opencode-deepseek/`

## Créditos

Creado por **OpenCode** (agente de coding) con **DeepSeek V4.1 Flash** para un docente de diseño web que experimenta con IA y vibecoding.
