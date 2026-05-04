* Tiempo: 2h
* Fecha: Jueves, 08 de Mayo de 2026

# Retro Starfighter Trench Run

![Racing through the neon canyon](https://github.com/jesusgpa/2025-2026-CSAAI/raw/main/L14E/Images/racing-through-the-neon-canyon.png)

## Objetivos de la sesión:

* Construir una escena interactiva con `canvas`
* Simular profundidad sin utilizar 3D real
* Dibujar un fondo espacial con estrellas, planeta y naves lejanas
* Crear una trinchera retro de tipo wireframe
* Representar una superficie exterior alrededor de la trinchera
* Organizar el código JavaScript en varios ficheros
* Preparar la base para añadir una nave controlable y obstáculos

## Contenido

* Una carrera retro por la trinchera
* Preparar la interfaz y el `canvas`
* Un diseño oscuro para una escena arcade
* Organizar el JavaScript en varios ficheros
* Preparar la configuración general
* Dibujar un fondo espacial estático
* Dibujar una trinchera wireframe en forma de canal
* Crear la nave del jugador
* Mover la nave dentro de la zona de vuelo
* Crear obstáculos con falsa profundidad
* Detectar impactos
* Reiniciar la escena
* Mejoras opcionales
* Conclusiones
* Autor
* Créditos
* Licencia
* Enlaces

## Una carrera retro por la trinchera

En esta sesión vamos a construir una escena inspirada en los juegos arcade de ciencia ficción de los años 80 y 90.

El objetivo será simular el vuelo de una nave de combate espacial por una trinchera a gran velocidad. La escena tendrá un estilo retro, oscuro y geométrico, con líneas de tipo wireframe.

No vamos a utilizar 3D real. Trabajaremos con `canvas` 2D y algunos trucos visuales para crear sensación de profundidad.

La idea principal será esta:

**fondo espacial estático → trinchera en perspectiva → nave cerca del jugador → obstáculos que se acercan**

En esta primera parte construiremos el escenario:

* un fondo espacial con estrellas que parpadean
* un planeta decorativo
* una flota enemiga lejana
* una trinchera en forma de canal
* una superficie exterior alrededor de la trinchera

La sensación de velocidad no vendrá del fondo espacial. Las estrellas, el planeta y las naves lejanas estarán casi quietas porque forman parte del horizonte.

La sensación de avance la crearemos con la trinchera:

* las líneas se desplazarán hacia el jugador
* la parte cercana saldrá del `canvas`
* las paredes tendrán profundidad
* los laterales tendrán paneles para parecer una estructura tecnológica

Más adelante añadiremos la nave del jugador, el movimiento con teclado, los obstáculos y la detección de impactos.

Lo importante de esta práctica no será crear un juego completo desde el primer momento, sino entender cómo podemos construir una escena arcade convincente usando recursos sencillos.

## Preparar la interfaz y el `canvas`

Empezaremos preparando la estructura básica de la página.

La interfaz tendrá dos zonas principales:

* una zona de juego con el `canvas`
* un panel lateral con información de estado, controles y mecánica

El `canvas` será el lugar donde dibujaremos todo: el fondo espacial, la trinchera, la nave y los obstáculos.

En esta práctica vamos a separar el código JavaScript en varios ficheros. Por eso, en lugar de cargar un único archivo `.js`, cargaremos varios archivos dentro de una carpeta llamada `js`.

Crea un archivo llamado `retro-starfighter-trench-run.html` y añade el siguiente código:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Retro Starfighter Trench Run</title>
  <link rel="stylesheet" href="retro-starfighter-trench-run.css">

  <script src="js/config.js" defer></script>
  <script src="js/background.js" defer></script>
  <script src="js/trench.js" defer></script>
  <script src="js/main.js" defer></script>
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

El elemento principal de la página es el `canvas`:

```html
<canvas id="gameCanvas" width="900" height="520"></canvas>
```

Desde JavaScript accederemos a este elemento usando su identificador `gameCanvas`.

También hemos cargado varios ficheros JavaScript:

```html
<script src="js/config.js" defer></script>
<script src="js/background.js" defer></script>
<script src="js/trench.js" defer></script>
<script src="js/main.js" defer></script>
```

El orden es importante.

Primero cargamos la configuración general, después las funciones que dibujan el fondo, después las funciones de la trinchera y al final el fichero principal.

El fichero `main.js` debe ir al final porque será el encargado de iniciar el bucle de animación y utilizará funciones definidas en los otros ficheros.

## Un diseño oscuro para una escena arcade

Antes de empezar con JavaScript, vamos a preparar el aspecto visual de la página.

Queremos una interfaz oscura, sencilla y con cierto aire de recreativa clásica. La parte más importante será el `canvas`, pero el panel lateral nos ayudará a mostrar el estado de la escena, los controles y la mecánica principal.

Crea un archivo llamado `retro-starfighter-trench-run.css` y añade el siguiente código:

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

La página queda organizada con `grid`:

```css
.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 20px;
  align-items: start;
}
```

La primera columna contiene el `canvas`.

La segunda columna contiene el panel lateral.

También hemos añadido una media query:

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

De esta forma, cuando la pantalla sea más estrecha, el panel lateral pasará debajo del `canvas`.

Por último, el `canvas` tiene un fondo muy oscuro porque sobre él dibujaremos la escena espacial.

## Organizar el JavaScript en varios ficheros

En otras prácticas hemos trabajado con un único archivo JavaScript.

En esta escena, el código va a crecer bastante. Tendremos funciones para dibujar el fondo, funciones para dibujar la trinchera, funciones para mover la nave, funciones para crear obstáculos y un bucle principal de animación.

Para que el proyecto sea más fácil de entender, vamos a separar el JavaScript en varios ficheros.

Crea una carpeta llamada `js` con esta estructura inicial:

```text
js/
  config.js
  background.js
  trench.js
  main.js
```

Cada fichero tendrá una responsabilidad concreta.

```text
config.js      → referencias generales y variables compartidas
background.js  → fondo espacial, estrellas, planeta y flota lejana
trench.js      → trinchera, paredes, paneles y líneas de profundidad
main.js        → bucle principal de animación
```

Más adelante añadiremos nuevos ficheros:

```text
player.js      → nave del jugador
obstacles.js   → obstáculos de la trinchera
```

De momento no los necesitamos todavía.

Esta organización nos permite trabajar por partes. Si queremos modificar el fondo, iremos a `background.js`. Si queremos modificar la trinchera, iremos a `trench.js`. Si queremos revisar el bucle principal, iremos a `main.js`.

Es importante recordar que no estamos usando módulos JavaScript. No utilizaremos `import` ni `export`.

Simplemente cargaremos varios ficheros con etiquetas `script` en el HTML:

```html
<script src="js/config.js" defer></script>
<script src="js/background.js" defer></script>
<script src="js/trench.js" defer></script>
<script src="js/main.js" defer></script>
```

Como los ficheros se cargan en orden, `main.js` debe aparecer al final.

Si `main.js` se cargase antes que `background.js` o `trench.js`, intentaría llamar a funciones que todavía no existen y la escena no funcionaría correctamente.

## Preparar la configuración general

Vamos a empezar creando el primer fichero JavaScript de la práctica.

Este fichero tendrá las referencias principales del programa y algunas variables compartidas por el resto de archivos.

Crea un archivo llamado `config.js` dentro de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  main.js
```

Añade este código en `js/config.js`:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;

const starLimitY = 350;
const trenchHorizonY = 150;
```

Lo primero que hacemos es obtener el `canvas`:

```js
const canvas = document.getElementById("gameCanvas");
```

Después obtenemos su contexto de dibujo 2D:

```js
const ctx = canvas.getContext("2d");
```

La variable `ctx` será la que utilizaremos para dibujar dentro del `canvas`.

También obtenemos el elemento del panel lateral donde mostraremos mensajes sobre el estado de la escena:

```js
const stateText = document.getElementById("state");
```

Más adelante podremos modificar su contenido para indicar si la nave está volando, si ha chocado o si la escena se ha reiniciado.

La variable `animationId` nos permitirá guardar la referencia al bucle de animación:

```js
let animationId = null;
```

La variable `time` funcionará como un contador de frames:

```js
let time = 0;
```

En cada vuelta del bucle principal aumentaremos su valor. Nos servirá para animar elementos de la escena, como el parpadeo de las estrellas o el movimiento de las líneas de la trinchera.

También definimos dos constantes importantes:

```js
const starLimitY = 350;
const trenchHorizonY = 150;
```

La constante `starLimitY` indica hasta qué altura vertical pueden aparecer las estrellas. No representa exactamente el horizonte de la trinchera, sino el límite visual del fondo espacial.

La constante `trenchHorizonY` se usará como referencia para construir la geometría de la trinchera.

Separar estos dos valores nos da más control sobre la escena:

* podemos hacer que las estrellas ocupen más espacio vertical
* podemos mantener la trinchera con su propia perspectiva
* evitamos que el fondo y la trinchera dependan del mismo valor

De momento, si abrimos la página no veremos nada nuevo. Solo hemos preparado las variables que usarán los demás ficheros.

## Crear el bucle principal de animación

Ahora vamos a crear el fichero encargado de coordinar la escena.

Este fichero será `main.js` y contendrá el bucle principal de animación. Desde aquí llamaremos más adelante a las funciones que dibujan el fondo, la trinchera, la nave y los obstáculos.

Crea un archivo llamado `main.js` dentro de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  main.js
```

Añade este código en `js/main.js`:

```js
function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function update() {
  time++;
}

function drawScene() {
  clearCanvas();

  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}

gameLoop();
```

La función `clearCanvas()` limpia todo el contenido del `canvas`:

```js
function clearCanvas() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}
```

Esto es importante porque, en una animación, no queremos que los dibujos anteriores se acumulen sobre los nuevos.

La función `update()` actualizará el estado de la escena:

```js
function update() {
  time++;
}
```

De momento solo aumenta la variable `time`, que hemos definido en `config.js`.

Más adelante, esta función también podrá actualizar la posición de la nave, los obstáculos y otros elementos del juego.

La función `drawScene()` dibuja todos los elementos visibles:

```js
function drawScene() {
  clearCanvas();

  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}
