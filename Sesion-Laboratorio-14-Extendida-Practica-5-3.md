* Tiempo: 2h
* Fecha: Jueves, 8 de Mayo de 2026

# Retro Starfighter Trench Run

![Retro Starfighter Trench Run](URL_DE_LA_IMAGEN)

## Objetivos de la sesión:

* Construir una escena interactiva con `canvas`
* Simular una sensación de profundidad sin utilizar 3D real
* Dibujar una trinchera retro de tipo wireframe
* Crear una nave de combate espacial vista desde atrás
* Mover la nave dentro de una zona limitada de la pantalla
* Generar obstáculos que avanzan hacia el jugador
* Trabajar una base reutilizable para escenas arcade con falsa profundidad

## Contenido

* Una carrera retro por la trinchera
* Preparar la interfaz y el `canvas`
* Un diseño oscuro para una escena arcade
* Preparar el escenario y las referencias principales
* Crear la nave del jugador
* Dibujar la trinchera wireframe
* Mover la nave dentro de la zona de vuelo
* Crear obstáculos con falsa profundidad
* Actualizar la escena
* Dibujar todos los elementos
* Detectar impactos
* Reiniciar la escena
* Mejoras opcionales
* Conclusiones
* Autor
* Créditos
* Licencia
* Enlaces

## Una carrera retro por la trinchera

En esta sesión vamos a construir una pequeña escena inspirada en los juegos arcade de ciencia ficción de los años 80 y 90.

El objetivo será controlar una nave de combate espacial que avanza por una trinchera a gran velocidad. La nave se verá desde atrás y podrá moverse hacia la izquierda, hacia la derecha, hacia arriba y hacia abajo, aunque siempre dentro de una zona limitada de la pantalla.

Esta limitación es importante. No queremos que la nave se mueva libremente por todo el `canvas`, porque eso rompería la sensación de estar pilotando dentro de una trinchera. Queremos que parezca que la cámara sigue a la nave desde detrás mientras el escenario avanza hacia el jugador.

Para conseguirlo, no vamos a utilizar 3D real. Vamos a trabajar con `canvas` 2D y algunos trucos visuales:

* líneas de perspectiva
* movimiento continuo del escenario
* obstáculos que aparecen al fondo
* objetos que crecen al acercarse
* una nave que se inclina ligeramente al moverse

La idea principal será esta:

```text
nave cerca del jugador → trinchera en movimiento → obstáculos que se acercan
````

La trinchera tendrá una estética sencilla, oscura y retro. No buscaremos un escenario realista, sino una escena tipo wireframe, con líneas que ayuden a crear sensación de velocidad y profundidad.

En esta mini práctica nos vamos a centrar en varias ideas importantes:

* dibujar una escena animada con canvas
* separar la lógica de actualización y la lógica de dibujo
* mover un jugador con teclado
* limitar el movimiento dentro de una zona concreta
* simular profundidad sin usar 3D real
* crear obstáculos que se acercan al jugador
* reforzar la sensación de velocidad con recursos visuales sencillos

Lo importante no será crear un juego completo, sino entender cómo se puede simular una escena de vuelo usando técnicas sencillas.

A partir de esta base, después se podrían añadir muchas mejoras: disparos, explosiones, sonido, puntuación, niveles de velocidad, un HUD (Head-Up Display) retro o una misión final.

## Preparar la interfaz y el `canvas`

Empezaremos preparando la estructura básica de la página.

La interfaz tendrá una zona principal con el `canvas`, donde dibujaremos la escena, y un panel lateral con información de estado, controles y una pequeña explicación de la mecánica.

En esta mini práctica no vamos a utilizar imágenes externas. Casi todo el trabajo se hará desde JavaScript dibujando sobre el `canvas`.

`retro-starfighter-trench-run.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Retro Starfighter Trench Run</title>
  <link rel="stylesheet" href="retro-starfighter-trench-run.css">
  <script src="retro-starfighter-trench-run.js" defer></script>
