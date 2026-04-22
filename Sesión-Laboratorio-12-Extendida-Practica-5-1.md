# Sesión Laboratorio 12 Extendida: Práctica 5-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 23 de Abril de 2026

# Brut y los Yelis en busca de la gema mágica

![Brut y los Yelis en busca de la gema mágica](https://github.com/jesusgpa/2025-2026-CSAAI/raw/main/L12E/Images/brut-y-los-yelis-en-busca-de-la-gema-magica.png)

## Objetivos de la sesión:

* Construir una pequeña escena animada con `canvas`
* Crear varios personajes con comportamiento autónomo
* Programar a **Brut** como líder del grupo
* Programar varios **Yelis** con personalidades distintas
* Hacer que los personajes reaccionen a la posición de una gema
* Trabajar una base reutilizable para crear bots con lógica propia

## Contenido

* Una misión sencilla para trabajar bots
* Preparar la interfaz y el `canvas`
* Dibujar a Brut, a los Yelis y a la gema
* Mover personajes sobre el escenario
* Hacer que Brut busque la gema
* Dar personalidad a los Yelis
* Mejoras opcionales
* Conclusiones
* Autor
* Créditos
* Licencia
* Enlaces

## Una misión sencilla para trabajar bots

En esta sesión vamos a trabajar con `bots`. La idea es crear una pequeña simulación en la que varios personajes se muevan por un `canvas` y reaccionen al entorno con reglas sencillas.

El protagonista será **Brut**, un jefe de aspecto siniestro que dirige a un grupo de secuaces llamados **Yelis**. Todos están buscando una gema mágica escondida en el laboratorio.

Aunque comparten el mismo objetivo, no todos se comportarán igual:

* Brut actuará como líder
* un Yeli seguirá a Brut
* otro correrá hacia la gema cuando la detecte
* otro se moverá de forma más errática

La gracia de esta práctica está justo ahí: **varios personajes, varias reglas, una sola escena**.

## Preparar la interfaz y el canvas

Antes de empezar con la lógica, necesitamos una interfaz sencilla:

* un título
* un canvas
* una pequeña zona de estado
* un botón para recolocar la gema
* un botón para reiniciar la escena

`brut-yelis.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brut y los Yelis en busca de la gema mágica</title>
  <link rel="stylesheet" href="brut-yelis.css">
  <script src="brut-yelis.js" defer></script>
</head>
<body>
  <main class="app">
    <header class="header">
      <h1>Brut y los Yelis en busca de la gema mágica</h1>
      <p>
        Una pequeña simulación en canvas con varios personajes,
        cada uno con su propia lógica.
      </p>
    </header>

    <section class="layout">
      <section class="stage">
        <canvas id="gameCanvas" width="900" height="520"></canvas>
      </section>

      <aside class="panel">
        <div class="block">
          <h2>Estado</h2>
          <p id="state">En espera</p>
        </div>

        <div class="block">
          <h2>Controles</h2>
          <div class="buttons">
            <button id="relocateBtn">Mover gema</button>
            <button id="resetBtn">Reiniciar</button>
          </div>
        </div>

        <div class="block">
          <h2>Personajes</h2>
          <ul>
            <li><strong>Brut</strong>: líder del grupo</li>
            <li><strong>Yeli 1</strong>: seguidor</li>
            <li><strong>Yeli 2</strong>: impulsivo</li>
            <li><strong>Yeli 3</strong>: despistado</li>
          </ul>
        </div>
      </aside>
    </section>
  </main>
</body>
</html>
```

### Elementos principales

En este documento aparecen varios elementos importantes:

* `gameCanvas`, donde dibujaremos toda la escena
* `state`, para mostrar lo que está ocurriendo
* `relocateBtn`, para mover la gema a otra posición
* `resetBtn`, para reiniciar la simulación

Con esto ya tenemos una base suficiente para empezar.

## Un diseño sencillo para trabajar con claridad

Como en esta sesión el objetivo principal es programar el comportamiento de los personajes, no necesitamos una interfaz compleja. Aun así, conviene que la página quede ordenada y fácil de leer.

`brut-yelis.css`

```css
:root {
  --bg: #10131a;
  --panel: #1b2232;
  --panel-2: #242d42;
  --text: #f4f7ff;
  --muted: #b6c2dd;
  --accent: #8eb7ff;
  --yellow: #ffd54a;
  --gem: #b05cff;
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
  background: #161c28;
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

.buttons {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

button {
  border: none;
  border-radius: 12px;
  padding: 12px 16px;
  background: var(--accent);
  color: #0f1725;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  filter: brightness(1.05);
}

ul {
  margin: 0;
  padding-left: 18px;
  line-height: 1.6;
}
```

### Qué define esta hoja de estilos

* la estructura general de la página
* la zona principal donde se mostrará el canvas
* el panel lateral con estado y controles
* un diseño claro para trabajar durante la clase

No estamos buscando un acabado final de videojuego. Estamos buscando una base limpia para pensar mejor el código.

## Preparar el escenario y las referencias principales

Ahora vamos a empezar con JavaScript.

Lo primero será:

* obtener el `canvas` y su contexto
* obtener las referencias del documento
* definir el tamaño del escenario

`brut-yelis.js`

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const stateEl = document.getElementById("state");
const relocateBtn = document.getElementById("relocateBtn");
const resetBtn = document.getElementById("resetBtn");

const WIDTH = canvas.width;
const HEIGHT = canvas.height;
```

### Elementos que vamos a utilizar

* `canvas`, que representa el área de dibujo
* `ctx`, que nos permite dibujar sobre el canvas
* `stateEl`, para informar del estado actual
* `relocateBtn` y `resetBtn`, para controlar la escena
* `WIDTH` y `HEIGHT`, para trabajar más cómodamente con el tamaño del escenario

## Variables de estado

Además de las referencias al documento, necesitamos algunas variables para guardar la información principal de la escena.

```js
let gem = null;
let brut = null;
let yelis = [];
let animationId = null;
```

### Qué guarda cada variable

* `gem` guardará la posición de la gema
* `brut` representará al líder
* `yelis` almacenará el grupo de secuaces
* `animationId` nos permitirá controlar la animación

## Funciones auxiliares

Antes de construir los personajes, vamos a crear algunas funciones pequeñas que usaremos varias veces.

```js
function setState(text) {
  stateEl.textContent = text;
}

function random(min, max) {
  return Math.random() * (max - min) + min;
}

function distance(x1, y1, x2, y2) {
  return Math.hypot(x2 - x1, y2 - y1);
}

function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value));
}
```

### Qué hace cada función

* `setState()` actualiza el texto del estado
* `random()` devuelve un número aleatorio dentro de un rango
* `distance()` calcula la distancia entre dos puntos
* `clamp()` evita que un valor salga de unos límites

Son funciones pequeñas, pero nos ahorran repetir lógica una y otra vez.

## Dibujar el fondo del laboratorio

Antes de dibujar personajes, conviene que el escenario tenga algo de vida.

```js
function drawBackground() {
  ctx.fillStyle = "#161c28";
  ctx.fillRect(0, 0, WIDTH, HEIGHT);

  ctx.fillStyle = "#1d2636";
  for (let i = 0; i < WIDTH; i += 60) {
    ctx.fillRect(i, HEIGHT - 80, 40, 80);
  }

  ctx.strokeStyle = "#263248";
  ctx.lineWidth = 2;

  for (let x = 0; x < WIDTH; x += 80) {
    ctx.beginPath();
    ctx.moveTo(x, 0);
    ctx.lineTo(x, HEIGHT);
    ctx.stroke();
  }

  for (let y = 0; y < HEIGHT; y += 80) {
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(WIDTH, y);
    ctx.stroke();
  }
}
```

### Qué conseguimos con este paso

No estamos haciendo un laboratorio espectacular, pero sí un fondo suficiente para que el canvas no parezca un solar recién asfaltado.

## Crear la gema

La gema será el objetivo común de todos los personajes.

```js
function createGem() {
  gem = {
    x: random(120, WIDTH - 120),
    y: random(100, HEIGHT - 120),
    radius: 18
  };
}
```

Y su dibujo:

```js
function drawGem() {
  ctx.save();
  ctx.translate(gem.x, gem.y);

  ctx.fillStyle = "#b05cff";
  ctx.beginPath();
  ctx.moveTo(0, -22);
  ctx.lineTo(16, 0);
  ctx.lineTo(0, 22);
  ctx.lineTo(-16, 0);
  ctx.closePath();
  ctx.fill();

  ctx.strokeStyle = "#f3ddff";
  ctx.lineWidth = 2;
  ctx.stroke();

  ctx.restore();
}
```

### Qué hace este bloque

* coloca la gema en una posición aleatoria
* la representa como una figura sencilla
* la convierte en el objetivo visible de la escena

## Crear una base común para los personajes

Ahora vamos con lo importante.

Brut y los Yelis comparten varias cosas:

* posición
* velocidad
* tamaño
* color
* capacidad de moverse hacia un objetivo

Por eso vamos a crear una clase base.

```js
class Character {
  constructor(x, y, radius, speed) {
    this.x = x;
    this.y = y;
    this.radius = radius;
    this.speed = speed;
  }

