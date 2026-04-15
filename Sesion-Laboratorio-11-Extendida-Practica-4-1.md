# Sesión Laboratorio 11 Extendida: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 16 de Abril de 2026

**Objetivos de la sesión**:
  - Añadir un modo VAR a Beat The Word
  - Grabar el intento del jugador utilizando el micrófono del navegador
  - Reproducir la grabación al terminar la ronda
  - Trabajar una mejora útil sin rehacer la práctica completa

## Contenido

* Una jugada que merece revisión
* La interfaz del modo VAR
* Una secuencia fija para la ronda
* Empezar a grabar
* Reproducir el intento
* Mejoras opcionales
* Conclusiones
* Autores
* Licencia
* Enlaces

## Una jugada que merece revisión

En esta sesión de práctica, vamos a centrarnos en una mejora concreta que añade valor al juego: el modo VAR.

La idea es sencilla.

Cuando el jugador active esta opción, la ronda se grabará utilizando el micrófono del navegador. Al terminar, podrá reproducir el audio y revisar su intento. No vamos a analizar automáticamente la voz ni a decidir si la respuesta es correcta. Ese sería un paso más avanzado, pero hoy nos centraremos en construir la base del modo VAR.

Esta mejora tiene varias ventajas:

* añade una funcionalidad nueva de verdad
* obliga a trabajar flujo, estado y permisos
* permite revisar una ronda después de jugarla

Vamos a construir una versión reducida, centrada en esta mejora.

## La interfaz del modo VAR

Antes de empezar con la grabación, necesitamos una interfaz sencilla para controlar la ronda y revisar el resultado.

En esta sesión no vamos a utilizar la versión completa de Beat The Word. Para trabajar esta mejora con más claridad, vamos a construir una versión reducida con los elementos justos:

* una zona principal donde se mostrará la palabra actual
* un indicador del estado de la partida
* una casilla para activar o no el modo VAR
* botones para empezar, detener y reproducir la grabación
* un pequeño registro de eventos
* un reproductor de audio para revisar el intento al final

La idea es centrarnos en el flujo de la mejora, no en el aspecto visual completo del juego.

`beat-the-word-var.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Beat The Word con modo VAR</title>
  <link rel="stylesheet" href="beat-the-word-var.css">
  <script src="beat-the-word-var.js" defer></script>
</head>
<body>
  <main class="app">
    <header class="header">
      <h1>Beat The Word con modo VAR</h1>
      <p>
        Reproduce una secuencia de palabras y, si activas el modo VAR,
        graba tu intento para revisarlo al final.
      </p>
    </header>

    <section class="layout">
      <section class="stage">
        <div id="word" class="word">Pulsa “Empezar”</div>
        <div id="state" class="state">En espera</div>
      </section>

      <aside class="panel">
        <label class="checkbox-row">
          <input type="checkbox" id="recordAudio">
          Activar modo VAR
        </label>

        <div class="buttons">
          <button id="startBtn">Empezar partida</button>
          <button id="stopBtn" disabled>Detener</button>
          <button id="replayBtn" disabled>Reproducir grabación</button>
        </div>

        <div class="block">
          <h2>Registro</h2>
          <div id="log" class="log">Aquí aparecerán los eventos de la ronda.</div>
        </div>

        <div class="block">
          <h2>Última grabación</h2>
          <audio id="player" controls></audio>
        </div>
      </aside>
    </section>
  </main>
</body>
</html>
```

### Elementos principales

En este documento aparecen varios elementos importantes:

* `word`, donde mostraremos la palabra actual de la ronda
* `state`, para indicar si el juego está en espera, preparando, jugando o terminado
* `recordAudio`, que activa o no la grabación
* `startBtn`, `stopBtn` y `replayBtn`, para controlar la partida
* `log`, donde iremos mostrando eventos importantes
* `player`, que permitirá reproducir el audio grabado al terminar

Con esto ya tenemos una base suficiente para empezar a trabajar la mejora.

## Un diseño sencillo para trabajar con claridad

Como en esta sesión el objetivo principal es implementar el modo VAR, no necesitamos una interfaz muy compleja. Aun así, conviene dar al juego un aspecto claro y ordenado para que se distingan bien sus distintas partes.