</head>
<body>
  <main class="app">
    <header class="header">
      <h1>Retro Starfighter Trench Run</h1>
      <p>
        Una escena retro en canvas para simular el vuelo de una nave por una
        trinchera wireframe a toda velocidad.
      </p>
    </header>

    <section class="layout">
      <section class="stage">
        <canvas id="gameCanvas" width="900" height="520"></canvas>
      </section>

      <aside class="panel">
        <div class="block">
          <h2>Estado</h2>
          <p id="state">Preparado para entrar en la trinchera</p>
        </div>

        <div class="block">
          <h2>Controles</h2>
          <ul>
            <li><strong>← / A</strong>: mover a la izquierda</li>
            <li><strong>→ / D</strong>: mover a la derecha</li>
            <li><strong>↑ / W</strong>: subir</li>
            <li><strong>↓ / S</strong>: bajar</li>
            <li><strong>R</strong>: reiniciar la escena</li>
          </ul>
        </div>

        <div class="block">
          <h2>Mecánica</h2>
          <ul>
            <li>La nave se mueve dentro de una zona limitada.</li>
            <li>La trinchera avanza hacia el jugador.</li>
            <li>Los obstáculos aparecen al fondo y se acercan.</li>
          </ul>
        </div>
      </aside>
    </section>
  </main>
</body>
</html>
```

El elemento principal será el canvas:

```html
<canvas id="gameCanvas" width="900" height="520"></canvas>
```

Desde JavaScript obtendremos una referencia a este elemento y usaremos su contexto de dibujo 2D para pintar el fondo, la trinchera, la nave y los obstáculos.

También cargamos los archivos externos de la práctica:

```html
<link rel="stylesheet" href="retro-starfighter-trench-run.css">
<script src="retro-starfighter-trench-run.js" defer></script>
```

El archivo `retro-starfighter-trench-run.css` contendrá los estilos básicos de la página.

El archivo `retro-starfighter-trench-run.js` contendrá toda la lógica de la escena.

## Un diseño oscuro para una escena arcade

Antes de empezar con JavaScript, vamos a preparar el aspecto visual de la página.

Queremos una interfaz oscura, sencilla y con cierto aire de recreativa clásica. La parte más importante será el `canvas`, pero el panel lateral nos ayudará a mostrar el estado de la escena, los controles y la mecánica principal.

`retro-starfighter-trench-run.css`

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, Helvetica, sans-serif;
  background:
    radial-gradient(circle at top, #1d2a44 0, #050814 45%, #02030a 100%);
  color: #f4f7fb;
}

.app {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  padding: 32px 0;
}

.header {
  margin-bottom: 24px;
}

.header h1 {
  margin: 0 0 8px;
  font-size: 2.3rem;
  letter-spacing: 0.04em;
}

.header p {
  margin: 0;
  max-width: 720px;
  color: #b8c7df;
  line-height: 1.5;
}

.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 20px;
  align-items: start;
}

.stage {
  padding: 14px;
  border: 1px solid rgba(120, 180, 255, 0.35);
  border-radius: 18px;
  background: rgba(5, 10, 25, 0.8);
  box-shadow: 0 0 30px rgba(80, 160, 255, 0.15);
}

canvas {
  display: block;
  width: 100%;
  border-radius: 12px;
  background: #02040c;
}

.panel {
  display: grid;
  gap: 14px;
}

.block {
  padding: 16px;
  border: 1px solid rgba(120, 180, 255, 0.25);
  border-radius: 16px;
  background: rgba(8, 14, 32, 0.85);
}

.block h2 {
  margin: 0 0 10px;
  font-size: 1rem;
  color: #8fd3ff;
}

.block p {
  margin: 0;
  color: #dbe7f7;
  line-height: 1.5;
}

.block ul {
  margin: 0;
  padding-left: 18px;
  color: #dbe7f7;
  line-height: 1.6;
}

.block strong {
  color: #ffffff;
}

@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .panel {
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  }
}
```

Con estos estilos ya tendremos preparada la apariencia general de la práctica.

La página queda dividida en dos zonas:

* La zona principal, donde aparece el `canvas`
* El panel lateral, donde mostramos el estado, los controles y la mecánica

El selector `.layout` utiliza `grid` para colocar estas dos zonas en columnas:

```css
.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 20px;
  align-items: start;
}
```

La primera columna ocupa todo el espacio disponible y la segunda mantiene un ancho fijo de `280px`.

También hemos añadido una media query para que la interfaz se adapte mejor en pantallas estrechas:

```css
@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .panel {
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  }
}
```

De esta forma, cuando no haya espacio suficiente, el panel lateral pasará debajo del `canvas`.

Por último, el `canvas` tiene un fondo muy oscuro porque más adelante dibujaremos sobre él la trinchera, las estrellas, la nave y los obstáculos.

## Preparar el `canvas` desde JavaScript

Ahora vamos a empezar con el archivo JavaScript de la práctica.

El primer paso será obtener el `canvas` desde JavaScript y acceder a su contexto de dibujo 2D. Ese contexto será el que nos permitirá dibujar líneas, figuras, textos y todos los elementos de la escena.

`retro-starfighter-trench-run.js`

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;

function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;
}

function drawBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

function drawScene() {
  clearCanvas();
  drawBackground();
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

En este primer bloque hemos preparado la estructura básica de la animación.

Primero obtenemos el `canvas` y su contexto de dibujo:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
```

La variable `ctx` será la que usaremos durante toda la práctica para dibujar dentro del `canvas`.

También obtenemos el elemento del panel lateral donde mostraremos mensajes sobre el estado de la escena:

```js
const stateText = document.getElementById("state");
```

Después creamos una variable `time`, que irá aumentando en cada frame:

```js
let time = 0;
```

Esta variable nos vendrá muy bien más adelante para animar elementos de la escena, como el movimiento de las líneas de la trinchera o el brillo de los motores.

La función `update()` se encargará de actualizar el estado de la escena:

```js
function update() {
  time++;
}
```

De momento solo aumenta el tiempo, pero más adelante también actualizará la posición de la nave, los obstáculos y la velocidad de avance.

La función `drawScene()` se encargará de dibujar todo:

```js
function drawScene() {
  clearCanvas();
  drawBackground();
}
```

Primero limpia el `canvas` y después dibuja el fondo.

Por último, la función `gameLoop()` mantiene la escena en movimiento:

```js
function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}
```

La llamada a `requestAnimationFrame()` permite que el navegador ejecute el bucle de animación de forma fluida.

Al final llamamos a `gameLoop()` para iniciar la animación:

```js
gameLoop();
```

Si todo está bien conectado, al abrir la página deberías ver el `canvas` con un fondo oscuro.

## Dibujar un fondo espacial

Ahora que ya tenemos preparado el `canvas` y el bucle de animación, vamos a dibujar un fondo espacial sencillo.

El fondo estará formado por pequeñas estrellas que se moverán lentamente hacia abajo. Este movimiento ayudará a reforzar la sensación de que la nave avanza por el espacio.

Para crear las estrellas, añadimos este array después de las variables iniciales:

```js
const stars = [];

