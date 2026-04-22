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