  moveTowards(targetX, targetY, factor = 1) {
    const dx = targetX - this.x;
    const dy = targetY - this.y;
    const dist = Math.hypot(dx, dy);

    if (dist > 0.001) {
      this.x += (dx / dist) * this.speed * factor;
      this.y += (dy / dist) * this.speed * factor;
    }

    this.x = clamp(this.x, this.radius, WIDTH - this.radius);
    this.y = clamp(this.y, this.radius, HEIGHT - this.radius);
  }
}
```

### Por qué este paso es importante

Aquí estamos construyendo la base reutilizable de la práctica.

Si todos los personajes pueden moverse usando la misma lógica básica, luego solo tendremos que cambiar **las decisiones**, no reescribir el movimiento veinte veces.

## Programar a Brut

Brut será el líder del grupo. Su lógica será sencilla: avanzar hacia la gema.

```js
class Brut extends Character {
  constructor(x, y) {
    super(x, y, 24, 1.2);
    this.name = "Brut";
  }

  update() {
    this.moveTowards(gem.x, gem.y);
  }

  draw() {
    ctx.save();
    ctx.translate(this.x, this.y);

    ctx.fillStyle = "#111";
    ctx.beginPath();
    ctx.arc(0, -18, 16, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillRect(-14, -4, 28, 42);

    ctx.strokeStyle = "#f1c27d";
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.moveTo(8, -20);
    ctx.lineTo(28, -12);
    ctx.stroke();

    ctx.fillStyle = "#fff";
    ctx.font = "12px Arial";
    ctx.textAlign = "center";
    ctx.fillText("Brut", 0, -34);

    ctx.restore();
  }
}
```

### Qué hace Brut

* se mueve hacia la gema
* actúa como referencia para los Yelis
* tiene un dibujo propio y reconocible

No hace falta que Brut sea un genio estratégico. Basta con que su comportamiento sea claro.


## Programar a los Yelis

Ahora vamos a crear tres Yelis con personalidades distintas.

```js
class Yeli extends Character {
  constructor(x, y, role) {
    super(x, y, 16, 1.5);
    this.role = role;
    this.wanderAngle = random(0, Math.PI * 2);
    this.wanderTimer = 0;
  }