for (let i = 0; i < 80; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    size: Math.random() * 2 + 1,
    speed: Math.random() * 0.8 + 0.2
  });
}
```

Cada estrella tendrá:

* una posición `x`
* una posición `y`
* un tamaño
* una velocidad

Después, modificamos la función `update()` para actualizar también la posición de las estrellas:

```js
function update() {
  time++;

  for (const star of stars) {
    star.y += star.speed;

    if (star.y > canvas.height) {
      star.y = 0;
      star.x = Math.random() * canvas.width;
    }
  }
}
```

Las estrellas bajan poco a poco por la pantalla. Cuando una estrella sale por la parte inferior del `canvas`, vuelve a aparecer por arriba en una posición horizontal aleatoria.

Ahora añadimos una nueva función para dibujarlas:

```js
function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    ctx.globalAlpha = 0.4 + star.speed * 0.5;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}
```

La propiedad `globalAlpha` nos permite hacer que algunas estrellas se vean un poco más suaves y otras algo más brillantes.

Por último, llamamos a `drawStars()` dentro de `drawScene()`:

```js
function drawScene() {
  clearCanvas();
  drawBackground();
  drawStars();
}
```

El código completo de esta parte debería quedar así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;

const stars = [];

for (let i = 0; i < 80; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    size: Math.random() * 2 + 1,
    speed: Math.random() * 0.8 + 0.2
  });
}

function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;

  for (const star of stars) {
    star.y += star.speed;

    if (star.y > canvas.height) {
      star.y = 0;
      star.x = Math.random() * canvas.width;
    }
  }
}

function drawBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    ctx.globalAlpha = 0.4 + star.speed * 0.5;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}

function drawScene() {
  clearCanvas();
  drawBackground();
  drawStars();
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

Al abrir la página, ahora deberías ver un fondo oscuro con estrellas en movimiento.

Todavía no tenemos trinchera, nave ni obstáculos, pero ya hemos conseguido algo importante: la escena ha dejado de ser estática.

Además, hemos introducido una idea que usaremos muchas veces durante la práctica:

```js
actualizar posición → comprobar límites → volver a dibujar
```

En este caso lo hemos aplicado a las estrellas, pero más adelante haremos algo parecido con los obstáculos.

## Dibujar la trinchera wireframe

Ahora vamos a dibujar la trinchera por la que avanzará la nave.

No vamos a crear una trinchera realista. Buscamos una escena sencilla de estilo retro, parecida a los gráficos wireframe de algunas recreativas antiguas.

La idea será dibujar:

* un punto de fuga cerca de la parte superior del `canvas`
* varias líneas que salen desde ese punto hacia la parte inferior de la pantalla
* líneas horizontales que se acercan al jugador
* dos paredes laterales que refuerzan la sensación de estar dentro de una trinchera

Para empezar, añadimos estas constantes después de las variables iniciales:

```js
const horizonY = 150;
const vanishingPointX = canvas.width / 2;

