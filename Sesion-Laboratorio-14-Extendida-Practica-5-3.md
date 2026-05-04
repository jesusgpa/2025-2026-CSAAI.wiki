* Tiempo: 2h
* Fecha: Jueves, XX de Mayo de 2026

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