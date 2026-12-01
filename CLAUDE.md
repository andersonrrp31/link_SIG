# Portal SIG Colbún · Guía para agentes (handoff)

Este repositorio es **público**. Todo lo que se sube queda en el historial de git. Nunca escribas aquí correos, nombres de personas, montos, datos de negociaciones ni contenido de los manuales internos.

## 1. Qué es esto

Portal web de una sola página para la Subgerencia de Gestión de Patrimonio (SGP) de Colbún S.A. Lista los aplicativos SIG (ArcGIS Experience, Dashboards, Power Apps, Power BI) con descripción, vista previa y links. Incluye el módulo **Control de Incidentes** (Mesa de Incidentes), que es el que más cambia.

- **Producción:** GitHub Pages sirve la rama `main`. El ArcGIS Hub carga la página por URL dentro de un iframe, así que no hay nada que hacer en el Hub al publicar.
  - https://andersonrrp31.github.io/link_SIG/
  - https://andersonrrp31.github.io/link_SIG/menu_interactivo_colbun.html
- **Idioma:** todo el contenido y la comunicación con el usuario es en español, directa y sin relleno.

## 2. Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Portal completo (HTML + CSS + JS en un solo archivo, sin dependencias externas). |
| `menu_interactivo_colbun.html` | **Copia idéntica** de `index.html`. El usuario mantiene los dos y ambos deben quedar iguales. |
| `image2/*.webp` | Vistas previas que usa el portal (1600 px de ancho, calidad ~84). |
| `image2/*.png` | Originales antiguos. Se conservan de respaldo. Algunos ya no se usan. |
| `images`, `image2/texto.txt` | Archivos vacíos sueltos. Se pueden ignorar. |

### Estructura de `index.html` (buscar por estos nombres)

- CSS: todo está acotado a `#sig-app` para blindarlo contra el CSS que inyecta ArcGIS Hub.
- `GRUPOS`: grupos del menú lateral.
- `APPS`: un objeto por aplicativo (`id`, `grupo`, `icono`, `titulo`, `links[]`, `desc`, `tags`, `img`). Con `oculto: true` desaparece del menú, de la búsqueda y de los links `#id`.
- `MESA`: datos del módulo Control de Incidentes:
  - `reuniones[]`: una línea por sesión.
  - `aplicativos[]`: tarjeta destacada (dashboard) y pasos 1 a 3.
  - `documentos[]`, `carpetaDocumentos`, `carpetaMinutas`: links a SharePoint.
- `FASES_MESA`, `EXCEPCIONES_MESA`: texto del panel lateral "Manuales y flujo".
- `P` (iconos SVG), `renderNav`, `ir`, `vistaApp`, `vistaMesa`, `tarjetaApp`, `renderDrawer`: lógica de pantalla.
- Navegación por hash: `index.html#concesiones`, `#mesa_incidentes`, etc.

## 3. Reglas que siempre se cumplen

1. **Editar siempre los dos HTML.** Edita `index.html` y luego `cp index.html menu_interactivo_colbun.html`. Comprueba con `cmp`.
2. **Probar antes de publicar.** Playwright con Chromium viene instalado (`require('playwright')`, sin opciones). Verifica en ambos archivos:
   - Cero errores de JavaScript (`page.on('pageerror')`). Un error de sintaxis deja la página en blanco; ya pasó por una coma perdida al editar con scripts.
   - Se puede recorrer cada ítem del menú.
   - Sin desborde horizontal a 390 px de ancho.
   - Mira la captura de pantalla; no basta con que "no falle".
3. **Flujo de publicación.** Trabaja en la rama de desarrollo indicada por la sesión, haz commit, push, abre un pull request a `main` y haz merge. GitHub Pages despliega en aproximadamente 1 minuto. Confirma que el despliegue terminó en `success` antes de decir "en producción".
   - El usuario siempre pide que se le avise cuando quede en productivo, con el link.
   - Si el usuario ve la versión vieja, es caché: Ctrl + F5. En el iframe del Hub sirve agregar `?v=AAAAMMDD` a la URL.
4. **No inventar datos.** Si falta un link, déjalo como `''` (el portal muestra "Pendiente") y avisa. No abras links de SharePoint ni de ArcGIS: requieren sesión corporativa y no son verificables desde aquí.
5. **Los manuales no van al repositorio.** Procedimiento, manuales y presentación viven en SharePoint y el portal solo los enlaza (`?web=1` para abrir en Office en línea). El repo es público y esos documentos tienen datos internos.
6. **Cuidado con los textos del dashboard.** No pongas cifras que cambian a diario (por ejemplo, "51 de 78 casos abiertos"); quedarían desactualizadas.

## 4. Imágenes: privacidad

Antes de subir cualquier captura:

1. **Recorta** la barra del navegador (pestañas abiertas y barra de direcciones).
2. **Difumina** todo lo que sea dato interno legible: nombres de personas, montos, títulos de casos reales, detalle de negociaciones. Hecho hasta ahora: el panel "Foco de la Mesa" del dashboard y las tarjetas de casos al pie del paso 2.
3. **Convierte a WebP** a 1600 px de ancho, calidad 82 a 85 (Pillow, ejecuta Python con `-I`). Las capturas PNG pesan de 0,2 a 3 MB; las WebP quedan en 30 a 250 KB.

Lo ya publicado no se puede retirar: el historial de git de este repo conserva una versión anterior sin difuminar de `image2/mesa_asignacion_casos`. Solo se elimina reescribiendo el historial o pasando el repo a privado. Es una decisión del usuario.