En esta hoja de estilos vamos a definir:

* la estructura general de la página
* la zona principal donde se mostrará la palabra actual
* el panel lateral con los controles
* el registro de eventos
* el reproductor de audio

`beat-the-word-var.css`

```css
:root {
  --bg: #10131a;
  --panel: #1a2030;
  --panel-2: #242c40;
  --text: #f3f6ff;
  --muted: #b9c2d9;
  --accent: #8fb3ff;
  --ok: #65d38a;
  --bad: #ff7a7a;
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
  max-width: 1000px;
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
  grid-template-columns: 1.2fr 0.8fr;
  gap: 16px;
}

.stage,
.panel {
  background: var(--panel);
  border-radius: 20px;
  padding: 20px;
}

.stage {
  min-height: 360px;
  display: grid;
  place-items: center;
  text-align: center;
}

.word {
  font-size: clamp(2.2rem, 6vw, 5rem);
  font-weight: 800;
  opacity: 0.45;
  transform: scale(0.96);
  transition: transform 180ms ease, opacity 180ms ease;
}

.word.active {
  opacity: 1;
  transform: scale(1.06);
}

.state {
  margin-top: 16px;
  color: var(--muted);
  font-weight: 700;
}

.panel {
  display: grid;
  gap: 16px;
}

.checkbox-row {
  display: flex;
  gap: 10px;
  align-items: center;
  font-weight: 700;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

button {
  border: 0;
  border-radius: 14px;
  padding: 12px 16px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  background: var(--accent);
  color: #10131a;
}

button:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.block h2 {
  margin-top: 0;
  font-size: 1rem;
}

.log {
  min-height: 120px;
  max-height: 200px;
  overflow: auto;
  border-radius: 14px;
  padding: 12px;
  background: rgba(0,0,0,0.18);
  color: var(--muted);
  line-height: 1.45;
}

audio {
  width: 100%;
}

@media (max-width: 800px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .stage {
    min-height: 260px;
  }
}
```

## Algunas ideas importantes

Aunque esta hoja de estilos es sencilla, ya aparecen varias decisiones útiles:

* se utiliza grid para dividir la interfaz en dos zonas
* `.stage` se usa como espacio principal para mostrar la palabra actual
* `.panel` agrupa los controles y la revisión de la ronda
* `.word.active` permite resaltar visualmente la palabra cuando está en pantalla
* el diseño se adapta a pantallas más pequeñas con una media query

No estamos buscando un acabado final, sino una interfaz lo bastante clara como para trabajar cómodamente con la lógica del modo VAR.

## Una secuencia fija para la ronda

Como en esta sesión vamos a centrarnos en el modo VAR, utilizaremos una secuencia fija de palabras.

Esto simplifica bastante la lógica del juego y nos permite trabajar la grabación y la reproducción sin añadir complejidad extra. Más adelante, si lo deseamos, esta misma idea se podría adaptar para utilizar secuencias distintas o incluso generadas dinámicamente.

Además de la secuencia, vamos a definir dos constantes que controlan el ritmo de la ronda:

* cuánto tiempo se muestra cada palabra
* cuánto dura la pausa entre una palabra y la siguiente

`beat-the-word-var.js`

```js
const ROUND_SEQUENCE = [
  "CAMA",
  "CAMA",
  "CAMA",
  "CAMA",
  "CASA",
  "CASA",
  "CASA",
  "CASA"
];

const SHOW_MS = 700;
const GAP_MS = 300;
```

### Qué representa cada constante

* `ROUND_SEQUENCE` contiene el orden de palabras que aparecerán durante la ronda
* `SHOW_MS` indica cuánto tiempo estará visible cada palabra
* `GAP_MS` indica cuánto tiempo pasará entre una palabra y la siguiente

Con estas tres constantes ya tenemos definida la base temporal de la partida.

## Preparar las referencias del documento

Antes de empezar a programar la lógica de la ronda, necesitamos guardar referencias a los elementos HTML con los que vamos a trabajar.

