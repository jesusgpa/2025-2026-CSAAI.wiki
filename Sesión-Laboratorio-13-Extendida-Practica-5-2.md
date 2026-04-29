* Tiempo: 2h
* Fecha: Jueves, 30 de Abril de 2026

# Bot League Power Shot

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