```

Ahora mismo solo limpiamos el `canvas` y dibujamos un fondo oscuro.

El bucle principal está en `gameLoop()`:

```js
function gameLoop() {
  update();
  drawScene();

  animationId = requestAnimationFrame(gameLoop);
}
```

En cada vuelta del bucle hacemos tres cosas:

1. Actualizar el estado de la escena.
2. Dibujar la escena.
3. Pedir al navegador que vuelva a ejecutar el bucle en el siguiente frame.

La llamada a `requestAnimationFrame()` permite que el navegador ejecute la animación de forma fluida.

Por último, iniciamos el bucle:

```js
gameLoop();
```

Si todo está bien conectado, al abrir la página deberías ver el `canvas` con un fondo oscuro.

Todavía no hay estrellas, trinchera ni nave. Pero ya tenemos la estructura que mantendrá viva la escena.

## Dibujar un fondo espacial estático

Ahora vamos a crear el fondo espacial de la escena.

El fondo estará formado por:

* estrellas estáticas con un pequeño parpadeo
* un planeta decorativo en la parte derecha
* una pequeña flota enemiga lejana en la parte izquierda

Estos elementos no participarán en la mecánica del juego. Forman parte del decorado y ayudan a crear una escena con más escala y más sensación de amenaza.

La sensación de velocidad no vendrá del fondo espacial. Vendrá de la trinchera, que dibujaremos más adelante.

Crea un archivo llamado `background.js` dentro de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  main.js
```

Añade este código en `js/background.js`:

```js
const stars = [];

for (let i = 0; i < 90; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * starLimitY,
    size: Math.random() * 1.8 + 0.4,
    phase: Math.random() * Math.PI * 2,
    twinkleSpeed: Math.random() * 0.04 + 0.01
  });
}

function drawSpaceBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawStars();
  drawPlanet();
  drawEnemyFleet();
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
```

Ahora modificamos `drawScene()` en `js/main.js`.

Sustituye esta versión:

```js
function drawScene() {
  clearCanvas();

  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}
```

por esta:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
}
```

La función `drawSpaceBackground()` se encarga de pintar el fondo completo:

```js
function drawSpaceBackground() {
  ctx.fillStyle = "#02040c";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawStars();
  drawPlanet();
  drawEnemyFleet();
}
```

Primero pinta el fondo oscuro. Después dibuja las estrellas, el planeta y la flota enemiga.

Las estrellas se crean al principio del archivo:

```js
const stars = [];

for (let i = 0; i < 90; i++) {
  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * starLimitY,
    size: Math.random() * 1.8 + 0.4,
    phase: Math.random() * Math.PI * 2,
    twinkleSpeed: Math.random() * 0.04 + 0.01
  });
}
```

Cada estrella tiene una posición, un tamaño, una fase inicial y una velocidad de parpadeo.

El parpadeo se consigue dentro de `drawStars()`:

```js
const alpha = 0.35 + Math.sin(time * star.twinkleSpeed + star.phase) * 0.3;
```

La variable `time`, definida en `config.js`, cambia en cada frame. Gracias a eso, la opacidad de cada estrella varía suavemente.

El planeta y la flota enemiga son elementos decorativos. No se mueven y no afectan a la mecánica del juego.

Si todo está bien conectado, al abrir la página deberías ver:

* un fondo espacial oscuro
* estrellas que parpadean suavemente
* un planeta en la parte derecha
* una flota enemiga lejana en la parte izquierda

Todavía no hay trinchera ni sensación de velocidad. Eso lo construiremos en la siguiente sección.

## Dibujar una trinchera wireframe en forma de canal

Ahora vamos a dibujar la trinchera por la que avanzará la nave.

La trinchera no será una imagen ni un modelo 3D. La construiremos con polígonos y líneas dibujadas sobre el `canvas`.

Queremos conseguir varias cosas:

* Que parezca un canal o surco.
* Que tenga paredes laterales.
* Que exista una superficie exterior alrededor.
* Que las líneas salgan del `canvas` para dar sensación de estar dentro.
* Que algunas líneas se desplacen hacia el jugador para simular velocidad.

Crea un archivo llamado `trench.js` dentro de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  main.js
```

Añade este código en `js/trench.js`:

```js
const trench = {
  horizonY: trenchHorizonY,
  innerTopY: trenchHorizonY + 216,

  visibleBottomY: canvas.height,
  renderBottomY: canvas.height + 110,

  innerFarWidth: 95,
  innerNearWidth: 430,

  outerFarWidth: 170,
  outerNearWidth: 1380,

  wallFarHeight: 30,
  wallNearHeight: 190,

  lineSpacing: 32,
  speed: 0.8,
};

function lerp(a, b, t) {
  return a + (b - a) * t;
}

function getTrenchSlice(innerY) {
  const centerX = canvas.width / 2;

  const rawT =
    (innerY - trench.innerTopY) / (trench.renderBottomY - trench.innerTopY);

  const t = Math.max(0, Math.min(1, rawT));

  const innerWidth =
    trench.innerFarWidth + (trench.innerNearWidth - trench.innerFarWidth) * t;

  const outerWidth =
    trench.outerFarWidth + (trench.outerNearWidth - trench.outerFarWidth) * t;

  const wallHeight =
    trench.wallFarHeight + (trench.wallNearHeight - trench.wallFarHeight) * t;

  return {
    innerY: innerY,
    outerY: innerY - wallHeight,
    outerLeft: centerX - outerWidth / 2,
    innerLeft: centerX - innerWidth / 2,
    innerRight: centerX + innerWidth / 2,
    outerRight: centerX + outerWidth / 2
  };
}

function drawFarTrench() {
  const centerX = canvas.width / 2;

  const topY = starLimitY - 7;
  const bottomY = trench.innerTopY;

  const topInnerWidth = 60;
  const bottomInnerWidth = trench.innerFarWidth;

  const topOuterWidth = 115;
  const bottomOuterWidth = trench.outerFarWidth;

  const topWallHeight = 12;
  const bottomWallHeight = trench.wallFarHeight;

  const top = {
    innerY: topY,
    outerY: topY - topWallHeight,
    innerLeft: centerX - topInnerWidth / 2,
    innerRight: centerX + topInnerWidth / 2,
    outerLeft: centerX - topOuterWidth / 2,
    outerRight: centerX + topOuterWidth / 2
  };

  const bottom = {
    innerY: bottomY,
    outerY: bottomY - bottomWallHeight,
    innerLeft: centerX - bottomInnerWidth / 2,
    innerRight: centerX + bottomInnerWidth / 2,
    outerLeft: centerX - bottomOuterWidth / 2,
    outerRight: centerX + bottomOuterWidth / 2
  };

  ctx.save();

  ctx.fillStyle = "rgba(5, 13, 26, 0.68)";

  ctx.beginPath();
  ctx.moveTo(top.innerLeft, top.innerY);
  ctx.lineTo(top.innerRight, top.innerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "rgba(7, 18, 34, 0.58)";

  ctx.beginPath();
  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(top.innerLeft, top.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.lineTo(bottom.outerLeft, bottom.outerY);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(top.innerRight, top.innerY);
  ctx.lineTo(top.outerRight, top.outerY);
  ctx.lineTo(bottom.outerRight, bottom.outerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.38)";
  ctx.lineWidth = 1.4;

  ctx.beginPath();

  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(bottom.outerLeft, bottom.outerY);

  ctx.moveTo(top.innerLeft, top.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);

  ctx.moveTo(top.innerRight, top.innerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);

  ctx.moveTo(top.outerRight, top.outerY);
  ctx.lineTo(bottom.outerRight, bottom.outerY);

  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(top.innerLeft, top.innerY);
  ctx.lineTo(top.innerRight, top.innerY);
  ctx.lineTo(top.outerRight, top.outerY);

  ctx.stroke();

  ctx.restore();
}

function drawTrenchSurfaces() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  ctx.save();

  ctx.fillStyle = "rgba(7, 18, 34, 0.92)";
  ctx.beginPath();
  ctx.moveTo(top.innerLeft, top.innerY);
  ctx.lineTo(top.innerRight, top.innerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "rgba(8, 24, 45, 0.82)";
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(top.innerLeft, top.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.lineTo(bottom.outerLeft, bottom.outerY);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(top.innerRight, top.innerY);
  ctx.lineTo(top.outerRight, top.outerY);
  ctx.lineTo(bottom.outerRight, bottom.outerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

function drawOuterSurfacePanels() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.28)";
  ctx.lineWidth = 1.1;

  for (let i = 1; i <= 4; i++) {
    const offset = i * 90;

    ctx.beginPath();
    ctx.moveTo(top.outerLeft - offset * 0.25, top.outerY + 6);
    ctx.lineTo(bottom.outerLeft - offset, bottom.outerY);
    ctx.stroke();
  }

  for (let i = 1; i <= 4; i++) {
    const offset = i * 90;

    ctx.beginPath();
    ctx.moveTo(top.outerRight + offset * 0.25, top.outerY + 6);
    ctx.lineTo(bottom.outerRight + offset, bottom.outerY);
    ctx.stroke();
  }

  for (
    let innerY = trench.innerTopY + 20;
    innerY < trench.renderBottomY;
    innerY += trench.lineSpacing * 2
  ) {
    const slice = getTrenchSlice(innerY);

    ctx.beginPath();

    ctx.moveTo(slice.outerLeft - 360, slice.outerY);
    ctx.lineTo(slice.outerLeft, slice.outerY);

    ctx.moveTo(slice.outerRight, slice.outerY);
    ctx.lineTo(slice.outerRight + 360, slice.outerY);

    ctx.stroke();
  }

  ctx.restore();
}

function drawTrenchSidePanels() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  const divisions = 3;

  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.34)";
  ctx.lineWidth = 1.1;

  for (let i = 1; i <= divisions; i++) {
    const p = i / (divisions + 1);

    const leftTopX = lerp(top.outerLeft, top.innerLeft, p);
    const leftTopY = lerp(top.outerY, top.innerY, p);
    const leftBottomX = lerp(bottom.outerLeft, bottom.innerLeft, p);
    const leftBottomY = lerp(bottom.outerY, bottom.innerY, p);

    ctx.beginPath();
    ctx.moveTo(leftTopX, leftTopY);
    ctx.lineTo(leftBottomX, leftBottomY);
    ctx.stroke();

    const rightTopX = lerp(top.innerRight, top.outerRight, p);
    const rightTopY = lerp(top.innerY, top.outerY, p);
    const rightBottomX = lerp(bottom.innerRight, bottom.outerRight, p);
    const rightBottomY = lerp(bottom.innerY, bottom.outerY, p);

    ctx.beginPath();
    ctx.moveTo(rightTopX, rightTopY);
    ctx.lineTo(rightBottomX, rightBottomY);
    ctx.stroke();
  }

  ctx.restore();
}

function drawTrenchDepthLines(offset) {
  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.78)";
  ctx.lineWidth = 1.5;

  for (
    let innerY = trench.innerTopY + offset;
    innerY < trench.renderBottomY;
    innerY += trench.lineSpacing
  ) {
    const slice = getTrenchSlice(innerY);

    ctx.beginPath();

    ctx.moveTo(slice.innerLeft, slice.innerY);
    ctx.lineTo(slice.innerRight, slice.innerY);

    ctx.moveTo(slice.outerLeft, slice.outerY);
    ctx.lineTo(slice.innerLeft, slice.innerY);

    ctx.moveTo(slice.innerRight, slice.innerY);
    ctx.lineTo(slice.outerRight, slice.outerY);

    ctx.stroke();
  }

  ctx.restore();
}

function drawTrenchEdges() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  ctx.save();

  ctx.strokeStyle = "#42d9ff";
  ctx.lineWidth = 2.2;

  ctx.beginPath();

  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(bottom.outerLeft, bottom.outerY);

  ctx.moveTo(top.outerRight, top.outerY);
  ctx.lineTo(bottom.outerRight, bottom.outerY);

  ctx.moveTo(top.innerLeft, top.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);

  ctx.moveTo(top.innerRight, top.innerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);

  ctx.stroke();

  ctx.strokeStyle = "rgba(140, 220, 255, 0.55)";
  ctx.lineWidth = 1.6;
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(top.innerLeft, top.innerY);
  ctx.lineTo(top.innerRight, top.innerY);
  ctx.lineTo(top.outerRight, top.outerY);
  ctx.stroke();

  ctx.restore();
}

function drawTrench() {
  const offset = (time * trench.speed) % trench.lineSpacing;

  drawFarTrench();
  drawTrenchSurfaces();
  drawOuterSurfacePanels();
  drawTrenchSidePanels();
  drawTrenchDepthLines(offset);
  drawTrenchEdges();
}
```

