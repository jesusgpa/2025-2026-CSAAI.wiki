* Tiempo: 2h
* Fecha: Jueves, 30 de Abril de 2026

# Bot League Power Shot

![Bot League Power Shot By Captain Tsubasa](https://github.com/jesusgpa/2025-2026-CSAAI/raw/main/L13E/Images/bot-league-power-shot-by-captain-tsubasa.png)

## Objetivos de la sesión:

* Construir una pequeña escena interactiva con `canvas`
* Programar una acción cargada usando teclado
* Mantener una tecla pulsada para acumular potencia
* Soltar la tecla para ejecutar una acción
* Dibujar una barra de potencia sobre el jugador
* Aplicar la potencia acumulada al movimiento de un balón
* Trabajar una mecánica reutilizable para juegos y escenas interactivas

## Contenido

* Una acción cargada para Bot League
* Preparar la interfaz y el `canvas`
* Un diseño sencillo para centrar la atención
* Preparar el escenario y las referencias principales
* Crear el jugador y el balón
* Preparar el Power Shot
* Cargar potencia al mantener pulsada la tecla
* Soltar la tecla para disparar
* Dibujar la barra de potencia
* Crear bucle principal
* Reiniciar escena
* Mejoras opcionales
* Conclusiones
* Autor
* Créditos
* Licencia
* Enlaces

## Una acción cargada para Bot League

En esta sesión vamos a trabajar una mecánica muy habitual en videojuegos: las **acciones cargadas**.

Hasta ahora, muchas de las acciones que hemos programado ocurren de forma inmediata. Por ejemplo, pulsamos una tecla y el personaje se mueve, dispara o realiza una acción en ese mismo momento.

Pero en muchos juegos hay acciones que se preparan durante un pequeño intervalo de tiempo. El jugador mantiene pulsada una tecla, el personaje acumula energía y, al soltar la tecla, se ejecuta una acción con más fuerza.

Algunos ejemplos habituales son:

* Cargar un disparo
* Preparar un salto más alto
* Acumular energía para una habilidad especial
* Lanzar un objeto con más fuerza
* Activar un impulso temporal

Lo que vamos a construir es una escena sencilla inspirada en **Bot League**. El jugador podrá mantener pulsada la tecla `Espacio` para cargar potencia y soltarla después para lanzar el balón.

La idea principal será esta:

```text
mantener tecla → cargar potencia → soltar tecla → ejecutar acción
```

En esta mini práctica nos vamos a centrar en entender el patrón técnico que hay detrás de esta mecánica:

* guardar el estado de la acción
* actualizar la potencia en cada frame
* limitar la potencia máxima
* representar la carga en pantalla
* aplicar la potencia acumulada al movimiento del balón

Lo importante es entender cómo se organiza una acción que depende del tiempo que el jugador mantiene pulsada una tecla, para poder adaptar después esta mecánica de muchas formas distintas. 

## Preparar la interfaz y el canvas

Empezaremos preparando la estructura básica de la página.

La interfaz tendrá una zona principal con el `canvas`, donde dibujaremos la escena, y un panel lateral con información de estado, controles y una pequeña explicación de la mecánica.

En esta mini práctica no vamos a utilizar imágenes externas. Casi todo el trabajo se hará desde JavaScript dibujando sobre el `canvas`.

`bot-league-power-shot.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bot League Power Shot</title>
  <link rel="stylesheet" href="bot-league-power-shot.css">
  <script src="bot-league-power-shot.js" defer></script>
</head>
<body>
  <main class="app">
    <header class="header">
      <h1>Bot League Power Shot</h1>
      <p>
        Una pequeña escena en canvas para practicar acciones cargadas:
        mantener una tecla, acumular potencia y soltar para disparar.
      </p>
    </header>

    <section class="layout">
      <section class="stage">
        <canvas id="gameCanvas" width="900" height="520"></canvas>
      </section>

      <aside class="panel">
        <div class="block">
          <h2>Estado</h2>
          <p id="state">Preparado para cargar el disparo</p>
        </div>

        <div class="block">
          <h2>Controles</h2>
          <ul>
            <li><strong>Espacio</strong>: mantener pulsado para cargar</li>
            <li><strong>Soltar espacio</strong>: disparar</li>
            <li><strong>R</strong>: reiniciar la escena</li>
          </ul>
        </div>

        <div class="block">
          <h2>Mecánica</h2>
          <ul>
            <li>El jugador carga potencia mientras mantiene pulsada la tecla.</li>
            <li>La barra muestra la potencia acumulada.</li>
            <li>Al soltar la tecla, el balón sale disparado.</li>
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

Desde JavaScript obtendremos una referencia a este elemento y usaremos su contexto de dibujo 2D para pintar el fondo, el jugador, el balón y la barra de potencia.

También cargamos los archivos externos de la práctica:

```html
<link rel="stylesheet" href="bot-league-power-shot.css">
<script src="bot-league-power-shot.js" defer></script>
```

El archivo `bot-league-power-shot.css` contendrá los estilos básicos de la página.

El archivo `bot-league-power-shot.js` contendrá toda la lógica de la escena.

## Un diseño sencillo para centrar la atención

Ahora vamos a preparar los estilos básicos de la página.

El objetivo no es crear una interfaz compleja, sino separar bien la zona de juego y el panel de información. Así podremos ver el `canvas`, consultar el estado de la escena y recordar los controles principales.

Usaremos una estructura parecida a la de otras mini prácticas:

* una zona principal para el `canvas`
* un panel lateral con información
* bloques para estado, controles y mecánica
* colores oscuros para que la escena destaque

`bot-league-power-shot.css`

```css
:root {
  --bg: #10131a;
  --panel: #1b2232;
  --panel-2: #242d42;
  --text: #f4f7ff;
  --muted: #b6c2dd;
  --accent: #8eb7ff;
  --field: #2c8f4a;
  --power: #ffd54a;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: linear-gradient(180deg, #0d1118, #121827 60%, #0f131d);
  color: var(--text);
  min-height: 100vh;
  padding: 24px;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  margin-bottom: 20px;
}

.header h1 {
  margin: 0 0 8px;
}

.header p {
  margin: 0;
  color: var(--muted);
  line-height: 1.5;
}

.layout {
  display: grid;
  grid-template-columns: 1.4fr 0.8fr;
  gap: 16px;
}

.stage,
.panel {
  background: var(--panel);
  border-radius: 20px;
  padding: 20px;
}

canvas {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 16px;
  background: var(--field);
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.block {
  background: var(--panel-2);
  border-radius: 16px;
  padding: 16px;
}

.block h2 {
  margin-top: 0;
  font-size: 1rem;
}

#state {
  margin: 0;
  color: var(--accent);
  font-weight: bold;
}

ul {
  margin: 0;
  padding-left: 18px;
  line-height: 1.6;
}
```

Hemos definido algunos colores como variables CSS:

```css
:root {
  --bg: #10131a;
  --panel: #1b2232;
  --panel-2: #242d42;
  --text: #f4f7ff;
  --muted: #b6c2dd;
  --accent: #8eb7ff;
  --field: #2c8f4a;
  --power: #ffd54a;
}
```

Esto nos permite reutilizar los mismos colores en distintas partes de la interfaz sin repetir valores todo el tiempo.

También hemos utilizado un diseño en dos columnas:

```css
.layout {
  display: grid;
  grid-template-columns: 1.4fr 0.8fr;
  gap: 16px;
}
```

La primera columna tendrá más espacio porque contiene el `canvas`. La segunda será más estrecha y mostrará la información de la escena.

Por último, hacemos que el `canvas` ocupe todo el ancho disponible dentro de su contenedor:

```css
canvas {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 16px;
  background: var(--field);
}
```

Aunque el tamaño real del `canvas` está definido en el HTML, esta regla permite que se adapte mejor al espacio disponible en pantalla.

## Preparar el escenario y las referencias principales

Una vez preparada la estructura HTML y los estilos básicos, vamos a empezar con el archivo `bot-league-power-shot.js`.

Lo primero será obtener las referencias principales que necesitaremos desde JavaScript:

* el `canvas`
* el contexto de dibujo 2D
* el elemento donde mostraremos el estado de la escena

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");
```

La constante `canvas` nos permite acceder al elemento donde vamos a dibujar la escena.

La constante `ctx` contiene el contexto de dibujo 2D. Este objeto nos da las herramientas necesarias para dibujar rectángulos, círculos, líneas, texto y otros elementos gráficos dentro del canvas.

La constante `stateEl` apunta al párrafo del panel lateral donde iremos mostrando mensajes sobre lo que está ocurriendo en la escena.

También guardaremos el ancho y el alto del `canvas` en dos constantes:

```js
const WIDTH = canvas.width;
const HEIGHT = canvas.height;
```

Esto nos permitirá usar `WIDTH` y `HEIGHT` en el resto del programa sin tener que escribir `canvas.width` y `canvas.height` todo el tiempo.

Por último, crearemos una pequeña función para actualizar el texto de estado:

```js
function setState(text) {
  stateEl.textContent = text;
}
```

Esta función recibe un texto y lo muestra dentro del panel lateral.

Por ejemplo, más adelante podremos escribir mensajes como:

```js
setState("Cargando disparo...");
```

o

```js
setState("Power Shot lanzado");
```

De momento, nuestro archivo JavaScript empezará así:

`bot-league-power-shot.js`

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");

const WIDTH = canvas.width;
const HEIGHT = canvas.height;

function setState(text) {
  stateEl.textContent = text;
}
```

## Variables de estado

Antes de dibujar y animar la escena, vamos a preparar las variables principales del programa.

En esta mini práctica tendremos tres elementos importantes:

* el jugador
* el balón
* el Power Shot

Cada uno se representará con un objeto de JavaScript.

El jugador tendrá una posición, un radio y un color:

```js
const player = {
  x: 180,
  y: HEIGHT / 2,
  radius: 22,
  color: "#2d7ff9"
};
```

El balón tendrá una posición, un radio, una velocidad horizontal, una velocidad vertical y un poco de fricción:

```js
const ball = {
  x: 300,
  y: HEIGHT / 2,
  radius: 16,
  vx: 0,
  vy: 0,
  friction: 0.992
};
```

Las propiedades `vx` y `vy` representan la velocidad del balón.

* `vx` indica cuánto se mueve el balón en horizontal en cada frame.
* `vy` indica cuánto se mueve el balón en vertical en cada frame.

En esta escena, el balón empezará quieto. Por eso sus velocidades iniciales valen `0`.

La propiedad `friction` servirá para que el balón pierda velocidad poco a poco después del disparo. Sin esta fricción, el balón seguiría moviéndose indefinidamente con la misma velocidad.

Por último, crearemos el objeto `powerShot`:

```js
const powerShot = {
  charging: false,
  power: 0,
  minPower: 4,
  maxPower: 14,
  chargeSpeed: 0.18
};
```

Este objeto guarda el estado de la acción cargada.

* `charging` indica si el jugador está cargando el disparo.
* `power` guarda la potencia acumulada.
* `minPower` indica la potencia mínima del disparo.
* `maxPower` indica la potencia máxima permitida.
* `chargeSpeed` indica cuánto aumenta la potencia en cada frame.

Nuestro archivo JavaScript quedará así por ahora:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");

const WIDTH = canvas.width;
const HEIGHT = canvas.height;

const player = {
  x: 180,
  y: HEIGHT / 2,
  radius: 22,
  color: "#2d7ff9"
};

const ball = {
  x: 300,
  y: HEIGHT / 2,
  radius: 16,
  vx: 0,
  vy: 0,
  friction: 0.992
};

const powerShot = {
  charging: false,
  power: 0,
  minPower: 4,
  maxPower: 14,
  chargeSpeed: 0.18
};

function setState(text) {
  stateEl.textContent = text;
}
```

Con estas variables ya tenemos preparada la información básica de la escena.

Todavía no se verá nada en pantalla, pero ya hemos definido los datos que utilizaremos después para dibujar, actualizar y controlar el disparo cargado.

## Funciones auxiliares

Antes de empezar a dibujar y mover los elementos de la escena, vamos a preparar un par de funciones auxiliares.

Estas funciones no pertenecen solo a esta mini práctica. Son herramientas pequeñas que podemos reutilizar en muchos juegos y escenas interactivas.

La primera función será `clamp()`:

```js
function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value));
}
```

Esta función limita un valor para que nunca sea menor que min ni mayor que max.

Por ejemplo, si queremos que la potencia del disparo no supere un valor máximo, podremos usarla así:

```js
powerShot.power = clamp(powerShot.power, powerShot.minPower, powerShot.maxPower);
```

De esta forma, aunque la potencia siga aumentando mientras se mantiene pulsada la tecla, nunca pasará de `powerShot.maxPower`.

La segunda función será `distance()`:

```js
function distance(x1, y1, x2, y2) {
  return Math.hypot(x2 - x1, y2 - y1);
}
```

Esta función calcula la distancia entre dos puntos del canvas.

Más adelante la usaremos para comprobar si el jugador está lo bastante cerca del balón como para disparar.

Por ahora, nuestro archivo JavaScript quedará así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");

const WIDTH = canvas.width;
const HEIGHT = canvas.height;

const player = {
  x: 180,
  y: HEIGHT / 2,
  radius: 22,
  color: "#2d7ff9"
};

const ball = {
  x: 300,
  y: HEIGHT / 2,
  radius: 16,
  vx: 0,
  vy: 0,
  friction: 0.992
};

const powerShot = {
  charging: false,
  power: 0,
  minPower: 4,
  maxPower: 14,
  chargeSpeed: 0.18
};

function setState(text) {
  stateEl.textContent = text;
}

function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value));
}