  update() {
    if (this.role === "follower") {
      this.followBrut();
    } else if (this.role === "runner") {
      this.seekGem();
    } else if (this.role === "wanderer") {
      this.wander();
    }
  }

  followBrut() {
    const d = distance(this.x, this.y, brut.x, brut.y);

    if (d > 70) {
      this.moveTowards(brut.x, brut.y);
    } else {
      this.moveTowards(brut.x + 30, brut.y + 10, 0.4);
    }
  }

  seekGem() {
    const dGem = distance(this.x, this.y, gem.x, gem.y);

    if (dGem < 220) {
      this.moveTowards(gem.x, gem.y, 1.25);
    } else {
      this.followBrut();
    }
  }

  wander() {
    this.wanderTimer--;

    if (this.wanderTimer <= 0) {
      this.wanderAngle = random(0, Math.PI * 2);
      this.wanderTimer = 40 + Math.floor(random(0, 40));
    }

    this.x += Math.cos(this.wanderAngle) * this.speed * 0.7;
    this.y += Math.sin(this.wanderAngle) * this.speed * 0.7;

    this.x = clamp(this.x, this.radius, WIDTH - this.radius);
    this.y = clamp(this.y, this.radius, HEIGHT - this.radius);

    const dGem = distance(this.x, this.y, gem.x, gem.y);
    if (dGem < 120) {
      this.moveTowards(gem.x, gem.y, 0.9);
    }
  }