Ahora modificamos `drawScene()` en `js/main.js`.

Sustituye esta versión:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
}
```

por esta:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
}
```

Con esto, el fichero `main.js` queda encargado de coordinar el orden de dibujo:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
}
```

Primero se dibuja el fondo espacial.

Después se dibuja la trinchera encima.

Este orden es importante porque la trinchera debe aparecer delante del fondo.

### Cómo se construye la trinchera

La configuración principal está en el objeto `trench`:

```js
const trench = {
  horizonY: trenchHorizonY,
  innerTopY: trenchHorizonY + 216,

  visibleBottomY: canvas.height,
  renderBottomY: canvas.height + 110,

  innerFarWidth: 95,
  innerNearWidth: 430,

  outerFarWidth: 170,
  outerNearWidth: 1380,

  wallFarHeight: 30,
  wallNearHeight: 190,

  lineSpacing: 32,
  speed: 0.8,
};
```

Hay dos valores importantes para entender la escena.

El primero es `innerTopY`:

```js
innerTopY: trenchHorizonY + 216,
```

Este valor indica dónde empieza la parte principal de la trinchera.

El segundo es `renderBottomY`:

```js
renderBottomY: canvas.height + 110,
```

La trinchera no termina justo en el borde inferior del `canvas`. La dibujamos un poco más abajo.

Esto hace que las líneas se salgan del `canvas` y da más sensación de estar dentro de la trinchera.

### Calcular una sección de la trinchera

La función `getTrenchSlice()` calcula cómo es la trinchera en una altura concreta:

```js
function getTrenchSlice(innerY) {
  const centerX = canvas.width / 2;

  const rawT =
    (innerY - trench.innerTopY) / (trench.renderBottomY - trench.innerTopY);

  const t = Math.max(0, Math.min(1, rawT));

  const innerWidth =
    trench.innerFarWidth + (trench.innerNearWidth - trench.innerFarWidth) * t;

  const outerWidth =
    trench.outerFarWidth + (trench.outerNearWidth - trench.outerFarWidth) * t;

  const wallHeight =
    trench.wallFarHeight + (trench.wallNearHeight - trench.wallFarHeight) * t;

  return {
    innerY: innerY,
    outerY: innerY - wallHeight,
    outerLeft: centerX - outerWidth / 2,
    innerLeft: centerX - innerWidth / 2,
    innerRight: centerX + innerWidth / 2,
    outerRight: centerX + outerWidth / 2
  };
}
```

Esta función devuelve cuatro posiciones horizontales:

* `outerLeft`
* `innerLeft`
* `innerRight`
* `outerRight`

Con ellas podemos dibujar:

* la superficie exterior izquierda
* la pared izquierda
* el suelo central
* la pared derecha
* la superficie exterior derecha

El valor `t` representa la cercanía al jugador:

* si `t` está cerca de `0`, la sección está lejos
* si `t` está cerca de `1`, la sección está cerca

Por eso las anchuras y la altura de las paredes crecen al acercarse al jugador.

### Dibujar las superficies

La función `drawTrenchSurfaces()` dibuja las tres superficies principales:

* suelo central
* pared izquierda
* pared derecha

```js
function drawTrenchSurfaces() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  ctx.save();

  ctx.fillStyle = "rgba(7, 18, 34, 0.92)";
  ctx.beginPath();
  ctx.moveTo(top.innerLeft, top.innerY);
  ctx.lineTo(top.innerRight, top.innerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "rgba(8, 24, 45, 0.82)";
  ctx.beginPath();
  ctx.moveTo(top.outerLeft, top.outerY);
  ctx.lineTo(top.innerLeft, top.innerY);
  ctx.lineTo(bottom.innerLeft, bottom.innerY);
  ctx.lineTo(bottom.outerLeft, bottom.outerY);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(top.innerRight, top.innerY);
  ctx.lineTo(top.outerRight, top.outerY);
  ctx.lineTo(bottom.outerRight, bottom.outerY);
  ctx.lineTo(bottom.innerRight, bottom.innerY);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}
```

Aunque los colores son oscuros, estas superficies ayudan a que la trinchera no sea solo un conjunto de líneas.

### Dibujar la superficie exterior

La función `drawOuterSurfacePanels()` añade líneas fuera de la trinchera:

```js
function drawOuterSurfacePanels() {
  const top = getTrenchSlice(trench.innerTopY);
  const bottom = getTrenchSlice(trench.renderBottomY);

  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.28)";
  ctx.lineWidth = 1.1;

  for (let i = 1; i <= 4; i++) {
    const offset = i * 90;

    ctx.beginPath();
    ctx.moveTo(top.outerLeft - offset * 0.25, top.outerY + 6);
    ctx.lineTo(bottom.outerLeft - offset, bottom.outerY);
    ctx.stroke();
  }

  for (let i = 1; i <= 4; i++) {
    const offset = i * 90;

    ctx.beginPath();
    ctx.moveTo(top.outerRight + offset * 0.25, top.outerY + 6);
    ctx.lineTo(bottom.outerRight + offset, bottom.outerY);
    ctx.stroke();
  }

  for (
    let innerY = trench.innerTopY + 20;
    innerY < trench.renderBottomY;
    innerY += trench.lineSpacing * 2
  ) {
    const slice = getTrenchSlice(innerY);

    ctx.beginPath();

    ctx.moveTo(slice.outerLeft - 360, slice.outerY);
    ctx.lineTo(slice.outerLeft, slice.outerY);

    ctx.moveTo(slice.outerRight, slice.outerY);
    ctx.lineTo(slice.outerRight + 360, slice.outerY);

    ctx.stroke();
  }

  ctx.restore();
}
```

Estas líneas hacen que se entienda mejor que la trinchera está excavada en una superficie mayor.

### Dibujar las líneas de avance

La función `drawTrenchDepthLines()` dibuja cortes transversales de la trinchera:

```js
function drawTrenchDepthLines(offset) {
  ctx.save();

  ctx.strokeStyle = "rgba(66, 217, 255, 0.78)";
  ctx.lineWidth = 1.5;

  for (
    let innerY = trench.innerTopY + offset;
    innerY < trench.renderBottomY;
    innerY += trench.lineSpacing
  ) {
    const slice = getTrenchSlice(innerY);

    ctx.beginPath();

    ctx.moveTo(slice.innerLeft, slice.innerY);
    ctx.lineTo(slice.innerRight, slice.innerY);

    ctx.moveTo(slice.outerLeft, slice.outerY);
    ctx.lineTo(slice.innerLeft, slice.innerY);

    ctx.moveTo(slice.innerRight, slice.innerY);
    ctx.lineTo(slice.outerRight, slice.outerY);

    ctx.stroke();
  }

  ctx.restore();
}
```

Estas líneas se desplazan gracias al valor `offset`:

```js
const offset = (time * trench.speed) % trench.lineSpacing;
```

Como `time` aumenta en cada frame, el `offset` cambia continuamente.

Esto crea la sensación de que la trinchera avanza hacia el jugador.

### Dibujar todos los elementos de la trinchera

La función `drawTrench()` agrupa todas las funciones anteriores:

```js
function drawTrench() {
  const offset = (time * trench.speed) % trench.lineSpacing;

  drawFarTrench();
  drawTrenchSurfaces();
  drawOuterSurfacePanels();
  drawTrenchSidePanels();
  drawTrenchDepthLines(offset);
  drawTrenchEdges();
}
```

El orden es importante:

1. Primero se dibuja la trinchera lejana.
2. Después se dibujan las superficies principales.
3. Después se añaden los paneles exteriores.
4. Después se añaden los paneles laterales.
5. Después se dibujan las líneas de avance.
6. Por último, se remarcan los bordes principales.

Si todo está bien conectado, al abrir la página deberías ver una trinchera wireframe con sensación de profundidad y movimiento.

La escena ya empieza a parecer un vuelo retro por una estructura espacial.

## Crear la nave del jugador

Ahora vamos a crear la nave del jugador.

La nave estará situada cerca de la parte inferior del `canvas`, como si la cámara estuviera colocada detrás de ella. De momento no se moverá. Primero queremos dibujarla y comprobar que encaja bien dentro de la trinchera.

Para mantener el código ordenado, crearemos un nuevo fichero JavaScript.

Actualiza la estructura de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  player.js
  main.js
```