```js
const wordEl = document.getElementById("word");
const stateEl = document.getElementById("state");
const startBtn = document.getElementById("startBtn");
const stopBtn = document.getElementById("stopBtn");
const replayBtn = document.getElementById("replayBtn");
const recordAudioEl = document.getElementById("recordAudio");
const logEl = document.getElementById("log");
const playerEl = document.getElementById("player");
```

### Elementos que vamos a utilizar

* `wordEl`, para mostrar la palabra actual
* `stateEl`, para indicar el estado de la partida
* `startBtn`, `stopBtn` y `replayBtn`, para controlar la ronda
* `recordAudioEl`, para activar o no el modo VAR
* `logEl`, para mostrar el registro de eventos
* `playerEl`, para reproducir el audio grabado

## Variables de estado

Además de las constantes y de las referencias al documento, necesitamos algunas variables para guardar información sobre el estado actual de la partida y sobre la grabación de audio.

```js
let gameRunning = false;
let timers = [];
let currentAudioUrl = null;

let mediaRecorder = null;
let mediaStream = null;
let audioChunks = [];
```

### Qué guarda cada variable

* `gameRunning` indica si la partida está en marcha o no
* `timers` almacenará los identificadores de los setTimeout() que utilicemos durante la ronda
* `currentAudioUrl` guardará la URL temporal de la última grabación

Y, para el modo VAR:

* `mediaRecorder` será el objeto encargado de grabar el audio
* `mediaStream` guardará el acceso al micrófono del navegador
* `audioChunks` almacenará los fragmentos de audio capturados durante la ronda

Estas variables nos permitirán controlar mejor el juego y evitar algunos problemas habituales, como dejar temporizadores activos cuando la partida ya ha terminado o acumular grabaciones antiguas sin querer.

## Funciones auxiliares

Antes de implementar la lógica principal de la partida, vamos a crear algunas funciones pequeñas para actualizar el estado, escribir en el registro y limpiar temporizadores o grabaciones anteriores.

```js
function setState(text) {
  stateEl.textContent = text;
}

function setLog(text, append = false) {
  if (append) {
    logEl.innerHTML += "<br>" + text;
  } else {
    logEl.innerHTML = text;
  }

  logEl.scrollTop = logEl.scrollHeight;
}

function addLog(text) {
  setLog(text, true);
}

function clearTimers() {
  timers.forEach((id) => clearTimeout(id));
  timers = [];
}

function cleanupAudioUrl() {
  if (currentAudioUrl) {
    URL.revokeObjectURL(currentAudioUrl);
    currentAudioUrl = null;
  }
}
```

### Qué hace cada función

* `setState()` actualiza el texto que indica el estado actual de la partida
* `setLog()` escribe contenido en el registro, sustituyendo lo anterior o añadiéndolo al final
* `addLog()` simplifica el caso más habitual, que es añadir una nueva línea al registro
* `clearTimers()` cancela todos los temporizadores activos
* `cleanupAudioUrl()` libera la URL temporal de una grabación anterior para no acumular recursos innecesarios

Estas funciones no hacen nada espectacular, pero ayudan bastante a mantener el resto del código más limpio y más fácil de entender.

## Empezar a grabar

La grabación solo debe comenzar si el jugador ha activado el modo VAR. Además, antes de intentar usar el micrófono, conviene comprobar que el navegador permite acceder a él y que la API MediaRecorder está disponible.

Si todo va bien, pediremos permiso al usuario, prepararemos la grabación y empezaremos a guardar fragmentos de audio.