function distance(x1, y1, x2, y2) {
  return Math.hypot(x2 - x1, y2 - y1);
}
```

Estas dos funciones nos ayudarán a mantener el código más claro.

En lugar de repetir cálculos cada vez que necesitemos limitar un valor o medir la distancia entre dos elementos, podremos llamar directamente a `clamp()` o `distance()`.

## Dibujar el fondo del campo

Ahora que ya tenemos preparadas las variables principales y algunas funciones auxiliares, vamos a empezar a dibujar en el `canvas`.

Lo primero será crear una función para dibujar el fondo del campo.

En esta mini práctica no necesitamos un campo completo con porterías, marcador o líneas complejas. Solo queremos una zona de juego sencilla que nos ayude a situar la escena.

```js
function drawBackground() {
  ctx.fillStyle = "#2c8f4a";
  ctx.fillRect(0, 0, WIDTH, HEIGHT);

  ctx.strokeStyle = "rgba(255, 255, 255, 0.35)";
  ctx.lineWidth = 3;

  ctx.beginPath();
  ctx.moveTo(WIDTH / 2, 0);
  ctx.lineTo(WIDTH / 2, HEIGHT);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(WIDTH / 2, HEIGHT / 2, 70, 0, Math.PI * 2);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(WIDTH / 2, HEIGHT / 2, 5, 0, Math.PI * 2);
  ctx.fillStyle = "#ffffff";
  ctx.fill();
}
```

La primera parte pinta todo el fondo del `canvas` de color verde:

```js
ctx.fillStyle = "#2c8f4a";
ctx.fillRect(0, 0, WIDTH, HEIGHT);
```

Después dibujamos una línea central:

```js
ctx.beginPath();
ctx.moveTo(WIDTH / 2, 0);
ctx.lineTo(WIDTH / 2, HEIGHT);
ctx.stroke();
```

Y también un círculo central:

```js
ctx.beginPath();
ctx.arc(WIDTH / 2, HEIGHT / 2, 70, 0, Math.PI * 2);
ctx.stroke();
```

Aunque esta escena no es un partido completo, estos elementos ayudan a mantener la conexión visual con Bot League.

Por ahora, nuestro archivo JavaScript quedará así:

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");

const WIDTH = canvas.width;
const HEIGHT = canvas.height;

const player = {
  x: 180,
  y: HEIGHT / 2,
  radius: 22,
  color: "#2d7ff9"
};

const ball = {
  x: 300,
  y: HEIGHT / 2,
  radius: 16,
  vx: 0,
  vy: 0,
  friction: 0.992
};

const powerShot = {
  charging: false,
  power: 0,
  minPower: 4,
  maxPower: 14,
  chargeSpeed: 0.18
};

function setState(text) {
  stateEl.textContent = text;
}

function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value));
}

function distance(x1, y1, x2, y2) {
  return Math.hypot(x2 - x1, y2 - y1);
}

function drawBackground() {
  ctx.fillStyle = "#2c8f4a";
  ctx.fillRect(0, 0, WIDTH, HEIGHT);

  ctx.strokeStyle = "rgba(255, 255, 255, 0.35)";
  ctx.lineWidth = 3;

  ctx.beginPath();
  ctx.moveTo(WIDTH / 2, 0);
  ctx.lineTo(WIDTH / 2, HEIGHT);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(WIDTH / 2, HEIGHT / 2, 70, 0, Math.PI * 2);
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(WIDTH / 2, HEIGHT / 2, 5, 0, Math.PI * 2);
  ctx.fillStyle = "#ffffff";
  ctx.fill();
}
```