Ahora modifica el archivo `retro-starfighter-trench-run.html` y añade `player.js` antes de `main.js`:

```html
<script src="js/config.js" defer></script>
<script src="js/background.js" defer></script>
<script src="js/trench.js" defer></script>
<script src="js/player.js" defer></script>
<script src="js/main.js" defer></script>
```

Es importante que `player.js` se cargue antes que `main.js`, porque `main.js` llamará a funciones definidas en `player.js`.

Crea el archivo `js/player.js` y añade este código:

```js
const player = {
  x: canvas.width / 2,
  y: canvas.height - 95,
  width: 92,
  height: 58,
  roll: 0
};

function drawPlayer() {
  drawStarfighter(player.x, player.y, player.width, player.height, player.roll);
}

function drawStarfighter(x, y, width, height, roll) {
  ctx.save();

  ctx.translate(x, y);
  ctx.rotate(roll);

  drawEngineGlow(width, height);
  drawShipBody(width, height);
  drawShipWings(width, height);
  drawShipEngines(width, height);
  drawShipCockpit(width, height);

  ctx.restore();
}

function drawEngineGlow(width, height) {
  const flameSize = 8 + Math.sin(time * 0.25) * 3;

  ctx.save();

  ctx.globalAlpha = 0.75;
  ctx.fillStyle = "rgba(255, 130, 60, 0.65)";

  ctx.beginPath();
  ctx.moveTo(-width * 0.22, height * 0.28);
  ctx.lineTo(-width * 0.15, height * 0.28 + flameSize);
  ctx.lineTo(-width * 0.08, height * 0.28);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(width * 0.08, height * 0.28);
  ctx.lineTo(width * 0.15, height * 0.28 + flameSize);
  ctx.lineTo(width * 0.22, height * 0.28);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

function drawShipBody(width, height) {
  ctx.fillStyle = "#d8e4f2";
  ctx.strokeStyle = "#6f8fb8";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(0, -height * 0.48);
  ctx.lineTo(width * 0.16, height * 0.18);
  ctx.lineTo(0, height * 0.38);
  ctx.lineTo(-width * 0.16, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();
}

function drawShipWings(width, height) {
  ctx.fillStyle = "#c4d3e5";
  ctx.strokeStyle = "#6f8fb8";
  ctx.lineWidth = 2;

  // Ala superior izquierda
  ctx.beginPath();
  ctx.moveTo(-width * 0.08, -height * 0.08);
  ctx.lineTo(-width * 0.48, -height * 0.38);
  ctx.lineTo(-width * 0.36, -height * 0.18);
  ctx.lineTo(-width * 0.12, height * 0.06);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  // Ala inferior izquierda
  ctx.beginPath();
  ctx.moveTo(-width * 0.11, height * 0.1);
  ctx.lineTo(-width * 0.5, height * 0.34);
  ctx.lineTo(-width * 0.34, height * 0.38);
  ctx.lineTo(-width * 0.08, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  // Ala superior derecha
  ctx.beginPath();
  ctx.moveTo(width * 0.08, -height * 0.08);
  ctx.lineTo(width * 0.48, -height * 0.38);
  ctx.lineTo(width * 0.36, -height * 0.18);
  ctx.lineTo(width * 0.12, height * 0.06);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  // Ala inferior derecha
  ctx.beginPath();
  ctx.moveTo(width * 0.11, height * 0.1);
  ctx.lineTo(width * 0.5, height * 0.34);
  ctx.lineTo(width * 0.34, height * 0.38);
  ctx.lineTo(width * 0.08, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  // Cañones en las puntas
  ctx.strokeStyle = "#e8f3ff";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(-width * 0.48, -height * 0.38);
  ctx.lineTo(-width * 0.58, -height * 0.45);

  ctx.moveTo(width * 0.48, -height * 0.38);
  ctx.lineTo(width * 0.58, -height * 0.45);

  ctx.moveTo(-width * 0.5, height * 0.34);
  ctx.lineTo(-width * 0.6, height * 0.4);

  ctx.moveTo(width * 0.5, height * 0.34);
  ctx.lineTo(width * 0.6, height * 0.4);

  ctx.stroke();
}

function drawShipEngines(width, height) {
  ctx.fillStyle = "#6f7f95";
  ctx.strokeStyle = "#e8f3ff";
  ctx.lineWidth = 1.5;

  const engines = [
    [-width * 0.24, -height * 0.12],
    [width * 0.24, -height * 0.12],
    [-width * 0.24, height * 0.18],
    [width * 0.24, height * 0.18]
  ];

  for (const [engineX, engineY] of engines) {
    ctx.beginPath();
    ctx.ellipse(engineX, engineY, 7, 5, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
  }
}

function drawShipCockpit(width, height) {
  ctx.fillStyle = "#15263d";
  ctx.strokeStyle = "#8fd3ff";
  ctx.lineWidth = 1.5;

  ctx.beginPath();
  ctx.ellipse(0, -height * 0.12, width * 0.08, height * 0.18, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
}
```

La nave se define con este objeto:

```js
const player = {
  x: canvas.width / 2,
  y: canvas.height - 95,
  width: 92,
  height: 58,
  roll: 0
};
```

La posición `x` coloca la nave en el centro horizontal del `canvas`.

La posición `y` la coloca cerca de la parte inferior de la pantalla.

La propiedad `roll` representará más adelante la inclinación lateral de la nave.

La función `drawPlayer()` se encargará de dibujar la nave:

```js
function drawPlayer() {
  drawStarfighter(player.x, player.y, player.width, player.height, player.roll);
}
```

Dentro de `drawStarfighter()` usamos varias funciones más pequeñas:

```js
drawEngineGlow(width, height);
drawShipBody(width, height);
drawShipWings(width, height);
drawShipEngines(width, height);
drawShipCockpit(width, height);
```

Esto nos permite dividir el dibujo en partes:

* brillo de motores
* cuerpo central
* alas
* motores
* cabina

También usamos `ctx.save()` y `ctx.restore()` para que las transformaciones de la nave no afecten al resto de la escena:

```js
ctx.save();

ctx.translate(x, y);
ctx.rotate(roll);

// dibujo de la nave

ctx.restore();
```

Con `translate(x, y)` movemos el origen del dibujo a la posición de la nave.

Con `rotate(roll)` podremos inclinar la nave cuando se mueva.

Ahora modificamos `drawScene()` en `js/main.js`.

Sustituye esta versión:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
}
```

por esta:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawPlayer();
}
```

El orden vuelve a ser importante:

1. Primero dibujamos el fondo.
2. Después dibujamos la trinchera.
3. Por último dibujamos la nave.

Si todo está bien conectado, al abrir la página deberías ver la nave en la parte inferior del `canvas`, colocada dentro de la trinchera.

Todavía no se puede mover, pero ya tenemos al jugador en escena.

## Mover la nave dentro de la zona de vuelo

Ahora que ya tenemos dibujada la nave, vamos a permitir que el jugador la mueva.

La nave podrá desplazarse en cuatro direcciones:

* izquierda
* derecha
* arriba
* abajo

Pero no podrá moverse libremente por todo el `canvas`.

Como queremos simular una cámara situada detrás de la nave, el movimiento estará limitado a una zona cercana a la parte inferior de la pantalla.

Actualiza el objeto `player` en `js/player.js`:

```js
const player = {
  x: canvas.width / 2,
  y: canvas.height - 95,
  width: 92,
  height: 58,
  speed: 4.2,
  vx: 0,
  vy: 0,
  roll: 0
};
```

Hemos añadido tres propiedades nuevas:

* `speed`: velocidad de movimiento
* `vx`: velocidad horizontal
* `vy`: velocidad vertical

Ahora añadimos un objeto para guardar el estado de las teclas:

```js
const keys = {
  left: false,
  right: false,
  up: false,
  down: false
};
```

Después añadimos los eventos de teclado:

```js
document.addEventListener("keydown", function (event) {
  if (event.key === "ArrowLeft" || event.key.toLowerCase() === "a") {
    keys.left = true;
  }

  if (event.key === "ArrowRight" || event.key.toLowerCase() === "d") {
    keys.right = true;
  }

  if (event.key === "ArrowUp" || event.key.toLowerCase() === "w") {
    keys.up = true;
  }

  if (event.key === "ArrowDown" || event.key.toLowerCase() === "s") {
    keys.down = true;
  }
});

document.addEventListener("keyup", function (event) {
  if (event.key === "ArrowLeft" || event.key.toLowerCase() === "a") {
    keys.left = false;
  }

  if (event.key === "ArrowRight" || event.key.toLowerCase() === "d") {
    keys.right = false;
  }

  if (event.key === "ArrowUp" || event.key.toLowerCase() === "w") {
    keys.up = false;
  }

  if (event.key === "ArrowDown" || event.key.toLowerCase() === "s") {
    keys.down = false;
  }
});
```

