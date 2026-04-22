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

# Autor

 [Jesús Parrado Alameda](https://github.com/jesusgpa) (jesusgpa)

![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/logos-urjc-gsyc-peloto-jderobot.png)
# Creditos
* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* Creado a partir del contenido generado por el profesor [Juan Gonzalez-Gomez](https://github.com/Obijuan)
# Licencia
![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/attribution-share-alike-creative-commons-license.png)
# Enlaces
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)