Todavía no estamos llamando a esta función, así que no veremos nada nuevo en pantalla hasta que preparemos la función principal de dibujo.

De momento, solo hemos dejado lista una pieza más de la escena.

## Dibujar el jugador y el balón

Después de preparar el fondo del campo, vamos a dibujar los dos elementos principales de la escena:

* el jugador
* el balón

Empezaremos con una función para dibujar el jugador.

```js
function drawPlayer() {
  ctx.beginPath();
  ctx.arc(player.x, player.y, player.radius, 0, Math.PI * 2);
  ctx.fillStyle = player.color;
  ctx.fill();

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 3;
  ctx.stroke();
}
```

Esta función dibuja un círculo usando la posición y el radio que hemos guardado en el objeto `player`.

```js
ctx.arc(player.x, player.y, player.radius, 0, Math.PI * 2);
```

Los dos primeros valores indican la posición del centro del círculo.

El tercer valor indica su radio.

Los dos últimos valores indican el ángulo inicial y el ángulo final. En este caso usamos `0` y `Math.PI * 2` para dibujar una circunferencia completa.

Después, dibujaremos el balón:

```js
function drawBall() {
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
  ctx.fillStyle = "#ffffff";
  ctx.fill();

  ctx.strokeStyle = "#222222";
  ctx.lineWidth = 2;
  ctx.stroke();
}
```

