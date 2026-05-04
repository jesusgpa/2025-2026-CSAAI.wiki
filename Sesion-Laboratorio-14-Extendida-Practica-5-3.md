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

## Dibujar un fondo espacial estático

Ahora que ya tenemos preparado el `canvas` y el bucle de animación, vamos a dibujar un fondo espacial sencillo.

En esta escena, las estrellas estarán muy lejos. Por eso no las moveremos hacia abajo como si fueran lluvia. Las dejaremos casi estáticas y solo añadiremos un pequeño parpadeo para que el fondo no parezca completamente plano.

La sensación de velocidad no vendrá del cielo, sino de la trinchera que dibujaremos después.

También añadiremos algunos elementos decorativos al fondo:

* un planeta en la parte derecha
* una nave enemiga lejana en la parte izquierda
* dos pequeñas naves de escolta

Estos elementos no participarán en la mecánica del juego. Formarán parte del decorado y ayudarán a crear una escena con más escala y más sensación de amenaza.

Para crear las estrellas, añadimos este array después de las variables iniciales:

```js
const stars = [];

for (let i = 0; i < 90; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * horizonY,
    size: Math.random() * 1.8 + 0.4,
    phase: Math.random() * Math.PI * 2,
    twinkleSpeed: Math.random() * 0.04 + 0.01
  });
}
```

Cada estrella tendrá:

* una posición `x`
* una posición `y`
* un tamaño
* una fase inicial para que no todas parpadeen a la vez
* una velocidad de parpadeo

Fíjate en esta línea:

```js
y: Math.random() * horizonY,
```

Las estrellas solo aparecerán por encima del horizonte. De esta forma, el fondo espacial queda separado de la trinchera.

Ahora añadimos una función para dibujar el fondo espacial:

```js
function drawSpaceBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawStars();
  drawPlanet();
  drawEnemyFleet();
}
```

Esta función pinta primero el fondo oscuro y después dibuja las estrellas, el planeta y la flota enemiga.

Añadimos la función `drawPlanet()`:

```js
function drawPlanet() {
  const planetX = canvas.width - 130;
  const planetY = 85;
  const radius = 42;

  ctx.save();

  // Halo suave para separar el planeta del fondo
  const glow = ctx.createRadialGradient(
    planetX, planetY, radius * 0.6,
    planetX, planetY, radius * 1.8
  );
  glow.addColorStop(0, "rgba(140, 170, 255, 0.22)");
  glow.addColorStop(1, "rgba(140, 170, 255, 0)");

  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius * 1.8, 0, Math.PI * 2);
  ctx.fill();

  // Cuerpo principal del planeta
  const planetGradient = ctx.createRadialGradient(
    planetX - 10, planetY - 12, 8,
    planetX, planetY, radius
  );
  planetGradient.addColorStop(0, "#c9d7ff");
  planetGradient.addColorStop(0.45, "#708eff");
  planetGradient.addColorStop(1, "#344b9b");

  ctx.fillStyle = planetGradient;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.fill();

  // Sombreado suave
  ctx.globalAlpha = 0.22;
  ctx.fillStyle = "#0a1020";
  ctx.beginPath();
  ctx.arc(planetX + 10, planetY + 8, radius - 4, 0, Math.PI * 2);
  ctx.fill();
  ctx.globalAlpha = 1;

  // Contorno
  ctx.strokeStyle = "rgba(230, 240, 255, 0.35)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.stroke();

  // Anillo
  ctx.strokeStyle = "rgba(220, 232, 255, 0.45)";
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.ellipse(planetX, planetY + 4, radius + 18, 12, -0.25, 0, Math.PI * 2);
  ctx.stroke();

  ctx.restore();
}
```

El planeta es solo un detalle visual. No influye en la mecánica del juego, pero ayuda a que el fondo tenga más personalidad.

Ahora añadimos la función `drawStars()`:

```js
function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    const alpha = 0.35 + Math.sin(time * star.twinkleSpeed + star.phase) * 0.3;

    ctx.globalAlpha = alpha;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}
```