## 5. Tareas recurrentes (paso a paso)

### 5.1 Agregar una reunión de la Mesa (la tarea más frecuente)

Necesitas 4 datos: **fecha** (AAAA-MM-DD), **tipo** (`G1` o `G2`), **link del StoryMap** y **link de la minuta PDF** en SharePoint.

1. En `MESA.reuniones` agrega una línea (el orden da igual, el portal ordena y agrupa por año y mes):
   ```js
   { fecha: '2026-12-10', tipo: 'G1', storymap: 'https://storymaps.arcgis.com/stories/…', minuta: 'https://colbun.sharepoint.com/:b:/s/SPCTC_EC/…' },
   ```
2. Copia a `menu_interactivo_colbun.html`, prueba (la reunión sale en el mes correcto, los 2 botones tienen link, "Última reunión" y los contadores se actualizan) y publica.

Cada sesión genera 1 StoryMap y 1 minuta. Hay una o dos reuniones al mes: una gerencial G1 y una G2. Cuando termina el proceso de la mesa, el último paso es cargar aquí el StoryMap y la minuta.

### 5.2 Agregar o editar un aplicativo

1. Agrega o edita el objeto en `APPS` (elige `grupo` y `icono` existentes en `GRUPOS` y `P`).
2. Los tipos de link (`tipo`) son `app`, `editar`, `dashboard`, `carpeta`, `powerapps`, `powerbi` y `web`.
3. Si tiene vista previa, súbela a `image2/` siguiendo la sección 4 y referencia el `.webp`.
4. Para quitarlo del menú sin borrarlo, pon `oculto: true`. Ejemplo actual: `tareas_sgp`.

### 5.3 Cambiar links, títulos o textos

Edita el texto en `APPS` o `MESA`. Los textos pasan por `esc()`, así que no uses HTML en ellos. Los párrafos nuevos se separan con `\n\n`.

## 6. Módulo Control de Incidentes: cómo está armado

Es una instancia que reúne los aplicativos y documentos de la Mesa de Incidentes:

1. **Dashboard ejecutivo** (tarjeta destacada): vista de gestión vigente de casos.
2. **Paso 1, Gestión de casos:** Experience de gestión de tareas e incidentes.
3. **Paso 2, Asignación de casos a la sesión:** Experience con mapa y tabla relacionada de sesiones.
4. **Paso 3, SGP Minutas Mesa de Incidentes:** Power App que prepara la sesión y los asistentes, genera la minuta PDF, publica el archivo FINAL en SharePoint y lo envía.
5. **Reuniones por año y mes** con StoryMap y minuta de cada sesión.
6. **Panel "Manuales y flujo"** con el resumen de las fases 0 a 9 del procedimiento y los 4 documentos.

Biblioteca de minutas finales en SharePoint (sitio SPCTC_EC): `Documentación GIS/Mesa de Incidentes/Minutas Finales/[año]/[sesión]/`. Documentación del proceso: `Documentación GIS/Mesa de Incidentes/Documentación del proceso/`.

## 7. Trampas conocidas

- **Especificidad CSS:** el reset de Hub usa `#sig-app`, así que las reglas que deban ganarle necesitan `#sig-app` en el selector. Un `.mapp.destacado .mapp-thumb` sin ese prefijo fue ignorado.
- **Resets:** `button`, `a` e `input` dentro de `#sig-app` llevan `all: unset`. Vuelve a definir lo que necesites (cursor, display, padding).
- **Aviso en consola** `Permissions policy violation: unload is not allowed`: viene del código de Esri/Hub, no del portal. Se ignora.
- **Edición con scripts de reemplazo:** verifica siempre que el texto buscado exista una sola vez y vuelve a ejecutar la prueba del punto 3.2.

## 8. Herramientas

- **GitHub:** la herramienta MCP de GitHub fue retirada. Usa `gh api` (REST). `gh pr`, `gh issue` y otras variantes con GraphQL no funcionan.
  - Crear PR: `gh api repos/andersonrrp31/link_SIG/pulls -X POST -f title=… -f head=… -f base=main -f body=…`
  - Merge: `gh api repos/andersonrrp31/link_SIG/pulls/N/merge -X PUT -f merge_method=merge -f sha=<sha completo>`
  - Despliegue: `gh api "repos/andersonrrp31/link_SIG/actions/runs?per_page=1"`
- **Esperas:** para esperar el despliegue usa un bucle `until … ; do sleep 5; done` en segundo plano. No uses `sleep` largo en primer plano.
- **Microsoft 365 (SharePoint):** hay un conector que puede crear carpetas y buscar, pero solo sube archivos de hasta 1 MB como texto o base64. Los manuales pesan más, así que los sube el usuario a mano.
- **Commits y PR:** termina cada commit con las líneas de atribución y sesión que indique la sesión, y cada descripción de PR con su pie.

## 9. Pendientes y decisiones abiertas

- Ninguna tarea bloqueada. Todo lo pedido está en producción.
- Los 3 documentos de Word subieron también como `.html` a SharePoint. No están enlazados; SharePoint suele descargarlos en vez de mostrarlos.
- Idea propuesta, no implementada: leer las reuniones desde una lista de SharePoint que llene un flujo de Power Automate al generar la minuta, para que el portal se actualice sin tocar código. Requiere revisar permisos y autenticación desde el iframe del Hub.
- Limpieza opcional: PNG originales sin uso (`Concesiones.png`, `patrimonio.png`, `Revisión BBDD.png`, que además duplica `Revision_BBDD.png`) y los dos archivos vacíos.