De momento el balón será un círculo blanco con borde oscuro. Más adelante podremos moverlo modificando sus propiedades `x`, `y`, `vx` y `vy`.

Por ahora, añadimos estas dos funciones al archivo JavaScript:

```js
function drawPlayer() {
  ctx.beginPath();
  ctx.arc(player.x, player.y, player.radius, 0, Math.PI * 2);
  ctx.fillStyle = player.color;
  ctx.fill();

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 3;
  ctx.stroke();
}

function drawBall() {
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
  ctx.fillStyle = "#ffffff";
  ctx.fill();

  ctx.strokeStyle = "#222222";
  ctx.lineWidth = 2;
  ctx.stroke();
}
```

Con esto ya tenemos preparadas las funciones para pintar el jugador y el balón.

Todavía no aparecerán en pantalla porque aún no hemos creado la función general de dibujo, pero ya tenemos las piezas principales listas.

## Crear la función principal de dibujo

Ya hemos preparado funciones para dibujar el fondo del campo, el jugador y el balón.

Ahora vamos a crear una función principal llamada `draw()`. Esta función se encargará de limpiar el `canvas` y dibujar todos los elementos de la escena en el orden correcto.

```js
function draw() {
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  drawBackground();
  drawBall();
  drawPlayer();
}
```

La primera línea limpia todo el `canvas`:

```js
ctx.clearRect(0, 0, WIDTH, HEIGHT);
```