El parpadeo se consigue modificando la opacidad de cada estrella con `Math.sin()`:

```js
const alpha = 0.35 + Math.sin(time * star.twinkleSpeed + star.phase) * 0.3;
```

Gracias a la fase inicial de cada estrella, no todas brillan al mismo tiempo.

Ahora añadimos la flota enemiga.

Primero creamos una función `drawEnemyFleet()`:

```js
function drawEnemyFleet() {
  drawEnemyShip(135, 78, 1.05, 0.32);
  drawEnemyShip(72, 120, 0.38, 0.18);
  drawEnemyShip(218, 116, 0.34, 0.16);
}
```

Esta función dibuja una nave principal y dos naves pequeñas de escolta.

Cada llamada a `drawEnemyShip()` recibe cuatro valores:

* `x`: posición horizontal
* `y`: posición vertical
* `scale`: tamaño de la nave
* `alpha`: opacidad

La nave principal se dibuja más grande y visible. Las escoltas se dibujan más pequeñas y más suaves para que parezcan estar más lejos.

Ahora añadimos la función `drawEnemyShip()`:

```js
function drawEnemyShip(x, y, scale = 1, alpha = 0.9) {
  ctx.save();

  ctx.translate(x, y);
  ctx.scale(scale, scale);

  // Fondo suave detrás de la nave para separarla del cielo
  ctx.globalAlpha = alpha * 0.22;
  ctx.fillStyle = "#050914";
  ctx.beginPath();
  ctx.moveTo(-104, 0);
  ctx.lineTo(60, -24);
  ctx.lineTo(106, 0);
  ctx.lineTo(60, 24);
  ctx.closePath();
  ctx.fill();

  // Cuerpo principal más sólido
  ctx.globalAlpha = alpha;
  ctx.fillStyle = "#121a2e";
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.fill();

  // Parte superior
  ctx.beginPath();
  ctx.moveTo(-12, -13);
  ctx.lineTo(30, -24);
  ctx.lineTo(46, -12);
  ctx.lineTo(2, -6);
  ctx.closePath();
  ctx.fill();

  // Parte inferior
  ctx.beginPath();
  ctx.moveTo(-26, 7);
  ctx.lineTo(26, 7);
  ctx.lineTo(12, 17);
  ctx.lineTo(-18, 16);
  ctx.closePath();
  ctx.fill();

  // Línea central decorativa
  ctx.strokeStyle = "rgba(170, 205, 255, 0.28)";
  ctx.lineWidth = 1.1;
  ctx.beginPath();
  ctx.moveTo(-40, 0);
  ctx.lineTo(70, 0);
  ctx.stroke();

  // Contorno principal
  ctx.strokeStyle = "rgba(210, 228, 255, 0.40)";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.stroke();

  // Puente / torre superior
  ctx.fillStyle = "rgba(190, 210, 255, 0.18)";
  ctx.fillRect(6, -16, 10, 8);

  // Motores o luces traseras algo más visibles
  ctx.fillStyle = "rgba(120, 170, 255, 0.75)";
  ctx.fillRect(-74, -5, 10, 3);
  ctx.fillRect(-74, 2, 10, 3);

  ctx.restore();
}
```

Esta nave está formada por polígonos sencillos. No buscamos un diseño detallado, sino una silueta reconocible y amenazante.

El uso de `ctx.save()` y `ctx.restore()` nos permite aplicar transformaciones solo a esta nave:

```js
ctx.translate(x, y);
ctx.scale(scale, scale);
ctx.globalAlpha = alpha;
```

Con `translate()` colocamos la nave en una posición concreta.

Con `scale()` cambiamos su tamaño.

Con `globalAlpha` controlamos su opacidad para que parezca más lejana y se integre mejor en el fondo.