  draw() {
    ctx.save();
    ctx.translate(this.x, this.y);

    ctx.fillStyle = "#ffd54a";
    ctx.beginPath();
    ctx.arc(0, 0, this.radius, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = "#dbe7ff";
    ctx.beginPath();
    ctx.arc(-6, -2, 5, 0, Math.PI * 2);
    ctx.arc(6, -2, 5, 0, Math.PI * 2);
    ctx.fill();

    ctx.strokeStyle = "#444";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(-6, -2, 8, 0, Math.PI * 2);
    ctx.arc(6, -2, 8, 0, Math.PI * 2);
    ctx.stroke();

    ctx.fillStyle = "#2b6cff";
    ctx.fillRect(-10, 8, 20, 12);

    ctx.fillStyle = "#fff";
    ctx.font = "11px Arial";
    ctx.textAlign = "center";
    ctx.fillText(this.role, 0, -22);

    ctx.restore();
  }
}
```

### Qué hace cada Yeli

* `follower`: sigue a Brut si se aleja demasiado
* `runner`: corre hacia la gema cuando la detecta
* `wanderer`: se mueve de forma errática, pero puede reaccionar si la gema está cerca

Aquí está el corazón de la práctica: **mismo tipo de personaje, reglas distintas**.

## Crear la escena inicial

Ahora necesitamos una función para colocar a Brut, a los Yelis y a la gema al empezar.

```js
function setupScene() {
  createGem();

  brut = new Brut(120, HEIGHT / 2);

  yelis = [
    new Yeli(70, HEIGHT / 2 - 40, "follower"),
    new Yeli(90, HEIGHT / 2 + 30, "runner"),
    new Yeli(60, HEIGHT / 2 + 80, "wanderer")
  ];

  setState("Brut y los Yelis buscan la gema");
}
```

### Qué conseguimos aquí

Dejamos la escena lista con una composición simple y controlada, ideal para empezar a probar el comportamiento.


## Detectar cuándo alguien alcanza la gema

La práctica gana mucho si detectamos el momento en que alguien llega al objetivo.

```js
function checkGemFound() {
  const brutClose = distance(brut.x, brut.y, gem.x, gem.y) < brut.radius + gem.radius;

  if (brutClose) {
    setState("Brut ha encontrado la gema");
    return true;
  }

  for (const yeli of yelis) {
    const yeliClose = distance(yeli.x, yeli.y, gem.x, gem.y) < yeli.radius + gem.radius;

    if (yeliClose) {
      setState(`Un Yeli (${yeli.role}) ha encontrado la gema`);
      return true;
    }
  }

  return false;
}
```

### Por qué este paso también es importante

Hasta aquí, los personajes se mueven. Pero una simulación mejora mucho cuando **pasa algo**.

Detectar la llegada a la gema permite:

* mostrar un resultado visible
* dar sentido al movimiento
* preparar ampliaciones para después

## Construir el bucle principal

Ya tenemos casi todas las piezas. Ahora toca montar la animación.

```js
function update() {
  brut.update();
  yelis.forEach((yeli) => yeli.update());
}

function draw() {
  drawBackground();
  drawGem();
  brut.draw();
  yelis.forEach((yeli) => yeli.draw());
}

function loop() {
  update();
  draw();

  checkGemFound();

  animationId = requestAnimationFrame(loop);
}
```

### Qué hace este bloque

* actualiza a todos los personajes
* dibuja la escena completa
* comprueba si alguien ha encontrado la gema
* solicita el siguiente frame

Con esto ya tenemos la simulación viva.

## Conectar los controles y dejar la interfaz preparada

Solo nos falta conectar los botones y arrancar el programa.

```js
function resetScene() {
  cancelAnimationFrame(animationId);
  setupScene();
  loop();
}

relocateBtn.addEventListener("click", () => {
  createGem();
  setState("La gema ha cambiado de sitio");
});

resetBtn.addEventListener("click", resetScene);

setupScene();
loop();
```

### Qué hace este bloque

* conecta el botón **Mover gema** con la creación de una nueva gema
* conecta el botón **Reiniciar** con el reinicio completo de la escena
* prepara el estado inicial
* pone en marcha la animación

Y con esto, la versión guiada de la práctica ya queda funcional:

* hay un `canvas`
* hay personajes
* hay un objetivo
* hay comportamientos distintos
* la escena se anima en tiempo real

## Qué hemos construido en esta primera hora

En esta parte guiada hemos construido una base bastante útil:

* una interfaz sencilla
* un escenario en `canvas`
* una gema como objetivo
* una clase base para personajes
* un líder
* varios bots con personalidad
* detección del objetivo
* un bucle de animación funcional

## Posibles mejoras

La versión que hemos construido en esta sesión ya permite trabajar una base real de comportamiento autónomo. A partir de aquí, se pueden plantear varias mejoras interesantes.

Algunas opciones razonables son estas:

* añadir más Yelis con nuevas personalidades
* hacer que Brut espere a su grupo si se separa demasiado
* mostrar el estado actual de cada personaje
* recolocar automáticamente la gema cuando alguien la encuentre
* añadir obstáculos simples
* dar a los Yelis pequeños cambios visuales
* hacer que uno de los Yelis proteja a Brut en lugar de ir a por la gema

Estas mejoras no son necesarias para la primera parte de la clase, pero son perfectas para el tiempo libre posterior.

## Conclusiones

En esta sesión hemos construido una pequeña simulación con varios personajes autónomos sobre canvas.

Para hacerlo, hemos trabajado varios elementos importantes:

* dibujo en `canvas`
* animación con `requestAnimationFrame()`
* movimiento en 2D
* clases y objetos en JavaScript
* detección de distancias
* bots con lógica propia
* una estructura reutilizable para escenas más complejas

Lo más importante no es la gema ni el laboratorio. Lo importante es que cada personaje **decide** qué hacer con reglas distintas. Y ahí empieza lo interesante.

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