Esto es importante porque, cuando animemos la escena, dibujaremos muchas veces por segundo. Si no limpiamos el canvas antes de volver a dibujar, las posiciones anteriores se quedarían marcadas en pantalla.

Después llamamos a las funciones que ya hemos creado:

```js
drawBackground();
drawBall();
drawPlayer();
```

El orden importa.

Primero dibujamos el fondo, después el balón y finalmente el jugador. Si dibujásemos el fondo al final, taparía todo lo demás.

Para comprobar que todo funciona, podemos llamar una vez a la función `draw()` al final del archivo:

```js
draw();
```

De momento, el archivo JavaScript terminará así:

```js
function drawPlayer() {
  ctx.beginPath();
  ctx.arc(player.x, player.y, player.radius, 0, Math.PI * 2);
  ctx.fillStyle = player.color;
  ctx.fill();

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 3;
  ctx.stroke();
}

function drawBall() {
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
  ctx.fillStyle = "#ffffff";
  ctx.fill();

  ctx.strokeStyle = "#222222";
  ctx.lineWidth = 2;
  ctx.stroke();
}

function draw() {
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  drawBackground();
  drawBall();
  drawPlayer();
}

draw();
```

Si todo está correcto, al abrir la página ya deberíamos ver el campo, el balón y el jugador.

Todavía no hay movimiento ni interacción, pero ya tenemos preparada la parte visual básica de la escena.

## Preparar el Power Shot

Ya tenemos la escena básica dibujada en el `canvas`.

Ahora vamos a preparar la mecánica principal de esta mini práctica: el **Power Shot**.

La idea será la siguiente:

```text
pulsar Espacio → empezar a cargar
mantener Espacio → aumentar potencia
soltar Espacio → lanzar el balón
```

Para organizar esta lógica, vamos a crear varias funciones pequeñas.

La primera función será `startPowerShot()`:

```js
function startPowerShot() {
  if (powerShot.charging) {
    return;
  }

  powerShot.charging = true;
  powerShot.power = powerShot.minPower;

  setState("Cargando Power Shot...");
}
```

Esta función se encargará de iniciar la carga del disparo.

Primero comprobamos si el disparo ya se está cargando:

```js
if (powerShot.charging) {
  return;
}
```

Esto evita reiniciar la potencia muchas veces mientras la tecla sigue pulsada.

Después activamos la carga y asignamos la potencia mínima:

```js
powerShot.charging = true;
powerShot.power = powerShot.minPower;
```

Por último, actualizamos el mensaje del panel lateral:

```js
setState("Cargando Power Shot...");
```

La segunda función será `updatePowerShot()`:

```js
function updatePowerShot() {
  if (!powerShot.charging) {
    return;
  }

  powerShot.power += powerShot.chargeSpeed;
  powerShot.power = clamp(powerShot.power, powerShot.minPower, powerShot.maxPower);
}
```

Esta función aumenta la potencia mientras el jugador mantiene pulsada la tecla.

La línea más importante es esta:

```js
powerShot.power += powerShot.chargeSpeed;
```

Cada vez que se ejecute la función, la potencia aumentará un poco.

Después usamos `clamp()` para asegurarnos de que la potencia nunca supere el máximo permitido:

```js
powerShot.power = clamp(powerShot.power, powerShot.minPower, powerShot.maxPower);
```

De momento, el Power Shot no moverá el balón. Solo estamos preparando la carga.

Añadimos estas funciones al archivo JavaScript:

```js
function startPowerShot() {
  if (powerShot.charging) {
    return;
  }

  powerShot.charging = true;
  powerShot.power = powerShot.minPower;

  setState("Cargando Power Shot...");
}

function updatePowerShot() {
  if (!powerShot.charging) {
    return;
  }

  powerShot.power += powerShot.chargeSpeed;
  powerShot.power = clamp(powerShot.power, powerShot.minPower, powerShot.maxPower);
}
```

Con esto ya tenemos preparada la parte que permite empezar a cargar potencia y aumentarla poco a poco.

En la siguiente sección conectaremos esta lógica con el teclado.


## Cargar potencia con el teclado

Ya tenemos preparadas las funciones para iniciar y actualizar el Power Shot.

Ahora vamos a conectar esta mecánica con el teclado.

La carga empezará cuando el jugador pulse la tecla `Espacio`.

Para detectar esa pulsación, usaremos un evento `keydown`:

```js
document.addEventListener("keydown", (event) => {
  if (event.code === "Space") {
    event.preventDefault();
    startPowerShot();
  }
});
```

El evento `keydown` se ejecuta cuando una tecla empieza a pulsarse.

Dentro del evento comprobamos si la tecla pulsada es `Espacio`:

```js
if (event.code === "Space") {
  event.preventDefault();
  startPowerShot();
}
```

La línea `event.preventDefault()` evita que la barra espaciadora haga scroll en la página.

Después llamamos a `startPowerShot()` para empezar a cargar el disparo.

El disparo se lanzará cuando el jugador suelte la tecla. Para detectar ese momento, usaremos un evento `keyup`:

```js
document.addEventListener("keyup", (event) => {
  if (event.code === "Space") {
    releasePowerShot();
  }
});
```