Con `keydown` marcamos una tecla como pulsada.

Con `keyup` la volvemos a marcar como no pulsada.

Esto nos permite mantener un movimiento continuo mientras el jugador mantiene una tecla presionada.

Ahora añadimos una función para actualizar la nave:

```js
function updatePlayer() {
  player.vx = 0;
  player.vy = 0;

  if (keys.left) {
    player.vx = -player.speed;
  }

  if (keys.right) {
    player.vx = player.speed;
  }

  if (keys.up) {
    player.vy = -player.speed;
  }

  if (keys.down) {
    player.vy = player.speed;
  }

  player.x += player.vx;
  player.y += player.vy;

  limitPlayerMovement();
  updatePlayerRoll();
}
```

Primero ponemos `vx` y `vy` a cero.

Después comprobamos qué teclas están pulsadas y calculamos la velocidad horizontal y vertical.

Finalmente actualizamos la posición de la nave:

```js
player.x += player.vx;
player.y += player.vy;
```

### Limitar la zona de vuelo

Ahora añadimos la función que impide que la nave se salga de su zona permitida:

```js
function limitPlayerMovement() {
  const limits = {
    minX: canvas.width * 0.26,
    maxX: canvas.width * 0.74,
    minY: canvas.height * 0.66,
    maxY: canvas.height * 0.88
  };

  player.x = Math.max(limits.minX, Math.min(limits.maxX, player.x));
  player.y = Math.max(limits.minY, Math.min(limits.maxY, player.y));
}
```

Estos límites hacen que la nave pueda moverse, pero sin romper la perspectiva de la escena.

Si la nave pudiera subir hasta el horizonte o bajar fuera del `canvas`, la cámara dejaría de parecer una cámara situada detrás del jugador.

### Inclinar la nave al moverse

Para que la nave no parezca rígida, vamos a inclinarla ligeramente cuando se mueve hacia los lados.

Añade esta función:

```js
function updatePlayerRoll() {
  const targetRoll = player.vx * 0.035;

  player.roll += (targetRoll - player.roll) * 0.16;
}
```

La idea es sencilla:

* si la nave va hacia la izquierda, se inclina hacia la izquierda
* si va hacia la derecha, se inclina hacia la derecha
* si no se mueve, vuelve poco a poco a su posición normal

No cambiamos el valor de `roll` de golpe. Lo acercamos suavemente a `targetRoll`:

```js
player.roll += (targetRoll - player.roll) * 0.16;
```

Esto hace que la animación sea más natural.

### Actualizar el bucle principal

Ahora modificamos la función `update()` en `js/main.js`.

Sustituye esta versión:

```js
function update() {
  time++;
}
```

por esta:

```js
function update() {
  time++;
  updatePlayer();
}
```

De esta forma, la nave actualizará su posición en cada frame.

El archivo `js/player.js` queda así:

```js
const player = {
  x: canvas.width / 2,
  y: canvas.height - 95,
  width: 92,
  height: 58,
  speed: 4.2,
  vx: 0,
  vy: 0,
  roll: 0
};

const keys = {
  left: false,
  right: false,
  up: false,
  down: false
};

document.addEventListener("keydown", function (event) {
  if (event.key === "ArrowLeft" || event.key.toLowerCase() === "a") {
    keys.left = true;
  }

  if (event.key === "ArrowRight" || event.key.toLowerCase() === "d") {
    keys.right = true;
  }

  if (event.key === "ArrowUp" || event.key.toLowerCase() === "w") {
    keys.up = true;
  }

  if (event.key === "ArrowDown" || event.key.toLowerCase() === "s") {
    keys.down = true;
  }
});

document.addEventListener("keyup", function (event) {
  if (event.key === "ArrowLeft" || event.key.toLowerCase() === "a") {
    keys.left = false;
  }

  if (event.key === "ArrowRight" || event.key.toLowerCase() === "d") {
    keys.right = false;
  }

  if (event.key === "ArrowUp" || event.key.toLowerCase() === "w") {
    keys.up = false;
  }

  if (event.key === "ArrowDown" || event.key.toLowerCase() === "s") {
    keys.down = false;
  }
});

function updatePlayer() {
  player.vx = 0;
  player.vy = 0;

  if (keys.left) {
    player.vx = -player.speed;
  }

  if (keys.right) {
    player.vx = player.speed;
  }

  if (keys.up) {
    player.vy = -player.speed;
  }

  if (keys.down) {
    player.vy = player.speed;
  }

  player.x += player.vx;
  player.y += player.vy;

  limitPlayerMovement();
  updatePlayerRoll();
}

function limitPlayerMovement() {
  const limits = {
    minX: canvas.width * 0.26,
    maxX: canvas.width * 0.74,
    minY: canvas.height * 0.66,
    maxY: canvas.height * 0.88
  };

  player.x = Math.max(limits.minX, Math.min(limits.maxX, player.x));
  player.y = Math.max(limits.minY, Math.min(limits.maxY, player.y));
}

function updatePlayerRoll() {
  const targetRoll = player.vx * 0.035;

  player.roll += (targetRoll - player.roll) * 0.16;
}

function drawPlayer() {
  drawStarfighter(player.x, player.y, player.width, player.height, player.roll);
}

function drawStarfighter(x, y, width, height, roll) {
  ctx.save();

  ctx.translate(x, y);
  ctx.rotate(roll);

  drawEngineGlow(width, height);
  drawShipBody(width, height);
  drawShipWings(width, height);
  drawShipEngines(width, height);
  drawShipCockpit(width, height);

  ctx.restore();
}

function drawEngineGlow(width, height) {
  const flameSize = 8 + Math.sin(time * 0.25) * 3;

  ctx.save();

  ctx.globalAlpha = 0.75;
  ctx.fillStyle = "rgba(255, 130, 60, 0.65)";

  ctx.beginPath();
  ctx.moveTo(-width * 0.22, height * 0.28);
  ctx.lineTo(-width * 0.15, height * 0.28 + flameSize);
  ctx.lineTo(-width * 0.08, height * 0.28);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(width * 0.08, height * 0.28);
  ctx.lineTo(width * 0.15, height * 0.28 + flameSize);
  ctx.lineTo(width * 0.22, height * 0.28);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

function drawShipBody(width, height) {
  ctx.fillStyle = "#d8e4f2";
  ctx.strokeStyle = "#6f8fb8";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(0, -height * 0.48);
  ctx.lineTo(width * 0.16, height * 0.18);
  ctx.lineTo(0, height * 0.38);
  ctx.lineTo(-width * 0.16, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();
}

function drawShipWings(width, height) {
  ctx.fillStyle = "#c4d3e5";
  ctx.strokeStyle = "#6f8fb8";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(-width * 0.08, -height * 0.08);
  ctx.lineTo(-width * 0.48, -height * 0.38);
  ctx.lineTo(-width * 0.36, -height * 0.18);
  ctx.lineTo(-width * 0.12, height * 0.06);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(-width * 0.11, height * 0.1);
  ctx.lineTo(-width * 0.5, height * 0.34);
  ctx.lineTo(-width * 0.34, height * 0.38);
  ctx.lineTo(-width * 0.08, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(width * 0.08, -height * 0.08);
  ctx.lineTo(width * 0.48, -height * 0.38);
  ctx.lineTo(width * 0.36, -height * 0.18);
  ctx.lineTo(width * 0.12, height * 0.06);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(width * 0.11, height * 0.1);
  ctx.lineTo(width * 0.5, height * 0.34);
  ctx.lineTo(width * 0.34, height * 0.38);
  ctx.lineTo(width * 0.08, height * 0.18);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.strokeStyle = "#e8f3ff";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(-width * 0.48, -height * 0.38);
  ctx.lineTo(-width * 0.58, -height * 0.45);

  ctx.moveTo(width * 0.48, -height * 0.38);
  ctx.lineTo(width * 0.58, -height * 0.45);

  ctx.moveTo(-width * 0.5, height * 0.34);
  ctx.lineTo(-width * 0.6, height * 0.4);

  ctx.moveTo(width * 0.5, height * 0.34);
  ctx.lineTo(width * 0.6, height * 0.4);

  ctx.stroke();
}

function drawShipEngines(width, height) {
  ctx.fillStyle = "#6f7f95";
  ctx.strokeStyle = "#e8f3ff";
  ctx.lineWidth = 1.5;

  const engines = [
    [-width * 0.24, -height * 0.12],
    [width * 0.24, -height * 0.12],
    [-width * 0.24, height * 0.18],
    [width * 0.24, height * 0.18]
  ];

  for (const [engineX, engineY] of engines) {
    ctx.beginPath();
    ctx.ellipse(engineX, engineY, 7, 5, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
  }
}

function drawShipCockpit(width, height) {
  ctx.fillStyle = "#15263d";
  ctx.strokeStyle = "#8fd3ff";
  ctx.lineWidth = 1.5;

  ctx.beginPath();
  ctx.ellipse(0, -height * 0.12, width * 0.08, height * 0.18, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
}
```

Si todo está bien conectado, ahora podrás mover la nave con las flechas o con las teclas `W`, `A`, `S`, `D`.

La nave quedará dentro de una zona limitada y se inclinará suavemente al desplazarse hacia los lados.

Esto ayuda a que el movimiento parezca más de nave y menos de icono arrastrado por una hoja de cálculo.

## Crear obstáculos con falsa profundidad

Ahora que la nave ya se puede mover, vamos a añadir obstáculos dentro de la trinchera.

Los obstáculos aparecerán al fondo y se acercarán poco a poco al jugador. Para simular esa profundidad, cada obstáculo tendrá una propiedad `z`.

La idea será esta:

