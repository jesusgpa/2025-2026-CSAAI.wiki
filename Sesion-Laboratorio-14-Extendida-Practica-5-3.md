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