```js
async function startRecording() {
  if (!recordAudioEl.checked) return;

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    addLog("El navegador no permite acceder al micrófono.");
    return;
  }

  if (typeof MediaRecorder === "undefined") {
    addLog("MediaRecorder no está disponible en este navegador.");
    return;
  }

  try {
    mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true });
    audioChunks = [];
    mediaRecorder = new MediaRecorder(mediaStream);

    mediaRecorder.addEventListener("dataavailable", (event) => {
      if (event.data && event.data.size > 0) {
        audioChunks.push(event.data);
      }
    });

    mediaRecorder.addEventListener("stop", () => {
      cleanupAudioUrl();

      const blob = new Blob(audioChunks, {
        type: mediaRecorder.mimeType || "audio/webm"
      });

      currentAudioUrl = URL.createObjectURL(blob);
      playerEl.src = currentAudioUrl;
      replayBtn.disabled = false;

      if (mediaStream) {
        mediaStream.getTracks().forEach((track) => track.stop());
        mediaStream = null;
      }

      addLog("Grabación disponible para reproducción.");
    });

    mediaRecorder.start();
    addLog("Modo VAR activado. Grabación iniciada.");
  } catch (error) {
    addLog("No se pudo acceder al micrófono: " + error.message);
  }
}
```

### Qué hace esta función

* comprueba si el modo VAR está activado
* verifica que el navegador permita acceder al micrófono
* comprueba que `MediaRecorder` exista
* solicita acceso al micrófono
* crea el objeto `MediaRecorder`
* guarda los fragmentos de audio en `audioChunks`
* al detener la grabación, crea una URL temporal y la asigna al reproductor
* activa el botón para reproducir el intento

### Dos detalles importantes

El primero es que la grabación no se analiza automáticamente. Aquí solo nos interesa **capturar el audio y conservarlo para revisarlo después**.

El segundo es que, cuando termina la grabación, liberamos el acceso al micrófono recorriendo las pistas del `mediaStream`. Esto evita dejar recursos abiertos sin necesidad.

## Detener la grabación

Cuando la ronda termine, o si el jugador decide detener la partida manualmente, necesitaremos parar la grabación.

En este caso no hace falta una función complicada. Basta con comprobar que existe un objeto `mediaRecorder` y que no está ya detenido.

```js
function stopRecording() {
  if (mediaRecorder && mediaRecorder.state !== "inactive") {
    mediaRecorder.stop();
  }
}
```

## Qué hace esta función

* comprueba si `mediaRecorder` existe
* verifica que la grabación siga activa
* llama a `stop()` para finalizarla

Al ejecutar `stop()`, se lanzará el evento `stop` que preparamos en la función `startRecording()`. Ahí será donde se construya el Blob, se genere la URL temporal y se habilite la reproducción del audio.

De esta manera, la función `stopRecording()` solo se encarga de una cosa: **detener la grabación**.

## Mostrar las palabras de la ronda

Una vez preparada la interfaz y la grabación, necesitamos una función que muestre cada palabra en pantalla durante un tiempo determinado.

La idea es sencilla:

* mostrar la palabra actual
* marcarla visualmente como activa
* actualizar el estado
* registrar el evento en el log
* al terminar el tiempo de visualización, ocultarla

```js
function showWord(word) {
  wordEl.textContent = word;
  wordEl.classList.add("active");
  setState("Mostrando palabra");
  addLog("Aparece la palabra: " + word);

  const hideTimer = setTimeout(() => {
    wordEl.classList.remove("active");
    wordEl.textContent = "·";
    setState("Intervalo");
  }, SHOW_MS);

  timers.push(hideTimer);
}
```

### Qué hace esta función

* muestra la palabra recibida como argumento
* añade la clase `active` para resaltarla visualmente
* actualiza el estado de la partida
* registra en el log la palabra mostrada
* programa un temporizador para ocultarla después de `SHOW_MS`

Con esto ya tenemos una pieza importante del flujo de la ronda.

## Empezar la partida

La función `startGame()` será la encargada de preparar la ronda, iniciar la grabación si el modo VAR está activo y recorrer la secuencia palabra a palabra.

Antes de empezar, conviene dejar el juego en un estado limpio:

* eliminar cualquier grabación anterior
* vaciar el reproductor
* desactivar el botón de reproducción
* cancelar temporizadores antiguos
* bloquear o desbloquear los controles necesarios

Después mostraremos una pequeña cuenta atrás y, a continuación, iremos recorriendo la secuencia fija.

