* Tiempo: 2h
* Fecha: Jueves, 08 de Mayo de 2026

# Retro Starfighter Trench Run

![Retro Starfighter Trench Run](URL_DE_LA_IMAGEN)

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