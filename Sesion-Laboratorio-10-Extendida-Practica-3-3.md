# Sesión Laboratorio 10 Extendida: Práctica 3-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 9 de Abril de 2026
* **Objetivos de la sesión**:
  * Como gestionar a Toxic Final Boss

## Contenido

* [The Last Boss](#the-last-boss)
* [De "Kind Boss" a "Nasty Boss"](#de-kind-boss-a-nasty-boss)
* [¿Le he dado?](#le-he-dado)
* [Pero ¿Le he dado de verdad?](#pero-le-he-dado-de-verdad)
* [Is The Final Traka](#is-the-final-traka)
* [¿Queda Mucho?](#queda-mucho)
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## The Last Boss

Una invasión alienígena no está completa sin enfrentarse a un Boss Final.

![](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/Images/alien-invaders-the-last-boss-static.png)

Vamos a ver un ejemplo de como podríamos añadir un Boss Final a nuestro juego, empezamos por el html.

* **alien-invaders-last-boss.html**

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>The Last Boss</title>
    <link rel="stylesheet" href="alien-invaders.css">
</head>
<body>
    <h1>Enfréntate al Boss Final</h1>
    <canvas id="gameCanvas" width="800" height="600"></canvas>
    <script src="alien-invaders-last-boss.js"></script>
</body>
</html>
```

Añadimos algo de estilo, básico, para dar algo de ambiente.

* **alien-invaders.css**

```css
body { 
    margin: 0; 
    background: black; 
    color: white; 
    text-align: center; 
}

canvas { 
    display: block; 
    margin: 0 auto; 
    background: #111; 
}
```

Y por último, añadimos el JavaScript necesario para posicionar el Boss en la pantalla, capaz de soportar 10 impactos antes de ser derribado.

* **alien-invaders-last-boss.js**

```js
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const bossImg = new Image();
bossImg.src = "assets/boss.png";

const shootSounds = [
    new Audio("sound/shoot.mp3"),
    new Audio("sound/shoot.mp3"),
    new Audio("sound/shoot.mp3")
];
let shootIndex = 0;
const hitSounds = [
    new Audio("sound/hit.mp3"),
    new Audio("sound/hit.mp3"),
    new Audio("sound/hit.mp3")
];
let hitIndex = 0;

const victorySound = new Audio("sound/victory.mp3");

const player = {
    x: canvas.width / 2 - 25,
    y: canvas.height - 60,
    width: 50,
    height: 50,
    speed: 5,
    dx: 0
};

const bullets = [];

const boss = {
    x: canvas.width / 2 - 75,
    y: 100,
    width: 150,
    height: 150,
    health: 10,
    alive: true
};

let victory = false;

function drawPlayer() {
    ctx.fillStyle = "white";
    ctx.fillRect(player.x, player.y, player.width, player.height);
}

function drawBoss() {
    if (boss.alive) {
        ctx.drawImage(bossImg, boss.x, boss.y, boss.width, boss.height);
    }
}

function drawBullets() {
    ctx.fillStyle = "red";
    bullets.forEach(bullet => {
        ctx.fillRect(bullet.x, bullet.y, bullet.width, bullet.height);
    });
}

function moveBullets() {
    bullets.forEach((bullet, index) => {
        bullet.y -= bullet.speed;
        if (bullet.y < 0) bullets.splice(index, 1);
    });
}

function checkCollisions() {
    bullets.forEach((bullet, bIndex) => {
        if (boss.alive &&
            bullet.x < boss.x + boss.width &&
            bullet.x + bullet.width > boss.x &&
            bullet.y < boss.y + boss.height &&
            bullet.y + bullet.height > boss.y) {
            bullets.splice(bIndex, 1);
            boss.health--;
            hitSounds[hitIndex].currentTime = 0;
            hitSounds[hitIndex].play();
            hitIndex = (hitIndex + 1) % hitSounds.length;
            if (boss.health <= 0) {
                boss.alive = false;
                victory = true;
                victorySound.play();
            }
        }
    });
}

function shoot() {
    bullets.push({ x: player.x + player.width / 2 - 2.5, y: player.y, width: 5, height: 10, speed: 5 });
    shootSounds[shootIndex].currentTime = 0;
    shootSounds[shootIndex].play();
    shootIndex = (shootIndex + 1) % shootSounds.length;
}

function drawVictory() {
    ctx.fillStyle = "green";
    ctx.font = "40px Arial";
    ctx.fillText("¡Victoria!", canvas.width / 2 - 80, canvas.height / 2);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    drawPlayer();
    drawBoss();
    drawBullets();
    if (victory) drawVictory();
}

function update() {
    if (!victory) {
        player.x += player.dx;
        if (player.x < 0) player.x = 0;
        if (player.x + player.width > canvas.width) player.x = canvas.width - player.width;
        moveBullets();
        checkCollisions();
    }
    draw();
    requestAnimationFrame(update);
}

document.addEventListener("keydown", (e) => {
    if (e.key === "ArrowLeft") player.dx = -player.speed;
    if (e.key === "ArrowRight") player.dx = player.speed;
    if (e.key === " ") shoot();
});
document.addEventListener("keyup", (e) => {
    if (e.key === "ArrowLeft" || e.key === "ArrowRight") player.dx = 0;
});

update();
```

Puedes utilizar estos recursos.

### Sonidos

* [hit.mp3](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/sound/hit.mp3)
* [victory.mp3](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/sound/victory.mp3)
* [shoot.mp3](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/sound/shoot.mp3)

### Imágenes

* [boss.png](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/assets/boss.png)


## De "Kind Boss" a "Nasty Boss"

Este Boss final es bastante amable, no se mueve y es sencillo de finalizar, vamos a hacerlo un poco más complicado.

Empezamos por añadir velocidad horizontal y vertical al Boss:

```js
const boss = {
    x: canvas.width / 2 - 75,
    y: 100,
    width: 150,
    height: 150,
    health: 10,
    alive: true,
    dx: 2, // velocidad horizontal
    dy: 0.5 // velociadad horizontal
};
```

Añadimos una función adicional para moverl al Boos, **moveBoss()**:

```js
function moveBoss() {
    if (!boss.alive) return;

    boss.x += boss.dx;
    boss.y += boss.dy;

    // Rebote en bordes
    if (boss.x <= 0 || boss.x + boss.width >= canvas.width) {
        boss.dx *= -1;
    }
    if (boss.y <= 50 || boss.y + boss.height >= canvas.height / 2) {
        boss.dy *= -1;
    }

    // Cambio aleatorio de dirección cada X frames
    if (Math.random() < 0.01) boss.dx *= -1;
    if (Math.random() < 0.01) boss.dy *= -1;
}
```

Ya solo queda llamar a la función **moveBoss()** justo después de la función **checkCollisions()** dentro de la función de **update**.


![](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/Images/alien-invaders-the-last-boss-nasty.png)

## ¿Le he dado?

Escuchamos un sonido con el impacto, pero no sabemos si le hemos dado o no.

Vamos a solucionar eso.

Añadimos un contador a la definición del Boss:

```js
damageTimer: 0
```

Activamos el temporizador cuando el Boss recibe un impacto en **checkCollisions()**, justo cuando restas vida:

```js
boss.damageTimer = 10;
```

Por último, modificamos **drawBoss()** para hacer parpadear al Boss y que se ponga rojo (dolorido? indignado?) mientras dura el temporizador.

```js
function drawBoss() {
    if (!boss.alive) return;

    ctx.drawImage(bossImg, boss.x, boss.y, boss.width, boss.height);

    if (boss.damageTimer > 0) {
        if (boss.damageTimer % 2 === 0) {
            ctx.fillStyle = "rgba(255, 0, 0, 0.5)";
            ctx.fillRect(boss.x, boss.y, boss.width, boss.height);
        }
        boss.damageTimer--;
    }
}
```

Con estas modificaciones, quedará más claro que el Boss ha recibido un impacto.

## Pero ¿Le he dado de verdad?

Solo para los muy jugones, y amantes de las explosiones, que quieren ver la explosión del impacto.

Vamos a necesitar una imagen para la explosión.

Tendremos añadir la carga de la imagen.

```js

const explosionImg = new Image();
explosionImg.src = "assets/explosion.png";

```

Puedes conseguir tu imagen de explosión a continuación o utilizar otra:

* [explosion.png](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/assets/explosion.png)

Lo siguiente es crear una lista de explosiones justo al principio:

```js
const explosions = [];
```

En **checkCollisions()**, justo después de boss.health--; y antes del if (boss.health <= 0), añade:

```js

explosions.push({
    x: bullet.x - 20, // centramos un poco la explosión
    y: bullet.y - 20,
    width: 40,
    height: 40,
    timer: 10
});

```

Añade la función **drawExplosions()**:

```js

function drawExplosions() {
    explosions.forEach((explosion, index) => {
        ctx.drawImage(explosionImg, explosion.x, explosion.y, explosion.width, explosion.height);
        explosion.timer--;
        if (explosion.timer <= 0) {
            explosions.splice(index, 1);
        }
    });
}

```

Y llama a **drawExplosions()** dentro de **draw()**, justo después de **drawBoss()**:

```js
drawBoss();
drawExplosions();
```

## Is The Final Traka

El Boss se merece una buena traca final ¿No te parece? Vamos a ver como se haría.

Añadimos la función **crearTracaFinal()** por ejemplo después de **checkCollisions()**:

```js
function crearTracaFinal() {
    const numExplosiones = 12;

    for (let i = 0; i < numExplosiones; i++) {
        const delay = i * 100; // separamos en el tiempo

        setTimeout(() => {
            const offsetX = Math.random() * boss.width;
            const offsetY = Math.random() * boss.height;

            explosions.push({
                x: boss.x + offsetX - 20,
                y: boss.y + offsetY - 20,
                width: boss.width,
                height: boss.height,
                timer: 15
            });
        }, delay);
    }
}
```

Llama a **crearTracaFinal()** al morir el boss, en **checkCollisions()**, justo después de:

```js
victory = true;
```

Añade:

```js
crearTracaFinal();
```

## ¿Queda Mucho?

¿No te parece buena idea cuanto le queda al Boss de vida para ser derrotado?

Vamos a ver paso a paso como se puede hacer.

Necesitamos una función para añadir una barra de vida **drawBossHealthBar()**:

```js
function drawBossHealthBar() {
    if (!boss.alive) return;
    const barWidth = 200;
    const barHeight = 20;
    const x = canvas.width - barWidth - 20;
    const y = 20;

    const healthRatio = boss.health / 10; // suponiendo 10 impactos totales

    ctx.fillStyle = "gray";
    ctx.fillRect(x, y, barWidth, barHeight);

    ctx.fillStyle = "red";
    ctx.fillRect(x, y, barWidth * healthRatio, barHeight);

    ctx.strokeStyle = "white";
    ctx.strokeRect(x, y, barWidth, barHeight);
}
```

Y llamamos a **drawBossHealthBar()**; dentro de **draw()**.

Quedaría algo así:

![](https://github.com/jesusgpa/2024-2025-CSAAI/raw/main/L10/Images/alien-invaders-the-last-boss-health-bar.png)

Con esto tendríamos una pantalla de Boss final aceptable, aunque seguro que se te han ocurrido miles de mejoras para hacer el reto aún más interesante.

## Conclusiones

Esta sesión te servirá para añadir recursos adicionales a tu juego y hacerlo más espectacular.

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