* `z` grande → obstáculo lejano
* `z` pequeño → obstáculo cercano
* cuanto más cerca esté, más grande se dibujará

Para mantener el código ordenado, crearemos un nuevo fichero JavaScript.

Actualiza la estructura de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  player.js
  obstacles.js
  main.js
```

Ahora modifica el archivo `retro-starfighter-trench-run.html` y añade `obstacles.js` antes de `main.js`:

```html
<script src="js/config.js" defer></script>
<script src="js/background.js" defer></script>
<script src="js/trench.js" defer></script>
<script src="js/player.js" defer></script>
<script src="js/obstacles.js" defer></script>
<script src="js/main.js" defer></script>
```

Es importante que `obstacles.js` se cargue antes que `main.js`, porque el fichero principal llamará a funciones definidas en `obstacles.js`.

Crea el archivo `js/obstacles.js` y añade este código:

```js
const obstacles = [];

let obstacleTimer = 0;

function createObstacle() {
  obstacles.push({
    x: Math.random() * 2 - 1,
    z: 1,
    width: Math.random() * 28 + 32,
    height: Math.random() * 34 + 34
  });
}

function updateObstacles() {
  obstacleTimer++;

  if (obstacleTimer > 80) {
    createObstacle();
    obstacleTimer = 0;
  }

  for (const obstacle of obstacles) {
    obstacle.z -= 0.006;
  }

  for (let i = obstacles.length - 1; i >= 0; i--) {
    if (obstacles[i].z <= 0.12) {
      obstacles.splice(i, 1);
    }
  }
}

function projectObstacle(obstacle) {
  const depth = Math.max(obstacle.z, 0.12);

  const scale = 1 / depth;

  const baseY = trench.innerTopY + 20;
  const rangeY = canvas.height - baseY + 80;

  return {
    x: canvas.width / 2 + obstacle.x * scale * 120,
    y: baseY + (1 - depth) * rangeY,
    width: obstacle.width * scale,
    height: obstacle.height * scale
  };
}

function drawObstacles() {
  for (const obstacle of obstacles) {
    const projected = projectObstacle(obstacle);
    drawObstacle(projected);
  }
}

function drawObstacle(obstacle) {
  ctx.save();

  ctx.fillStyle = "rgba(12, 30, 50, 0.95)";
  ctx.strokeStyle = "#ff5c7a";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.rect(
    obstacle.x - obstacle.width / 2,
    obstacle.y - obstacle.height,
    obstacle.width,
    obstacle.height
  );
  ctx.fill();
  ctx.stroke();

  ctx.strokeStyle = "rgba(255, 180, 190, 0.65)";
  ctx.lineWidth = 1;

  ctx.beginPath();
  ctx.moveTo(obstacle.x - obstacle.width / 2, obstacle.y - obstacle.height * 0.65);
  ctx.lineTo(obstacle.x + obstacle.width / 2, obstacle.y - obstacle.height * 0.65);

  ctx.moveTo(obstacle.x - obstacle.width * 0.2, obstacle.y - obstacle.height);
  ctx.lineTo(obstacle.x - obstacle.width * 0.2, obstacle.y);

  ctx.moveTo(obstacle.x + obstacle.width * 0.22, obstacle.y - obstacle.height);
  ctx.lineTo(obstacle.x + obstacle.width * 0.22, obstacle.y);

  ctx.stroke();

  ctx.restore();
}
```

### Crear el array de obstáculos

Primero creamos un array vacío:

```js
const obstacles = [];
```

Ahí guardaremos todos los obstáculos que estén activos en la escena.

También usamos una variable `obstacleTimer`:

```js
let obstacleTimer = 0;
```

Esta variable nos permitirá crear obstáculos cada cierto tiempo.

### Crear un obstáculo

La función `createObstacle()` añade un nuevo obstáculo al array:

```js
function createObstacle() {
  obstacles.push({
    x: Math.random() * 2 - 1,
    z: 1,
    width: Math.random() * 28 + 32,
    height: Math.random() * 34 + 34
  });
}
```

Cada obstáculo tiene:

* `x`: posición lateral dentro de la trinchera
* `z`: distancia al jugador
* `width`: anchura base
* `height`: altura base

La posición `x` se calcula así:

```js
x: Math.random() * 2 - 1,
```

Esto genera un valor entre `-1` y `1`.

* `-1` estará hacia la izquierda
* `0` estará en el centro
* `1` estará hacia la derecha

### Actualizar los obstáculos

La función `updateObstacles()` se encarga de crear obstáculos y acercarlos al jugador:

```js
function updateObstacles() {
  obstacleTimer++;

  if (obstacleTimer > 80) {
    createObstacle();
    obstacleTimer = 0;
  }

  for (const obstacle of obstacles) {
    obstacle.z -= 0.006;
  }

  for (let i = obstacles.length - 1; i >= 0; i--) {
    if (obstacles[i].z <= 0.12) {
      obstacles.splice(i, 1);
    }
  }
}
```

Primero aumenta el contador.

Cuando el contador pasa de `80`, se crea un nuevo obstáculo.

Después, todos los obstáculos reducen su valor de `z`:

```js
obstacle.z -= 0.006;
```

Eso hace que se acerquen al jugador.

Por último, eliminamos los obstáculos que ya están demasiado cerca y han salido de la zona útil:

```js
if (obstacles[i].z <= 0.12) {
  obstacles.splice(i, 1);
}
```

### Proyectar un obstáculo en pantalla

Los obstáculos tienen una posición lógica, pero necesitamos convertirla en una posición de pantalla.

Eso lo hacemos en `projectObstacle()`:

```js
function projectObstacle(obstacle) {
  const depth = Math.max(obstacle.z, 0.12);

  const scale = 1 / depth;

  const baseY = trench.innerTopY + 20;
  const rangeY = canvas.height - baseY + 80;

  return {
    x: canvas.width / 2 + obstacle.x * scale * 120,
    y: baseY + (1 - depth) * rangeY,
    width: obstacle.width * scale,
    height: obstacle.height * scale
  };
}
```

La parte más importante es esta:

```js
const scale = 1 / depth;
```

Cuando `z` baja, `scale` sube.

Eso significa que el obstáculo se dibuja más grande al acercarse.

### Dibujar los obstáculos

La función `drawObstacles()` recorre el array y dibuja cada obstáculo:

```js
function drawObstacles() {
  for (const obstacle of obstacles) {
    const projected = projectObstacle(obstacle);
    drawObstacle(projected);
  }
}
```

Cada obstáculo proyectado se dibuja con `drawObstacle()`.

Hemos usado rectángulos con líneas interiores para que parezcan módulos o bloques tecnológicos dentro de la trinchera.

### Actualizar el bucle principal

Ahora modificamos la función `update()` en `js/main.js`.

Sustituye esta versión:

```js
function update() {
  time++;
  updatePlayer();
}
```

por esta:

```js
function update() {
  time++;
  updatePlayer();
  updateObstacles();
}
```

Ahora modificamos también `drawScene()`.

Sustituye esta versión:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawPlayer();
}
```

por esta:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawObstacles();
  drawPlayer();
}
```

El orden de dibujo es importante:

1. Fondo espacial.
2. Trinchera.
3. Obstáculos.
4. Nave del jugador.

Así los obstáculos aparecen dentro de la trinchera y la nave queda siempre en primer plano.

Si todo está bien conectado, ahora deberían aparecer obstáculos al fondo de la trinchera y acercarse poco a poco hacia el jugador.

Todavía no detectamos impactos, pero ya tenemos un primer reto visual: esquivar los bloques que vienen hacia la nave.

## Detectar impactos

Ahora que ya tenemos obstáculos acercándose al jugador, vamos a comprobar si alguno impacta contra la nave.

Podríamos comparar directamente el rectángulo de la nave con el rectángulo de cada obstáculo en pantalla, pero en esta escena eso no funcionaría bien.

El motivo es que estamos simulando profundidad.

Un obstáculo puede verse grande en pantalla, pero todavía no estar exactamente en la misma zona de profundidad que la nave. También puede ocurrir lo contrario: un obstáculo puede estar en primerísimo plano, pero ya haber pasado por delante de la nave.

Por eso vamos a usar dos comprobaciones:

* primero comprobaremos si el obstáculo está cerca de la profundidad de la nave
* después comprobaremos si sus rectángulos se solapan en pantalla

De esta forma, la colisión será más justa.

### Añadir el estado de la partida

Primero vamos a crear una variable para saber si la nave ha chocado.

Añade esta variable en `js/config.js`:

```js
let gameOver = false;
```

El fichero `js/config.js` quedará así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateText = document.getElementById("state");

let animationId = null;
let time = 0;
let gameOver = false;

const starLimitY = 350;
const trenchHorizonY = 150;
```

La variable `gameOver` empezará con valor `false`.

Cuando la nave choque contra un obstáculo, cambiaremos su valor a `true`.

### Añadir profundidad ficticia a la nave

Los obstáculos tienen una propiedad `z`, que representa su profundidad.

Para comparar correctamente la posición de los obstáculos con la nave, también vamos a dar a la nave una profundidad ficticia.

Modifica el objeto `player` en `js/player.js`:

```js
const player = {
  x: canvas.width / 2,
  y: canvas.height - 95,
  width: 92,
  height: 58,
  speed: 4.2,
  vx: 0,
  vy: 0,
  roll: 0,
  z: 0.22
};
```

La propiedad nueva es esta:

```js
z: 0.22
```

La nave seguirá dibujándose en la parte inferior del `canvas`.

Este valor `z` no cambia su posición visual. Solo nos sirve para saber cuándo un obstáculo está pasando realmente por su zona.

### Actualizar obstáculos solo mientras la partida sigue activa

Ahora vamos a modificar `updateObstacles()` en `js/obstacles.js`.

Sustituye la función por esta versión:

```js
function updateObstacles() {
  if (gameOver) {
    return;
  }

  obstacleTimer++;

  if (obstacleTimer > 80) {
    createObstacle();
    obstacleTimer = 0;
  }

  for (const obstacle of obstacles) {
    obstacle.z -= 0.006;
  }

  for (let i = obstacles.length - 1; i >= 0; i--) {
    if (obstacles[i].z <= 0.05) {
      obstacles.splice(i, 1);
    }
  }
}
```

La primera comprobación detiene la actualización de obstáculos si ya ha habido un impacto:

```js
if (gameOver) {
  return;
}
```

También hemos cambiado el momento en el que eliminamos los obstáculos:

```js
if (obstacles[i].z <= 0.05) {
  obstacles.splice(i, 1);
}
```

Así los obstáculos se eliminan cuando ya han pasado claramente por la zona de la nave.

### Actualizar la nave solo mientras no haya impacto

También podemos evitar que la nave siga moviéndose después del choque.

En `js/player.js`, modifica `updatePlayer()` añadiendo esta comprobación al principio:

```js
function updatePlayer() {
  if (gameOver) {
    return;
  }

  player.vx = 0;
  player.vy = 0;

  if (keys.left) {
    player.vx = -player.speed;
  }

  if (keys.right) {
    player.vx = player.speed;
  }

  if (keys.up) {
    player.vy = -player.speed;
  }

  if (keys.down) {
    player.vy = player.speed;
  }

  player.x += player.vx;
  player.y += player.vy;

  limitPlayerMovement();
  updatePlayerRoll();
}
```

Cuando `gameOver` sea `true`, la función terminará inmediatamente y la nave dejará de moverse.

### Crear la función de colisión

Ahora vamos a añadir la detección de impactos en `js/obstacles.js`.

Añade esta función al final del fichero:

```js
function checkObstacleCollisions() {
  if (gameOver) {
    return;
  }

  const zTolerance = 0.055;

  const playerBox = {
    x: player.x - player.width * 0.28,
    y: player.y - player.height * 0.28,
    width: player.width * 0.56,
    height: player.height * 0.56
  };

  for (const obstacle of obstacles) {
    const sameDepth = Math.abs(obstacle.z - player.z) < zTolerance;

    if (!sameDepth) {
      continue;
    }

    const projected = projectObstacle(obstacle);

    const obstacleBox = {
      x: projected.x - projected.width * 0.38,
      y: projected.y - projected.height * 0.75,
      width: projected.width * 0.76,
      height: projected.height * 0.55
    };

    if (rectsOverlap(playerBox, obstacleBox)) {
      gameOver = true;
      stateText.textContent = "Impacto en la trinchera";
      return;
    }
  }
}
```

La parte más importante es esta:

```js
const sameDepth = Math.abs(obstacle.z - player.z) < zTolerance;
```

Con esta línea comprobamos si el obstáculo está cerca de la profundidad de la nave.

Si el obstáculo está demasiado lejos o ya ha pasado, no comprobamos la colisión:

```js
if (!sameDepth) {
  continue;
}
```

Solo cuando el obstáculo está en la misma zona de profundidad, calculamos su rectángulo proyectado en pantalla:

```js
const projected = projectObstacle(obstacle);
```

Después creamos un rectángulo aproximado para el obstáculo:

```js
const obstacleBox = {
  x: projected.x - projected.width * 0.38,
  y: projected.y - projected.height * 0.75,
  width: projected.width * 0.76,
  height: projected.height * 0.55
};
```

También hemos creado un rectángulo aproximado para la nave:

```js
const playerBox = {
  x: player.x - player.width * 0.28,
  y: player.y - player.height * 0.28,
  width: player.width * 0.56,
  height: player.height * 0.56
};
```

No usamos todo el tamaño visual de la nave, porque las alas sobresalen bastante. Si usáramos un rectángulo demasiado grande, algunos impactos parecerían injustos.

### Comprobar si dos rectángulos se solapan

Añade también esta función en `js/obstacles.js`:

```js
function rectsOverlap(a, b) {
  return (
    a.x < b.x + b.width &&
    a.x + a.width > b.x &&
    a.y < b.y + b.height &&
    a.y + a.height > b.y
  );
}
```

Esta función devuelve `true` cuando dos rectángulos se pisan.

La idea es sencilla: si dos rectángulos no están separados ni en horizontal ni en vertical, entonces se están solapando.

### Llamar a la detección de impactos

Ahora modificamos `update()` en `js/main.js`.

Sustituye esta versión:

```js
function update() {
  time++;
  updatePlayer();
  updateObstacles();
}
```

por esta:

```js
function update() {
  time++;
  updatePlayer();
  updateObstacles();
  checkObstacleCollisions();
}
```

Así, en cada frame:

1. actualizamos el tiempo
2. actualizamos la nave
3. actualizamos los obstáculos
4. comprobamos si algún obstáculo impacta contra la nave

### Mostrar un mensaje sobre el canvas

Para que el impacto se vea también en la escena, añadimos una función sencilla en `js/main.js`:

```js
function drawGameOverMessage() {
  if (!gameOver) {
    return;
  }

  ctx.save();

  ctx.fillStyle = "rgba(2, 4, 12, 0.55)";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.fillStyle = "#ff5c7a";
  ctx.font = "bold 38px Arial";
  ctx.textAlign = "center";
  ctx.fillText("IMPACTO", canvas.width / 2, canvas.height / 2 - 10);

  ctx.fillStyle = "#dbe7f7";
  ctx.font = "18px Arial";
  ctx.fillText("Pulsa R para reiniciar", canvas.width / 2, canvas.height / 2 + 26);

  ctx.restore();
}
```

Ahora modifica `drawScene()` para llamar a esta función al final:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawObstacles();
  drawPlayer();
  drawGameOverMessage();
}
```

El mensaje se dibuja al final para que aparezca por encima de todos los elementos.

### Reiniciar con la tecla R

Ya que mostramos el mensaje “Pulsa R para reiniciar”, vamos a preparar el reinicio básico.

Añade esta función en `js/main.js`:

```js
function resetGame() {
  obstacles.length = 0;
  obstacleTimer = 0;

  player.x = canvas.width / 2;
  player.y = canvas.height - 95;
  player.vx = 0;
  player.vy = 0;
  player.roll = 0;

  gameOver = false;
  stateText.textContent = "Preparado para entrar en la trinchera";
}
```

Esta función:

* elimina todos los obstáculos
* reinicia el temporizador de obstáculos
* coloca la nave en su posición inicial
* pone sus velocidades a cero
* elimina la inclinación
* vuelve a poner `gameOver` a `false`
* actualiza el texto del panel lateral

Por último, añade este evento en `js/main.js`:

```js
document.addEventListener("keydown", function (event) {
  if (event.key.toLowerCase() === "r") {
    resetGame();
  }
});
```

Este evento permite reiniciar la escena pulsando la tecla `R`.

### Resultado

Después de esta sección, la escena ya tiene una mecánica básica:

* aparecen obstáculos dentro de la trinchera
* la nave puede esquivarlos
* cada obstáculo solo puede impactar cuando está cerca de la profundidad de la nave
* si hay impacto, la escena se detiene
* aparece un mensaje sobre el `canvas`
* se puede reiniciar con la tecla `R`

La clave de esta sección es que la colisión no depende solo de lo que vemos en pantalla. También tiene en cuenta una profundidad ficticia.

Esto hace que el juego se sienta mucho más justo.

## Añadir una explosión al impactar

Ahora vamos a mejorar el impacto con una pequeña explosión.

Cuando la nave choque contra un obstáculo, aparecerán varias partículas alrededor de la nave. Cada partícula tendrá:

* una posición
* una velocidad
* un tamaño
* una vida

En cada frame, las partículas se moverán, perderán vida y desaparecerán poco a poco.

Para mantener el código ordenado, crearemos un nuevo fichero JavaScript.

Actualiza la estructura de la carpeta `js`:

```text
js/
  config.js
  background.js
  trench.js
  player.js
  obstacles.js
  effects.js
  main.js
```

Ahora modifica el archivo `retro-starfighter-trench-run.html` y añade `effects.js` antes de `main.js`:

```html
<script src="js/config.js" defer></script>
<script src="js/background.js" defer></script>
<script src="js/trench.js" defer></script>
<script src="js/player.js" defer></script>
<script src="js/obstacles.js" defer></script>
<script src="js/effects.js" defer></script>
<script src="js/main.js" defer></script>
```

Es importante que `effects.js` se cargue antes que `main.js`, porque el fichero principal llamará a funciones definidas en `effects.js`.

### Preparar las partículas

Crea el archivo `js/effects.js` y añade este código:

```js
const explosionParticles = [];