```js
async function startGame() {
  cleanupAudioUrl();
  playerEl.removeAttribute("src");
  replayBtn.disabled = true;

  clearTimers();
  gameRunning = true;

  startBtn.disabled = true;
  stopBtn.disabled = false;
  recordAudioEl.disabled = true;

  setLog("Partida preparada.");
  setState("Preparando");
  wordEl.textContent = "3";

  await startRecording();

  const countdown2 = setTimeout(() => {
    wordEl.textContent = "2";
  }, 500);

  const countdown1 = setTimeout(() => {
    wordEl.textContent = "1";
  }, 1000);

  const goTimer = setTimeout(() => {
    wordEl.textContent = "¡Ya!";
    setState("Comenzando");
  }, 1500);

  timers.push(countdown2, countdown1, goTimer);

  const startOffset = 2000;

  ROUND_SEQUENCE.forEach((word, index) => {
    const showAt = startOffset + index * (SHOW_MS + GAP_MS);

    const timer = setTimeout(() => {
      showWord(word);
    }, showAt);

    timers.push(timer);
  });

  const endAt = startOffset + ROUND_SEQUENCE.length * (SHOW_MS + GAP_MS) + 100;

  const endTimer = setTimeout(() => {
    endGame();
  }, endAt);

  timers.push(endTimer);
}
```

### Qué hace esta función

* limpia la grabación anterior y desactiva el replay
* cancela posibles temporizadores de una ronda anterior
* marca la partida como activa
* actualiza el estado de los botones
* muestra una cuenta atrás sencilla
* inicia la grabación si el modo VAR está activado
* recorre `ROUND_SEQUENCE` usando varios `setTimeout()`
* programa el final de la ronda llamando a `endGame()`

### Dos ideas importantes

La primera es que no mostramos todas las palabras de golpe. En su lugar, programamos cuándo debe aparecer cada una utilizando un desplazamiento temporal basado en:

el tiempo de visualización (`SHOW_MS`)
el tiempo de pausa (`GAP_MS`)

La segunda es que la cuenta atrás también forma parte del flujo del juego. No es obligatoria, pero ayuda a que el inicio de la ronda sea más claro para el jugador.

## Terminar la partida

Cuando la secuencia termina, necesitamos dejar el juego en un estado coherente. Eso significa:

* marcar la partida como finalizada
* cancelar temporizadores pendientes
* detener la grabación si estaba activa
* restaurar los botones
* mostrar un mensaje final en pantalla
* registrar el final de la ronda

```js
function endGame() {
  gameRunning = false;
  clearTimers();

  wordEl.classList.remove("active");
  wordEl.textContent = "Fin de la ronda";
  setState("Partida terminada");

  startBtn.disabled = false;
  stopBtn.disabled = true;
  recordAudioEl.disabled = false;

  stopRecording();
  addLog("Partida terminada.");
}
```

### Qué hace esta función

* cambia gameRunning a false
* cancela todos los temporizadores guardados en timers
* limpia el estado visual de la palabra actual
* muestra un mensaje final
* restaura los controles de la interfaz
* detiene la grabación si estaba activa
* añade una línea al registro

### Por qué conviene hacerlo así

Aunque la función es pequeña, aquí estamos cerrando bien el ciclo de la partida.

Si no limpiamos temporizadores o no restauramos los botones, es fácil que el juego quede en un estado raro:

* palabras que siguen apareciendo cuando ya no deberían
* botones mal activados o desactivados
* grabaciones que no terminan bien
* interfaz incoherente

Y eso da bastante guerra, sobre todo cuando el código empieza a crecer.

## Detener la partida manualmente

Además de terminar la ronda cuando se completa toda la secuencia, también puede ser útil permitir que el jugador detenga la partida antes de tiempo.

Para eso ya tenemos preparado el botón Detener. Su comportamiento será sencillo: registrar que la ronda se ha interrumpido y llamar a la misma función endGame() que usamos al terminar de forma normal.

```js
stopBtn.addEventListener("click", () => {
  addLog("Partida detenida manualmente.");
  endGame();
});
```

### Qué hace este fragmento

* escucha el clic sobre el botón `stopBtn`
* añade una línea al registro indicando que la partida se ha detenido manualmente
* reutiliza la función `endGame()` para cerrar la ronda

### Por qué es buena idea reutilizar `endGame()`

