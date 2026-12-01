# Intercambio navideño 2026

Página estática en español. HTML y CSS, con JavaScript ligero para abrir las postales; sin compilación ni servidor.

## Ver la página

Abre `index.html` en tu navegador.

## Agregar participantes

1. Edita `index.html`. Cada `<article class="person-card">` es una persona.
2. Cambia `Nombre por agregar`, la inicial del avatar, los regalos y las notas.
3. Duplica o elimina tarjetas según el número de participantes. Usa valores únicos para `id`, `aria-labelledby` y el `id` del título correspondiente.
4. Los comentarios sobre la primera tarjeta incluyen ejemplos de fotos y enlaces. Guarda las imágenes en `assets/personas/` o `assets/regalos/` y usa rutas relativas.
5. Puedes cambiar el color del encabezado con `tone-pink`, `tone-yellow` o dejar el verde predeterminado.
6. Cuando tengas los datos reales, cambia “Deseos por confirmar” y elimina el aviso `.draft-notice`.

No hay nombres, preferencias, presupuesto ni fecha de reunión reales todavía. Las seis tarjetas son ejemplos de estructura.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`, `styles.css`, `christmas.css`, `postcards.js`, `.nojekyll` y la carpeta `assets`.
2. En **Settings → Pages → Build and deployment**, elige **Deploy from a branch**.
3. Selecciona **main**, carpeta **/ (root)** y pulsa **Save**.
4. GitHub mostrará la dirección de publicación cuando termine.

No se necesita configurar un dominio ni ejecutar un build. Las rutas relativas funcionan tanto en un dominio propio como en `usuario.github.io/repositorio/`.

## Diseño

Una columna en celular, dos en tablet y tres en pantallas grandes. Al abrir una postal, se anima su acercamiento y giro para mostrar la carta. Se cierra con el botón, Escape o tocando fuera. Incluye navegación por teclado, foco visible y respeto por la preferencia de movimiento reducido. Sin JavaScript, los deseos se muestran directamente.

Las fuentes Bricolage Grotesque y Lilita One se sirven localmente; sus licencias están en `assets/fonts/`.

La escena navideña incluye un árbol SVG dibujado para la página, estrella y regalos animados, luces multicolor fijas arriba y nieve continua en canvas. Las postales flotan suavemente antes de abrirse. “Pausar luces y cartas” detiene las animaciones decorativas y de apertura, pero mantiene la nieve. Por petición del proyecto, el movimiento inicia activo; con movimiento reducido la nieve cae más despacio. La apertura de cartas tiene giro, acercamiento y una cubierta que se despliega.