function createExplosion(x, y) {
  for (let i = 0; i < 36; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = Math.random() * 4 + 1.5;

    explosionParticles.push({
      x: x,
      y: y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      size: Math.random() * 4 + 2,
      life: 40,
      maxLife: 40
    });
  }
}
```

El array `explosionParticles` guardará todas las partículas activas:

```js
const explosionParticles = [];
```

La función `createExplosion()` recibe una posición `x`, `y` y crea varias partículas alrededor de ese punto.

Para cada partícula calculamos una dirección aleatoria:

```js
const angle = Math.random() * Math.PI * 2;
```

Y una velocidad aleatoria:

```js
const speed = Math.random() * 4 + 1.5;
```

Después usamos `Math.cos()` y `Math.sin()` para convertir ese ángulo en una velocidad horizontal y vertical:

```js
vx: Math.cos(angle) * speed,
vy: Math.sin(angle) * speed,
```

### Actualizar las partículas

Ahora añadimos esta función en `js/effects.js`:

```js
function updateEffects() {
  for (const particle of explosionParticles) {
    particle.x += particle.vx;
    particle.y += particle.vy;

    particle.vx *= 0.96;
    particle.vy *= 0.96;

    particle.life--;
  }

  for (let i = explosionParticles.length - 1; i >= 0; i--) {
    if (explosionParticles[i].life <= 0) {
      explosionParticles.splice(i, 1);
    }
  }
}
```

En cada frame:

* actualizamos la posición de cada partícula
* reducimos suavemente su velocidad
* reducimos su vida
* eliminamos las partículas que ya no tienen vida

Este pequeño factor:

```js
particle.vx *= 0.96;
particle.vy *= 0.96;
```

hace que la explosión se expanda rápido al principio y luego se frene poco a poco.

### Dibujar las partículas

Añade también esta función en `js/effects.js`:

```js
function drawEffects() {
  for (const particle of explosionParticles) {
    const alpha = particle.life / particle.maxLife;

    ctx.save();

    ctx.globalAlpha = alpha;
    ctx.fillStyle = "#ffb84d";

    ctx.beginPath();
    ctx.arc(particle.x, particle.y, particle.size * alpha, 0, Math.PI * 2);
    ctx.fill();

    ctx.globalAlpha = alpha * 0.6;
    ctx.fillStyle = "#ff5c7a";

    ctx.beginPath();
    ctx.arc(particle.x, particle.y, particle.size * 1.8 * alpha, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }
}
```

El valor `alpha` depende de la vida de la partícula:

```js
const alpha = particle.life / particle.maxLife;
```

Cuando la partícula acaba de nacer, `alpha` vale cerca de `1`.

Cuando está a punto de desaparecer, `alpha` se acerca a `0`.

Usamos ese valor para que las partículas sean cada vez más pequeñas y transparentes.

### Crear la explosión cuando haya impacto

Ahora vamos a modificar la función `checkObstacleCollisions()` en `js/obstacles.js`.

Dentro de esta parte:

```js
if (rectsOverlap(playerBox, obstacleBox)) {
  gameOver = true;
  stateText.textContent = "Impacto en la trinchera";
  return;
}
```

añade la llamada a `createExplosion()`:

```js
if (rectsOverlap(playerBox, obstacleBox)) {
  gameOver = true;
  stateText.textContent = "Impacto en la trinchera";
  createExplosion(player.x, player.y);
  return;
}
```

De esta forma, cuando se detecta el impacto, se crea una explosión en la posición de la nave.

No necesitamos una variable extra para controlar si la explosión se crea varias veces, porque en cuanto `gameOver` pasa a `true`, la función `checkObstacleCollisions()` deja de ejecutarse al principio:

```js
if (gameOver) {
  return;
}
```

### Actualizar el bucle principal

Ahora modificamos `update()` en `js/main.js`.

Sustituye esta versión:

```js
function update() {
  time++;
  updatePlayer();
  updateObstacles();
  checkObstacleCollisions();
}
```

por esta:

```js
function update() {
  time++;
  updatePlayer();
  updateObstacles();
  checkObstacleCollisions();
  updateEffects();
}
```

Aunque la partida haya terminado, las partículas deben seguir actualizándose para que la explosión pueda terminar su animación.

### Dibujar la explosión

Ahora modificamos `drawScene()` en `js/main.js`.

Sustituye esta versión:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawObstacles();
  drawPlayer();
  drawGameOverMessage();
}
```

por esta:

```js
function drawScene() {
  clearCanvas();
  drawSpaceBackground();
  drawTrench();
  drawObstacles();
  drawPlayer();
  drawEffects();
  drawGameOverMessage();
}
```

Dibujamos los efectos después de la nave para que la explosión aparezca por encima de ella.

### Reiniciar también la explosión

Por último, modificamos `resetGame()` en `js/main.js`.

Añade esta línea dentro de la función:

```js
explosionParticles.length = 0;
```

La función quedará así:

```js
function resetGame() {
  obstacles.length = 0;
  obstacleTimer = 0;
  explosionParticles.length = 0;

  player.x = canvas.width / 2;
  player.y = canvas.height - 95;
  player.vx = 0;
  player.vy = 0;
  player.roll = 0;

  gameOver = false;
  stateText.textContent = "Preparado para entrar en la trinchera";
}
```

Así, cuando reiniciemos la escena, también eliminaremos cualquier partícula que siga activa.

### Ocultar la nave después del impacto

Cuando se produce el impacto, la explosión aparece en la posición de la nave. Para que el efecto tenga más sentido, vamos a dejar de dibujar la nave mientras la partida esté terminada.

Modifica la función `drawPlayer()` en `js/player.js`:

```js
function drawPlayer() {
  if (gameOver) {
    return;
  }

  drawStarfighter(player.x, player.y, player.width, player.height, player.roll);
}
```

### Resultado

Después de esta sección, cuando la nave impacte contra un obstáculo:

* se detendrá la partida
* aparecerá el mensaje de impacto
* se generará una explosión de partículas alrededor de la nave
* las partículas se expandirán y desaparecerán poco a poco
* al pulsar `R`, se reiniciará la escena

Con esto el impacto se entiende mucho mejor y la escena gana bastante fuerza visual.

## Mejoras opcionales

La escena ya tiene una base funcional:

* fondo espacial
* trinchera wireframe
* nave controlable
* obstáculos
* detección de impactos
* explosión al chocar
* reinicio de la partida

A partir de aquí se pueden añadir muchas mejoras. Algunas son visuales y otras afectan a la mecánica del juego.

### Añadir puntuación

Una mejora sencilla sería contar cuántos obstáculos ha esquivado la nave.

Cada vez que un obstáculo pasa de largo sin impactar, podríamos sumar un punto.

Por ejemplo:

```js
let score = 0;
```

Después podríamos mostrar la puntuación en el panel lateral o directamente sobre el `canvas`.

### Aumentar la velocidad poco a poco

También se puede hacer que la trinchera y los obstáculos vayan más rápido con el tiempo.

Esto haría que la partida empezase tranquila y se volviese más difícil poco a poco.

Por ejemplo, podríamos tener una variable:

```js
let gameSpeed = 1;
```

Y usarla para modificar la velocidad de los obstáculos y de las líneas de la trinchera.

### Añadir un HUD retro

Un HUD es la información del juego que aparece sobre la escena principal.

Podríamos mostrar:

* velocidad
* puntuación
* distancia recorrida
* estado de la nave

Por ejemplo:

```text
VELOCIDAD: 820
DISTANCIA: 2400
ESCUDOS: 3
```

Esto reforzaría mucho la estética arcade.

### Añadir sonidos

Otra mejora interesante sería añadir sonido:

* sonido de motor
* sonido de impacto
* sonido de explosión
* música de fondo

Para ello podríamos usar elementos `audio` o crear los sonidos desde JavaScript con la Web Audio API.

### Crear diferentes tipos de obstáculos

Ahora todos los obstáculos son parecidos.

Podríamos crear varios tipos:

* bloques bajos
* torres altas
* puertas estrechas
* módulos laterales
* obstáculos móviles

Cada tipo podría tener un tamaño y un comportamiento distinto.

### Añadir disparos

La nave podría disparar hacia el fondo de la trinchera.

Esto permitiría destruir algunos obstáculos antes de llegar a ellos.

Para hacerlo habría que crear:

* un array de disparos
* una función para actualizarlos
* una función para dibujarlos
* una detección de colisión entre disparos y obstáculos

### Añadir una misión final

La escena podría tener un objetivo final.

Por ejemplo:

* recorrer una distancia determinada
* llegar al final de la trinchera
* destruir un núcleo de energía
* sobrevivir durante cierto tiempo

Esto convertiría la escena en un pequeño juego completo.

### Mejorar la explosión

La explosión actual usa partículas sencillas.

Se podría mejorar añadiendo:

* fragmentos de la nave
* diferentes colores
* partículas más rápidas
* una onda expansiva
* humo que desaparece poco a poco

### Añadir movimiento lateral a la trinchera

Otra posibilidad sería mover ligeramente el centro de la trinchera hacia los lados.

Eso daría la sensación de que la nave sigue un recorrido curvo, aunque sigamos trabajando en 2D.

### Cambiar la estética

La práctica usa una estética retro azulada, pero se podría modificar:

* estilo verde de terminal antiguo
* estilo rojo de alarma
* estilo neón tipo Tron
* estilo más oscuro y militar
* estilo más colorido de recreativa

Cambiar colores y grosores de línea puede transformar mucho la escena sin tocar la mecánica principal.

## Conclusiones

En esta sesión hemos construido una escena arcade retro usando `canvas` y JavaScript.

La práctica no utiliza 3D real, pero consigue transmitir sensación de profundidad mediante varios recursos visuales:

* un fondo espacial casi estático
* una trinchera en perspectiva
* líneas que avanzan hacia el jugador
* obstáculos que cambian de tamaño según su profundidad
* una nave situada cerca de la cámara
* una colisión que combina profundidad ficticia y rectángulos en pantalla

También hemos trabajado una idea importante para proyectos que empiezan a crecer: organizar el código en varios ficheros.

En lugar de guardar todo el JavaScript en un único archivo, hemos separado la escena en partes:

```text
config.js      → configuración general
background.js  → fondo espacial
trench.js      → trinchera y superficie exterior
player.js      → nave del jugador
obstacles.js   → obstáculos
effects.js     → explosión y partículas
main.js        → bucle principal
```

Esta organización ayuda a localizar mejor cada parte del programa y facilita añadir nuevas mejoras sin convertir el código en una trinchera de cables.

Durante la práctica hemos visto cómo se pueden construir efectos visuales bastante convincentes usando técnicas sencillas:

* interpolar valores
* proyectar objetos con una variable `z`
* usar `requestAnimationFrame()`
* dividir el dibujo en funciones pequeñas
* usar arrays para manejar objetos dinámicos
* crear partículas para representar una explosión

El resultado final es una escena jugable en la que la nave avanza por una trinchera wireframe, esquiva obstáculos y explota si impacta.

A partir de esta base se podrían añadir muchas mejoras: puntuación, sonidos, disparos, diferentes tipos de obstáculos, aumento progresivo de velocidad o una misión final.

Lo importante es que ya tenemos una estructura sólida sobre la que seguir construyendo.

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