Aquí podríamos haber escrito otra función diferente solo para el botón de detener, pero no merece la pena.

Como ya tenemos una función que:

* limpia temporizadores
* detiene la grabación
* restaura botones
* actualiza el estado visual

lo más razonable es reutilizarla.

Esto hace que el código sea más corto, más claro y más fácil de mantener.

## Reproducir la grabación

Si la ronda se ha grabado correctamente, al terminar tendremos una URL temporal asignada al reproductor de audio. Solo nos falta conectar el botón Reproducir grabación para que el jugador pueda escuchar su intento.

```js
replayBtn.addEventListener("click", () => {
  if (playerEl.src) {
    playerEl.currentTime = 0;
    playerEl.play();
  }
});
```

### Qué hace este fragmento

* escucha el clic sobre el botón `replayBtn`
* comprueba que el reproductor tenga una fuente de audio asignada
* reinicia la reproducción desde el principio
* reproduce el audio grabado

### Por qué reiniciamos `currentTime`

Si no lo hiciéramos, y el usuario ya hubiera reproducido antes la grabación, el audio podría continuar desde el punto en el que se quedó.

Al poner:

```js
playerEl.currentTime = 0;
```

nos aseguramos de que la reproducción comience siempre desde el principio.

### Cuándo se activa este botón

El botón `replayBtn` empieza desactivado. Solo se habilita cuando termina una grabación válida y se genera la URL temporal del audio.

De esta forma evitamos que el usuario pulse el botón cuando todavía no hay nada que reproducir.

## Conectar los controles y dejar la interfaz preparada

Ya tenemos casi todas las piezas del programa. Solo nos falta conectar los botones con sus funciones y dejar la interfaz en un estado inicial coherente cuando se cargue la página.

```js
startBtn.addEventListener("click", startGame);

replayBtn.addEventListener("click", () => {
  if (playerEl.src) {
    playerEl.currentTime = 0;
    playerEl.play();
  }
});

setState("En espera");
setLog("Aquí aparecerán los eventos de la ronda.");
```

### Qué hace este bloque

* conecta el botón `Empezar partida` con la función `startGame()`
* conecta el botón `Reproducir grabación` con el reproductor de audio
* inicializa el texto del estado
* deja preparado el registro con un mensaje inicial

### Por qué este paso también es importante

Aunque parezca una parte menor, aquí estamos cerrando el montaje del programa.

Si olvidamos conectar alguno de estos eventos o no inicializamos bien la interfaz, la página puede cargar con textos vacíos o con botones que no hacen nada. Y eso da una impresión estupenda, claro. La clásica demo muda.

Con este bloque, la versión reducida de Beat The Word con modo VAR ya queda funcional:

* la interfaz está preparada
* la secuencia se reproduce
* la grabación puede activarse
* el audio se puede revisar al final

## Posibles mejoras

La versión que hemos construido en esta sesión ya permite reproducir una secuencia de palabras, grabar el intento del jugador y revisar el audio al final de la ronda. A partir de aquí, se pueden plantear varias mejoras interesantes.

Algunas opciones razonables son estas:

* utilizar varias secuencias distintas y elegir una al empezar la partida
* añadir una cuenta atrás más visible antes de comenzar
* mostrar también en pantalla la secuencia completa al terminar
* mejorar el registro de eventos con mensajes más claros
* aplicar esta misma idea del modo VAR a una versión más completa del juego
* estudiar más adelante cómo analizar automáticamente la voz del jugador

Estas mejoras no son necesarias para esta sesión, pero pueden servir como punto de partida para seguir ampliando el proyecto.

## Conclusiones

En esta sesión hemos añadido una mejora concreta a Beat The Word: el modo VAR.

Para hacerlo, hemos construido una versión reducida del juego y hemos trabajado varios elementos importantes:

* una interfaz sencilla para controlar la ronda
* una secuencia fija de palabras
* el uso del micrófono desde el navegador
* la grabación del audio con `MediaRecorder`
* la reproducción del intento al final de la partida
* la gestión básica del estado del juego

Con esto ya tenemos una base funcional sobre la que se pueden plantear nuevas mejoras en el futuro.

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