El evento `keyup` se ejecuta cuando una tecla deja de estar pulsada.

En este punto, todavía no hemos creado la función `releasePowerShot()`. La prepararemos en la siguiente sección.

De momento, añadimos los eventos de teclado al final del archivo JavaScript:

```js
document.addEventListener("keydown", (event) => {
  if (event.code === "Space") {
    event.preventDefault();
    startPowerShot();
  }
});

document.addEventListener("keyup", (event) => {
  if (event.code === "Space") {
    releasePowerShot();
  }
});
```

Con esto ya tenemos conectada la primera parte de la mecánica:

```text
pulsar Espacio → empezar a cargar
```

En la siguiente sección completaremos la parte que falta:

```text
soltar Espacio → lanzar el balón
```

## Soltar la tecla para disparar

Ya hemos conectado la tecla `Espacio` con el inicio de la carga.

Ahora necesitamos completar la segunda parte de la mecánica: soltar la tecla para lanzar el balón.

Para eso vamos a crear la función `releasePowerShot()`.

```js
function releasePowerShot() {
  if (!powerShot.charging) {
    return;
  }

  powerShot.charging = false;

  ball.vx = powerShot.power;
  ball.vy = 0;

  setState(`Power Shot lanzado con potencia ${powerShot.power.toFixed(1)}`);

  powerShot.power = 0;
}
```

Lo primero que hacemos es comprobar si realmente hay un disparo cargándose:

```js
if (!powerShot.charging) {
  return;
}
```

Si no hay carga activa, salimos de la función.

Después detenemos la carga:

```js
powerShot.charging = false;
```

A continuación aplicamos la potencia acumulada al balón:

```js
ball.vx = powerShot.power;
ball.vy = 0;
```

En esta versión sencilla, el balón siempre sale hacia la derecha.

La propiedad `ball.vx` controla la velocidad horizontal del balón. Cuanto mayor sea el valor de `powerShot.power`, más rápido saldrá disparado.

La propiedad `ball.vy` controla la velocidad vertical. Como ahora vale `0`, el balón no sube ni baja.

Después mostramos un mensaje en el panel lateral:

```js
setState(`Power Shot lanzado con potencia ${powerShot.power.toFixed(1)}`);
```

Usamos `toFixed(1)` para mostrar la potencia con un decimal y evitar mensajes demasiado largos.

Por último, reiniciamos la potencia:

```js
powerShot.power = 0;
```

Añadimos esta función al archivo JavaScript:

```js
function releasePowerShot() {
  if (!powerShot.charging) {
    return;
  }

  powerShot.charging = false;

  ball.vx = powerShot.power;
  ball.vy = 0;

  setState(`Power Shot lanzado con potencia ${powerShot.power.toFixed(1)}`);

  powerShot.power = 0;
}
```

Con esto ya tenemos completa la lógica principal de la acción cargada:

```text
pulsar Espacio → empezar a cargar
mantener Espacio → acumular potencia
soltar Espacio → aplicar potencia al balón
```

Todavía nos falta actualizar el balón en cada frame para que realmente se mueva por el campo.

## Mover el balón

Ya hemos aplicado la potencia del Power Shot a la velocidad del balón.

Ahora necesitamos actualizar su posición en cada frame para que se mueva por el campo.

Para ello crearemos una función llamada `updateBall()`:

```js
function updateBall() {
  ball.x += ball.vx;
  ball.y += ball.vy;

  ball.vx *= ball.friction;
  ball.vy *= ball.friction;

  if (Math.abs(ball.vx) < 0.03) {
    ball.vx = 0;
  }

  if (Math.abs(ball.vy) < 0.03) {
    ball.vy = 0;
  }

  if (ball.x - ball.radius <= 0) {
    ball.x = ball.radius;
    ball.vx *= -1;
  }

  if (ball.x + ball.radius >= WIDTH) {
    ball.x = WIDTH - ball.radius;
    ball.vx *= -1;
  }

  if (ball.y - ball.radius <= 0) {
    ball.y = ball.radius;
    ball.vy *= -1;
  }

  if (ball.y + ball.radius >= HEIGHT) {
    ball.y = HEIGHT - ball.radius;
    ball.vy *= -1;
  }
}
```

Primero actualizamos la posición del balón usando su velocidad:

```js
ball.x += ball.vx;
ball.y += ball.vy;
```

La propiedad `vx` representa la velocidad horizontal.  
La propiedad `vy` representa la velocidad vertical.

Después aplicamos la fricción:

```js
ball.vx *= ball.friction;
ball.vy *= ball.friction;
```

Como `ball.friction` vale un poco menos que `1`, la velocidad se reduce lentamente en cada frame.

También hacemos que velocidades muy pequeñas se conviertan directamente en `0`:

```js
if (Math.abs(ball.vx) < 0.03) {
  ball.vx = 0;
}

if (Math.abs(ball.vy) < 0.03) {
  ball.vy = 0;
}
```

Esto evita que el balón siga moviéndose casi imperceptiblemente durante demasiado tiempo.