const trench = {
  leftBottom: 120,
  rightBottom: canvas.width - 120,
  wallHeight: 120,
  lineSpacing: 34,
  speed: 4
};
```

La variable `horizonY` indica la altura del horizonte. Será el punto hacia el que convergen las líneas de la trinchera.

```js
const horizonY = 150;
```

La variable `vanishingPointX` marca el centro horizontal del punto de fuga:

```js
const vanishingPointX = canvas.width / 2;
```

El objeto `trench` agrupa algunos valores principales de la trinchera:

```js
const trench = {
  leftBottom: 120,
  rightBottom: canvas.width - 120,
  wallHeight: 120,
  lineSpacing: 34,
  speed: 4
};
```

Estos valores nos permiten controlar el ancho de la trinchera, la altura visual de las paredes, la separación entre líneas y la velocidad del desplazamiento.

Ahora añadimos esta función:

```js
function drawTrench() {
  const bottomY = canvas.height;
  const offset = (time * trench.speed) % trench.lineSpacing;

  ctx.strokeStyle = "#42d9ff";
  ctx.lineWidth = 2;

  // Líneas principales de perspectiva
  ctx.beginPath();

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.leftBottom, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.rightBottom, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.leftBottom - trench.wallHeight, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.rightBottom + trench.wallHeight, bottomY);

  ctx.stroke();

  // Líneas horizontales de avance
  for (let y = horizonY + offset; y < bottomY; y += trench.lineSpacing) {
    const t = (y - horizonY) / (bottomY - horizonY);

    const left = vanishingPointX + (trench.leftBottom - vanishingPointX) * t;
    const right = vanishingPointX + (trench.rightBottom - vanishingPointX) * t;

    const outerLeft = vanishingPointX + (trench.leftBottom - trench.wallHeight - vanishingPointX) * t;
    const outerRight = vanishingPointX + (trench.rightBottom + trench.wallHeight - vanishingPointX) * t;

    ctx.beginPath();

    // Suelo de la trinchera
    ctx.moveTo(left, y);
    ctx.lineTo(right, y);

    // Pared izquierda
    ctx.moveTo(outerLeft, y);
    ctx.lineTo(left, y);

    // Pared derecha
    ctx.moveTo(right, y);
    ctx.lineTo(outerRight, y);

    ctx.stroke();
  }
}
```

Esta función dibuja primero las líneas principales de perspectiva y después las líneas horizontales que se desplazan hacia abajo.

La parte más importante está aquí:

```js
const offset = (time * trench.speed) % trench.lineSpacing;
```

Con esta línea conseguimos que las líneas horizontales no estén siempre en el mismo sitio. El valor `offset` cambia continuamente con el tiempo y hace que parezca que la trinchera avanza hacia nosotros.

Dentro del bucle usamos esta variable:

```js
const t = (y - horizonY) / (bottomY - horizonY);
```

El valor `t` representa cuánto se ha alejado una línea del horizonte:

* cerca del horizonte, `t` vale poco
* cerca de la parte inferior, `t` vale más

Después usamos ese valor para calcular la posición izquierda y derecha de cada línea:

```js
const left = vanishingPointX + (trench.leftBottom - vanishingPointX) * t;
const right = vanishingPointX + (trench.rightBottom - vanishingPointX) * t;
```

Así conseguimos que las líneas sean pequeñas cerca del horizonte y cada vez más anchas al acercarse al jugador.

Por último, llamamos a `drawTrench()` dentro de `drawScene()`:

```js
function drawScene() {
  clearCanvas();
  drawBackground();
  drawStars();
  drawTrench();
}
```

El código completo actualizado queda así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;

const horizonY = 150;
const vanishingPointX = canvas.width / 2;

const trench = {
  leftBottom: 120,
  rightBottom: canvas.width - 120,
  wallHeight: 120,
  lineSpacing: 34,
  speed: 4
};

const stars = [];

for (let i = 0; i < 80; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    size: Math.random() * 2 + 1,
    speed: Math.random() * 0.8 + 0.2
  });
}

function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;

  for (const star of stars) {
    star.y += star.speed;

    if (star.y > canvas.height) {
      star.y = 0;
      star.x = Math.random() * canvas.width;
    }
  }
}

function drawBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    ctx.globalAlpha = 0.4 + star.speed * 0.5;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}

function drawTrench() {
  const bottomY = canvas.height;
  const offset = (time * trench.speed) % trench.lineSpacing;

  ctx.strokeStyle = "#42d9ff";
  ctx.lineWidth = 2;

  ctx.beginPath();

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.leftBottom, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.rightBottom, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.leftBottom - trench.wallHeight, bottomY);

  ctx.moveTo(vanishingPointX, horizonY);
  ctx.lineTo(trench.rightBottom + trench.wallHeight, bottomY);

  ctx.stroke();

  for (let y = horizonY + offset; y < bottomY; y += trench.lineSpacing) {
    const t = (y - horizonY) / (bottomY - horizonY);

    const left = vanishingPointX + (trench.leftBottom - vanishingPointX) * t;
    const right = vanishingPointX + (trench.rightBottom - vanishingPointX) * t;

    const outerLeft = vanishingPointX + (trench.leftBottom - trench.wallHeight - vanishingPointX) * t;
    const outerRight = vanishingPointX + (trench.rightBottom + trench.wallHeight - vanishingPointX) * t;

    ctx.beginPath();

    ctx.moveTo(left, y);
    ctx.lineTo(right, y);

    ctx.moveTo(outerLeft, y);
    ctx.lineTo(left, y);

    ctx.moveTo(right, y);
    ctx.lineTo(outerRight, y);

    ctx.stroke();
  }
}

function drawScene() {
  clearCanvas();
  drawBackground();
  drawStars();
  drawTrench();
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

Al ejecutar la página, ahora deberías ver una trinchera formada por líneas azules que avanzan hacia el jugador.

Todavía no hay nave, pero la escena ya empieza a transmitir la idea principal de la práctica: avanzar por un corredor espacial a gran velocidad usando solo `canvas` 2D.

# Autor

 [Jesús Parrado Alameda](https://github.com/jesusgpa) (jesusgpa)

![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/logos-urjc-gsyc-peloto-jderobot.png)
# Créditos
* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* Creado a partir del contenido generado por el profesor [Juan Gonzalez-Gomez](https://github.com/Obijuan)
# Licencia
![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/attribution-share-alike-creative-commons-license.png)
# Enlaces
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)