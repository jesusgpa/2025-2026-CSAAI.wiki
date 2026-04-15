# Sesión Laboratorio 11 Extendida: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 16 de Abril de 2026
  * **Objetivos de la sesión**:
  * Añadir un modo VAR a Beat The Word
  * Grabar el intento del jugador utilizando el micrófono del navegador
* Reproducir la grabación al terminar la ronda
* Trabajar una mejora útil sin rehacer la práctica completa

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