Por último, comprobamos los bordes del `canvas`.

Si el balón toca el borde izquierdo o derecho, invertimos su velocidad horizontal:

```js
ball.vx *= -1;
```

Si el balón toca el borde superior o inferior, invertimos su velocidad vertical:

```js
ball.vy *= -1;
```

Añadimos la función al archivo JavaScript:

```js
function updateBall() {
  ball.x += ball.vx;
  ball.y += ball.vy;

  ball.vx *= ball.friction;
  ball.vy *= ball.friction;

  if (Math.abs(ball.vx) < 0.03) {
    ball.vx = 0;
  }

  if (Math.abs(ball.vy) < 0.03) {
    ball.vy = 0;
  }

  if (ball.x - ball.radius <= 0) {
    ball.x = ball.radius;
    ball.vx *= -1;
  }

  if (ball.x + ball.radius >= WIDTH) {
    ball.x = WIDTH - ball.radius;
    ball.vx *= -1;
  }

  if (ball.y - ball.radius <= 0) {
    ball.y = ball.radius;
    ball.vy *= -1;
  }

  if (ball.y + ball.radius >= HEIGHT) {
    ball.y = HEIGHT - ball.radius;
    ball.vy *= -1;
  }
}
```

Con esto el balón ya tiene movimiento, fricción y rebote contra los límites del campo.

Todavía falta conectar esta función con el bucle principal para que se ejecute continuamente.

## Dibujar la barra de potencia

Ya tenemos preparada la carga del Power Shot y también hemos visto cómo aplicar esa potencia al balón.

Ahora vamos a dibujar una barra de potencia para que el jugador pueda ver cuánta fuerza está acumulando mientras mantiene pulsada la tecla `Espacio`.

Crearemos una función llamada `drawPowerBar()`:

```js
function drawPowerBar() {
  if (!powerShot.charging) {
    return;
  }

  const barWidth = 90;
  const barHeight = 10;
  const x = player.x - barWidth / 2;
  const y = player.y - player.radius - 24;

  const ratio = powerShot.power / powerShot.maxPower;

  ctx.fillStyle = "#222222";
  ctx.fillRect(x, y, barWidth, barHeight);

  ctx.fillStyle = "#ffd54a";
  ctx.fillRect(x, y, barWidth * ratio, barHeight);

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 2;
  ctx.strokeRect(x, y, barWidth, barHeight);
}
```

Lo primero que hacemos es comprobar si el Power Shot se está cargando:

```js
if (!powerShot.charging) {
  return;
}
```

Si el jugador no está cargando el disparo, no dibujamos la barra.

Después definimos el tamaño y la posición de la barra:

```js
const barWidth = 90;
const barHeight = 10;
const x = player.x - barWidth / 2;
const y = player.y - player.radius - 24;
```

La barra se dibuja encima del jugador. Para centrarla, restamos la mitad de su anchura a la posición `x` del jugador.

A continuación calculamos la proporción de carga:

```js
const ratio = powerShot.power / powerShot.maxPower;
```

Esta variable tendrá un valor entre `0` y `1`.

Por ejemplo:

* si la potencia está a la mitad, `ratio` valdrá aproximadamente `0.5`
* si la potencia está al máximo, `ratio` valdrá `1`

Usamos ese valor para decidir cuánto debe rellenarse la barra:

```js
ctx.fillRect(x, y, barWidth * ratio, barHeight);
```

Añadimos la función al archivo JavaScript:

```js
function drawPowerBar() {
  if (!powerShot.charging) {
    return;
  }

  const barWidth = 90;
  const barHeight = 10;
  const x = player.x - barWidth / 2;
  const y = player.y - player.radius - 24;

  const ratio = powerShot.power / powerShot.maxPower;

  ctx.fillStyle = "#222222";
  ctx.fillRect(x, y, barWidth, barHeight);

  ctx.fillStyle = "#ffd54a";
  ctx.fillRect(x, y, barWidth * ratio, barHeight);

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 2;
  ctx.strokeRect(x, y, barWidth, barHeight);
}
```

Con esta función ya podemos representar visualmente la carga del disparo.

De momento, la barra todavía no aparecerá porque nos falta llamarla desde la función principal de dibujo.


## Crear el bucle principal

Ya tenemos preparadas las piezas principales de la escena:

* el fondo del campo
* el jugador
* el balón
* la carga del Power Shot
* el movimiento del balón
* la barra de potencia

Ahora necesitamos conectar todo dentro de un bucle principal.

En los juegos y animaciones, el bucle principal se encarga de repetir continuamente dos tareas:

```text
actualizar → dibujar
```

Primero actualizamos los datos de la escena.  
Después dibujamos la escena con esos datos actualizados.

Para organizarlo, crearemos una función `update()`:

```js
function update() {
  updatePowerShot();
  updateBall();
}
```

Esta función actualiza la potencia del Power Shot y la posición del balón.

Después modificaremos la función `draw()` para incluir también la barra de potencia:

```js
function draw() {
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  drawBackground();
  drawBall();
  drawPlayer();
  drawPowerBar();
}
```

