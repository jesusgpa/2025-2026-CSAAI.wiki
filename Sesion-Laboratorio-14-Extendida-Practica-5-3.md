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

  ctx.globalAlpha = 0.35;
  ctx.fillStyle = "#6f8cff";
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.fill();

  ctx.globalAlpha = 0.18;
  ctx.strokeStyle = "#d6e4ff";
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
function drawEnemyShip(x, y, scale = 1, alpha = 0.25) {
  ctx.save();

  ctx.translate(x, y);
  ctx.scale(scale, scale);
  ctx.globalAlpha = alpha;

  // Cuerpo principal
  ctx.fillStyle = "#0f1628";
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.fill();

  // Parte superior de la nave
  ctx.beginPath();
  ctx.moveTo(-10, -12);
  ctx.lineTo(28, -22);
  ctx.lineTo(42, -12);
  ctx.lineTo(0, -6);
  ctx.closePath();
  ctx.fill();

  // Parte inferior de la nave
  ctx.beginPath();
  ctx.moveTo(-25, 7);
  ctx.lineTo(25, 7);
  ctx.lineTo(12, 16);
  ctx.lineTo(-18, 15);
  ctx.closePath();
  ctx.fill();

  // Contorno suave
  ctx.strokeStyle = "rgba(190, 220, 255, 0.25)";
  ctx.lineWidth = 1.2;
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.stroke();

  // Motores o luces tenues
  ctx.fillStyle = "rgba(130, 170, 255, 0.35)";
  ctx.fillRect(-72, -4, 8, 3);
  ctx.fillRect(-72, 1, 8, 3);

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

  ctx.globalAlpha = 0.35;
  ctx.fillStyle = "#6f8cff";
  ctx.beginPath();
  ctx.arc(planetX, planetY, radius, 0, Math.PI * 2);
  ctx.fill();

  ctx.globalAlpha = 0.18;
  ctx.strokeStyle = "#d6e4ff";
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
  drawEnemyShip(135, 78, 1.05, 0.32);
  drawEnemyShip(72, 120, 0.38, 0.18);
  drawEnemyShip(218, 116, 0.34, 0.16);
}

function drawEnemyShip(x, y, scale = 1, alpha = 0.25) {
  ctx.save();

  ctx.translate(x, y);
  ctx.scale(scale, scale);
  ctx.globalAlpha = alpha;

  ctx.fillStyle = "#0f1628";

  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(-10, -12);
  ctx.lineTo(28, -22);
  ctx.lineTo(42, -12);
  ctx.lineTo(0, -6);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(-25, 7);
  ctx.lineTo(25, 7);
  ctx.lineTo(12, 16);
  ctx.lineTo(-18, 15);
  ctx.closePath();
  ctx.fill();

  ctx.strokeStyle = "rgba(190, 220, 255, 0.25)";
  ctx.lineWidth = 1.2;
  ctx.beginPath();
  ctx.moveTo(-90, 0);
  ctx.lineTo(55, -16);
  ctx.lineTo(95, 0);
  ctx.lineTo(55, 16);
  ctx.closePath();
  ctx.stroke();

  ctx.fillStyle = "rgba(130, 170, 255, 0.35)";
  ctx.fillRect(-72, -4, 8, 3);
  ctx.fillRect(-72, 1, 8, 3);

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