Ahora modificamos la función `drawScene()`:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
}
```

En esta versión, la función `update()` todavía solo aumentará el tiempo:

```js
function update() {
  time++;
}
```

No necesitamos mover las estrellas ni la flota enemiga, porque forman parte del fondo lejano.

El código completo actualizado queda así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;

const horizonY = 150;

const stars = [];

for (let i = 0; i < 90; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * horizonY,
    size: Math.random() * 1.8 + 0.4,
    phase: Math.random() * Math.PI * 2,
    twinkleSpeed: Math.random() * 0.04 + 0.01
  });
}

function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;
}

function drawSpaceBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawStars();
  drawPlanet();
  drawEnemyFleet();
}

function drawPlanet() {
  const planetX = canvas.width - 130;
  const planetY = 85;
  const radius = 42;

  ctx.save();

  // Halo suave para separar el planeta del fondo
  const glow = ctx.createRadialGradient(
    planetX, planetY, radius * 0.6,
    planetX, planetY, radius * 1.8
  );
  glow.addColorStop(0, "rgba(140, 170, 255, 0.22)");
  glow.addColorStop(1, "rgba(140, 170, 255, 0)");

  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius * 1.8, 0, Math.PI * 2);
  ctx.fill();

  // Cuerpo principal del planeta
  const planetGradient = ctx.createRadialGradient(
    planetX - 10, planetY - 12, 8,
    planetX, planetY, radius
  );
  planetGradient.addColorStop(0, "#c9d7ff");
  planetGradient.addColorStop(0.45, "#708eff");
  planetGradient.addColorStop(1, "#344b9b");

  ctx.fillStyle = planetGradient;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.fill();

  // Sombreado suave
  ctx.globalAlpha = 0.22;
  ctx.fillStyle = "#0a1020";
  ctx.beginPath();
  ctx.arc(planetX + 10, planetY + 8, radius - 4, 0, Math.PI * 2);
  ctx.fill();
  ctx.globalAlpha = 1;

  // Contorno
  ctx.strokeStyle = "rgba(230, 240, 255, 0.35)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.stroke();

  // Anillo
  ctx.strokeStyle = "rgba(220, 232, 255, 0.45)";
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.ellipse(planetX, planetY + 4, radius + 18, 12, -0.25, 0, Math.PI * 2);
  ctx.stroke();

  ctx.restore();
}

function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    const alpha = 0.35 + Math.sin(time * star.twinkleSpeed + star.phase) * 0.3;

    ctx.globalAlpha = alpha;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}

function drawEnemyFleet() {
  drawEnemyShip(145, 82, 1.05, 0.95);
  drawEnemyShip(78, 122, 0.42, 0.68);
  drawEnemyShip(222, 118, 0.36, 0.62);
}

function drawEnemyShip(x, y, scale = 1, alpha = 0.9) {
  ctx.save();

  ctx.translate(x, y);
  ctx.scale(scale, scale);

  // Fondo suave detrás de la nave para separarla del cielo
  ctx.globalAlpha = alpha * 0.22;
  ctx.fillStyle = "#050914";
  ctx.beginPath();
  ctx.moveTo(-104, 0);
  ctx.lineTo(60, -24);
  ctx.lineTo(106, 0);
  ctx.lineTo(60, 24);
  ctx.closePath();
  ctx.fill();

  // Cuerpo principal más sólido
  ctx.globalAlpha = alpha;
  ctx.fillStyle = "#121a2e";
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.fill();

  // Parte superior
  ctx.beginPath();
  ctx.moveTo(-12, -13);
  ctx.lineTo(30, -24);
  ctx.lineTo(46, -12);
  ctx.lineTo(2, -6);
  ctx.closePath();
  ctx.fill();

  // Parte inferior
  ctx.beginPath();
  ctx.moveTo(-26, 7);
  ctx.lineTo(26, 7);
  ctx.lineTo(12, 17);
  ctx.lineTo(-18, 16);
  ctx.closePath();
  ctx.fill();

  // Línea central decorativa
  ctx.strokeStyle = "rgba(170, 205, 255, 0.28)";
  ctx.lineWidth = 1.1;
  ctx.beginPath();
  ctx.moveTo(-40, 0);
  ctx.lineTo(70, 0);
  ctx.stroke();

  // Contorno principal
  ctx.strokeStyle = "rgba(210, 228, 255, 0.40)";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.stroke();

  // Puente / torre superior
  ctx.fillStyle = "rgba(190, 210, 255, 0.18)";
  ctx.fillRect(6, -16, 10, 8);

  // Motores o luces traseras algo más visibles
  ctx.fillStyle = "rgba(120, 170, 255, 0.75)";
  ctx.fillRect(-74, -5, 10, 3);
  ctx.fillRect(-74, 2, 10, 3);

  ctx.restore();
}

function drawScene() {
  clearCanvas();
  drawSpaceBackground();
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

Al abrir la página, ahora deberías ver un fondo espacial oscuro, con estrellas estáticas que parpadean suavemente, un planeta decorativo en la parte derecha y una pequeña flota enemiga lejana en la parte izquierda.

Todavía no hay sensación de velocidad. Eso lo construiremos en la siguiente sección, cuando dibujemos la trinchera en forma de canal.

## Dibujar una trinchera wireframe en forma de canal

Ahora vamos a dibujar la trinchera por la que avanzará la nave.

En la primera versión podríamos tener la tentación de dibujar varias líneas que salen desde un único punto de fuga. El problema es que eso puede hacer que la escena parezca una pirámide o un túnel triangular.

Para que se entienda mejor que estamos dentro de una trinchera, vamos a dibujar una estructura con forma de canal:

* un suelo central
* una pared izquierda
* una pared derecha
* una zona exterior a cada lado
* líneas que se acercan al jugador

La idea visual será esta:

```text
zona exterior izquierda | pared izquierda | suelo central | pared derecha | zona exterior derecha
```

El fondo espacial permanecerá casi estático. La sensación de velocidad la crearemos con las líneas de la trinchera.

Añadimos estas constantes después de `horizonY`:

```js
const trench = {
  topY: horizonY,
  bottomY: canvas.height,
  innerFarWidth: 170,
  innerNearWidth: 520,
  outerFarWidth: 290,
  outerNearWidth: 880,
  lineSpacing: 34,
  speed: 4
};
```

Estos valores definen la anchura de la trinchera:

* `innerFarWidth`: anchura del suelo central cerca del horizonte
* `innerNearWidth`: anchura del suelo central cerca del jugador
* `outerFarWidth`: anchura exterior de la trinchera cerca del horizonte
* `outerNearWidth`: anchura exterior de la trinchera cerca del jugador
* `lineSpacing`: separación entre las líneas horizontales
* `speed`: velocidad aparente de avance

Fíjate en que el suelo central no empieza con anchura cero. Cerca del horizonte ya tiene algo de anchura:

```js
innerFarWidth: 170,
```

Eso ayuda a evitar el efecto de pirámide.

Ahora añadimos esta función auxiliar:

```js
function getTrenchSection(y) {
  const centerX = canvas.width / 2;
  const t = (y - trench.topY) / (trench.bottomY - trench.topY);

  const innerWidth = trench.innerFarWidth + (trench.innerNearWidth - trench.innerFarWidth) * t;
  const outerWidth = trench.outerFarWidth + (trench.outerNearWidth - trench.outerFarWidth) * t;

  return {
    outerLeft: centerX - outerWidth / 2,
    innerLeft: centerX - innerWidth / 2,
    innerRight: centerX + innerWidth / 2,
    outerRight: centerX + outerWidth / 2
  };
}
```

Esta función recibe una posición vertical `y` y calcula cuatro puntos importantes de la trinchera:

* `outerLeft`: borde exterior izquierdo
* `innerLeft`: borde interior izquierdo
* `innerRight`: borde interior derecho
* `outerRight`: borde exterior derecho

Con esos cuatro puntos podremos dibujar el suelo central y las paredes laterales.

El valor `t` nos dice cuánto se ha acercado una sección de la trinchera al jugador:

```js
const t = (y - trench.topY) / (trench.bottomY - trench.topY);
```

Cerca del horizonte, `t` vale cerca de `0`.

Cerca de la parte inferior del `canvas`, `t` vale cerca de `1`.

Después usamos ese valor para interpolar las anchuras:

```js
const innerWidth = trench.innerFarWidth + (trench.innerNearWidth - trench.innerFarWidth) * t;
const outerWidth = trench.outerFarWidth + (trench.outerNearWidth - trench.outerFarWidth) * t;
```

Esto hace que la trinchera sea más estrecha al fondo y más ancha cerca del jugador.

Ahora añadimos la función principal para dibujar la trinchera:

```js
function drawTrench() {
  const offset = (time * trench.speed) % trench.lineSpacing;

  drawTrenchSurfaces();
  drawTrenchDepthLines(offset);
  drawTrenchEdges();
}
```

Separaremos el dibujo en tres funciones:

* `drawTrenchSurfaces()`: dibuja las zonas oscuras del suelo y los laterales
* `drawTrenchDepthLines()`: dibuja las líneas que avanzan hacia el jugador
* `drawTrenchEdges()`: dibuja los bordes principales de la trinchera

Primero añadimos `drawTrenchSurfaces()`:

```js
function drawTrenchSurfaces() {
  const top = getTrenchSection(trench.topY);
  const bottom = getTrenchSection(trench.bottomY);

  ctx.save();

  // Suelo central
  ctx.fillStyle = "rgba(7, 18, 34, 0.88)";
  ctx.beginPath();
  ctx.moveTo(top.innerLeft, trench.topY);
  ctx.lineTo(top.innerRight, trench.topY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  // Pared izquierda
  ctx.fillStyle = "rgba(8, 24, 45, 0.78)";
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(top.innerLeft, trench.topY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);
  ctx.lineTo(bottom.outerLeft, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  // Pared derecha
  ctx.beginPath();
  ctx.moveTo(top.innerRight, trench.topY);
  ctx.lineTo(top.outerRight, trench.topY);
  ctx.lineTo(bottom.outerRight, trench.bottomY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}
```

Esta función dibuja tres polígonos:

* el suelo central
* la pared izquierda
* la pared derecha

Aunque usamos colores oscuros, rellenar estas zonas ayuda a que la trinchera tenga cuerpo y no parezca solo un conjunto de líneas sueltas.

Ahora añadimos las líneas de avance:

```js
function drawTrenchDepthLines(offset) {
  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.75)";
  ctx.lineWidth = 1.6;

  for (let y = trench.topY + offset; y < trench.bottomY; y += trench.lineSpacing) {
    const section = getTrenchSection(y);

    ctx.beginPath();

    // Línea del suelo central
    ctx.moveTo(section.innerLeft, y);
    ctx.lineTo(section.innerRight, y);

    // Línea de la pared izquierda
    ctx.moveTo(section.outerLeft, y);
    ctx.lineTo(section.innerLeft, y);

    // Línea de la pared derecha
    ctx.moveTo(section.innerRight, y);
    ctx.lineTo(section.outerRight, y);

    ctx.stroke();
  }

  ctx.restore();
}
```

Estas líneas se desplazan hacia abajo gracias al valor `offset`:

```js
const offset = (time * trench.speed) % trench.lineSpacing;
```

Cuando una línea sale por la parte inferior, el patrón vuelve a empezar cerca del horizonte. Con esto conseguimos una sensación continua de avance.

Ahora añadimos los bordes principales:

```js
function drawTrenchEdges() {
  const top = getTrenchSection(trench.topY);
  const bottom = getTrenchSection(trench.bottomY);

  ctx.save();

  ctx.strokeStyle = "#42d9ff";
  ctx.lineWidth = 2.2;

  ctx.beginPath();

  // Bordes interiores del suelo
  ctx.moveTo(top.innerLeft, trench.topY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);

  ctx.moveTo(top.innerRight, trench.topY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);

  // Bordes exteriores de las paredes
  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(bottom.outerLeft, trench.bottomY);

  ctx.moveTo(top.outerRight, trench.topY);
  ctx.lineTo(bottom.outerRight, trench.bottomY);

  ctx.stroke();

  // Línea del horizonte de la trinchera
  ctx.strokeStyle = "rgba(140, 220, 255, 0.45)";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(top.outerRight, trench.topY);
  ctx.stroke();

  ctx.restore();
}
```

Los bordes principales ayudan a que el canal se lea mejor. Ahora ya no vemos una pirámide, sino una estructura con suelo y laterales.

Por último, llamamos a `drawTrench()` dentro de `drawScene()`:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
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

const trench = {
  topY: horizonY,
  bottomY: canvas.height,
  innerFarWidth: 170,
  innerNearWidth: 520,
  outerFarWidth: 290,
  outerNearWidth: 880,
  lineSpacing: 34,
  speed: 4
};

const stars = [];

for (let i = 0; i < 90; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * horizonY,
    size: Math.random() * 1.8 + 0.4,
    phase: Math.random() * Math.PI * 2,
    twinkleSpeed: Math.random() * 0.04 + 0.01
  });
}

function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;
}

function drawSpaceBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawStars();
  drawPlanet();
  drawEnemyFleet();
}

function drawPlanet() {
  const planetX = canvas.width - 130;
  const planetY = 85;
  const radius = 42;

  ctx.save();

  const glow = ctx.createRadialGradient(
    planetX, planetY, radius * 0.6,
    planetX, planetY, radius * 1.8
  );
  glow.addColorStop(0, "rgba(140, 170, 255, 0.22)");
  glow.addColorStop(1, "rgba(140, 170, 255, 0)");

  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius * 1.8, 0, Math.PI * 2);
  ctx.fill();

  const planetGradient = ctx.createRadialGradient(
    planetX - 10, planetY - 12, 8,
    planetX, planetY, radius
  );
  planetGradient.addColorStop(0, "#c9d7ff");
  planetGradient.addColorStop(0.45, "#708eff");
  planetGradient.addColorStop(1, "#344b9b");

  ctx.fillStyle = planetGradient;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.fill();

  ctx.globalAlpha = 0.22;
  ctx.fillStyle = "#0a1020";
  ctx.beginPath();
  ctx.arc(planetX + 10, planetY + 8, radius - 4, 0, Math.PI * 2);
  ctx.fill();
  ctx.globalAlpha = 1;

  ctx.strokeStyle = "rgba(230, 240, 255, 0.35)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(220, 232, 255, 0.45)";
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.ellipse(planetX, planetY + 4, radius + 18, 12, -0.25, 0, Math.PI * 2);
  ctx.stroke();

  ctx.restore();
}

function drawStars() {
  ctx.fillStyle = "#ffffff";

  for (const star of stars) {
    const alpha = 0.35 + Math.sin(time * star.twinkleSpeed + star.phase) * 0.3;

    ctx.globalAlpha = alpha;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;
}

function drawEnemyFleet() {
  drawEnemyShip(145, 82, 1.05, 0.95);
  drawEnemyShip(78, 122, 0.42, 0.68);
  drawEnemyShip(222, 118, 0.36, 0.62);
}

function drawEnemyShip(x, y, scale = 1, alpha = 0.9) {
  ctx.save();

  ctx.translate(x, y);
  ctx.scale(scale, scale);

  ctx.globalAlpha = alpha * 0.22;
  ctx.fillStyle = "#050914";
  ctx.beginPath();
  ctx.moveTo(-104, 0);
  ctx.lineTo(60, -24);
  ctx.lineTo(106, 0);
  ctx.lineTo(60, 24);
  ctx.closePath();
  ctx.fill();

  ctx.globalAlpha = alpha;
  ctx.fillStyle = "#121a2e";
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(-12, -13);
  ctx.lineTo(30, -24);
  ctx.lineTo(46, -12);
  ctx.lineTo(2, -6);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(-26, 7);
  ctx.lineTo(26, 7);
  ctx.lineTo(12, 17);
  ctx.lineTo(-18, 16);
  ctx.closePath();
  ctx.fill();

  ctx.strokeStyle = "rgba(170, 205, 255, 0.28)";
  ctx.lineWidth = 1.1;
  ctx.beginPath();
  ctx.moveTo(-40, 0);
  ctx.lineTo(70, 0);
  ctx.stroke();

  ctx.strokeStyle = "rgba(210, 228, 255, 0.40)";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.stroke();

  ctx.fillStyle = "rgba(190, 210, 255, 0.18)";
  ctx.fillRect(6, -16, 10, 8);

  ctx.fillStyle = "rgba(120, 170, 255, 0.75)";
  ctx.fillRect(-74, -5, 10, 3);
  ctx.fillRect(-74, 2, 10, 3);

  ctx.restore();
}

function getTrenchSection(y) {
  const centerX = canvas.width / 2;
  const t = (y - trench.topY) / (trench.bottomY - trench.topY);

  const innerWidth = trench.innerFarWidth + (trench.innerNearWidth - trench.innerFarWidth) * t;
  const outerWidth = trench.outerFarWidth + (trench.outerNearWidth - trench.outerFarWidth) * t;

  return {
    outerLeft: centerX - outerWidth / 2,
    innerLeft: centerX - innerWidth / 2,
    innerRight: centerX + innerWidth / 2,
    outerRight: centerX + outerWidth / 2
  };
}

function drawTrench() {
  const offset = (time * trench.speed) % trench.lineSpacing;

  drawTrenchSurfaces();
  drawTrenchDepthLines(offset);
  drawTrenchEdges();
}

function drawTrenchSurfaces() {
  const top = getTrenchSection(trench.topY);
  const bottom = getTrenchSection(trench.bottomY);

  ctx.save();

  ctx.fillStyle = "rgba(7, 18, 34, 0.88)";
  ctx.beginPath();
  ctx.moveTo(top.innerLeft, trench.topY);
  ctx.lineTo(top.innerRight, trench.topY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "rgba(8, 24, 45, 0.78)";
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(top.innerLeft, trench.topY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);
  ctx.lineTo(bottom.outerLeft, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(top.innerRight, trench.topY);
  ctx.lineTo(top.outerRight, trench.topY);
  ctx.lineTo(bottom.outerRight, trench.bottomY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

function drawTrenchDepthLines(offset) {
  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.75)";
  ctx.lineWidth = 1.6;

  for (let y = trench.topY + offset; y < trench.bottomY; y += trench.lineSpacing) {
    const section = getTrenchSection(y);

    ctx.beginPath();

    ctx.moveTo(section.innerLeft, y);
    ctx.lineTo(section.innerRight, y);

    ctx.moveTo(section.outerLeft, y);
    ctx.lineTo(section.innerLeft, y);

    ctx.moveTo(section.innerRight, y);
    ctx.lineTo(section.outerRight, y);

    ctx.stroke();
  }

  ctx.restore();
}

function drawTrenchEdges() {
  const top = getTrenchSection(trench.topY);
  const bottom = getTrenchSection(trench.bottomY);

  ctx.save();

  ctx.strokeStyle = "#42d9ff";
  ctx.lineWidth = 2.2;

  ctx.beginPath();

  ctx.moveTo(top.innerLeft, trench.topY);
  ctx.lineTo(bottom.innerLeft, trench.bottomY);

  ctx.moveTo(top.innerRight, trench.topY);
  ctx.lineTo(bottom.innerRight, trench.bottomY);

  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(bottom.outerLeft, trench.bottomY);

  ctx.moveTo(top.outerRight, trench.topY);
  ctx.lineTo(bottom.outerRight, trench.bottomY);

  ctx.stroke();

  ctx.strokeStyle = "rgba(140, 220, 255, 0.45)";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, trench.topY);
  ctx.lineTo(top.outerRight, trench.topY);
  ctx.stroke();

  ctx.restore();
}

function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

Al ejecutar la página, ahora deberías ver una trinchera más clara, con un suelo central y dos laterales.

La escena todavía no tiene nave, pero ya hemos conseguido separar mejor las capas:

* el fondo espacial está quieto
* la trinchera crea la sensación de velocidad
* el canal tiene una forma más reconocible
* la parte inferior parece más cercana al jugador

En la siguiente sección crearemos la nave del jugador y la colocaremos dentro de la trinchera.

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