La barra se dibuja después del jugador para que quede visible por encima de la escena.

Por último, crearemos la función `loop()`:

```js
function loop() {
  update();
  draw();

  requestAnimationFrame(loop);
}
```

La función `requestAnimationFrame()` le pide al navegador que vuelva a ejecutar `loop()` antes del siguiente repintado de pantalla.

Esto permite crear una animación fluida sin tener que usar temporizadores manuales.

Al final del archivo, sustituimos la llamada suelta a `draw()` por esta llamada:

```js
loop();
```

De esta forma, la escena ya no se dibuja una sola vez. Ahora se actualiza y se dibuja continuamente.

El bloque final quedará así:

```js
function update() {
  updatePowerShot();
  updateBall();
}

function draw() {
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  drawBackground();
  drawBall();
  drawPlayer();
  drawPowerBar();
}

function loop() {
  update();
  draw();

  requestAnimationFrame(loop);
}

loop();
```

Con esto ya tenemos la mini práctica funcionando.

Ahora podemos mantener pulsada la tecla `Espacio`, ver cómo crece la barra de potencia y soltar la tecla para lanzar el balón.

## Reiniciar la escena

La escena ya permite cargar potencia y lanzar el balón, pero puede ser útil volver al estado inicial sin tener que recargar la página.

Para ello vamos a crear una función `resetScene()`.

Esta función colocará el balón en su posición inicial, pondrá su velocidad a cero y reiniciará el Power Shot.

```js
function resetScene() {
  ball.x = 300;
  ball.y = HEIGHT / 2;
  ball.vx = 0;
  ball.vy = 0;

  powerShot.charging = false;
  powerShot.power = 0;

  setState("Escena reiniciada");
}
```

También vamos a permitir que el jugador reinicie la escena pulsando la tecla `R`.

Para ello añadimos esta comprobación dentro del evento `keydown`:

```js
if (event.key === "r" || event.key === "R") {
  resetScene();
}
```

El evento completo quedará así:

```js
document.addEventListener("keydown", (event) => {
  if (event.code === "Space") {
    event.preventDefault();
    startPowerShot();
  }

  if (event.key === "r" || event.key === "R") {
    resetScene();
  }
});
```

Con esto podremos volver a colocar el balón en su posición inicial cuando queramos probar de nuevo la mecánica.

El reinicio no borra el jugador porque en esta mini práctica el jugador siempre permanece en la misma posición.

## Mejoras opcionales

La mini práctica ya cumple su objetivo principal: mantener pulsada una tecla, cargar potencia, soltar la tecla y aplicar esa potencia al balón.

A partir de aquí, puedes ampliar la escena de muchas formas distintas.

Algunas ideas posibles son:

* Permitir que el jugador se mueva con las flechas del teclado.
* Añadir una dirección de disparo en lugar de lanzar siempre hacia la derecha.
* Dibujar una flecha que indique hacia dónde saldrá el balón.
* Cambiar el color de la barra cuando la potencia esté cerca del máximo.
* Añadir un sonido cuando se lanza el Power Shot.
* Crear un tiempo de recarga para que no se pueda disparar continuamente.
* Hacer que el balón deje una pequeña estela después del disparo.
* Añadir una diana o zona objetivo en el campo.
* Contar cuántos disparos hacen falta para acertar en la diana.
* Usar la misma mecánica para otra acción diferente, como un salto, un sprint o una habilidad especial.

No es necesario implementar todas estas mejoras.

La idea es elegir una pequeña ampliación y trabajarla con calma, entendiendo qué variables nuevas hacen falta y en qué parte del programa habría que integrarlas.

Recuerda la estructura principal de la mecánica:

```text
estado de la acción → teclado → actualización → dibujo → acción final
```

Esa estructura es más importante que el caso concreto del disparo.

Si entiendes cómo se organiza el Power Shot, podrás adaptar la misma idea a muchas otras situaciones dentro de un juego.

## Conclusiones

En esta sesión hemos construido una escena sencilla inspirada en Bot League para trabajar una mecánica muy habitual en videojuegos: las acciones cargadas.

La práctica se ha centrado en una idea concreta:

```text
mantener tecla → cargar potencia → soltar tecla → ejecutar acción
```

Para conseguirlo, hemos usado varias piezas importantes:

* un objeto para guardar el estado del Power Shot
* eventos de teclado para iniciar y soltar la carga
* una función de actualización para aumentar la potencia frame a frame
* una barra visual para representar la carga
* una función de disparo para aplicar la potencia acumulada al balón
* un bucle principal para actualizar y dibujar la escena continuamente

Aunque el ejemplo usa un disparo, la idea se puede adaptar a muchas otras mecánicas: saltos cargados, golpes con potencia, habilidades especiales, impulsos temporales o cualquier acción que dependa del tiempo que el jugador mantiene pulsada una tecla.

Lo importante no es memorizar el código, sino entender cómo se organiza la lógica:

```text
estado + entrada del usuario + actualización + dibujo + resultado
```

Ese patrón aparece constantemente en juegos, animaciones y aplicaciones interactivas.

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