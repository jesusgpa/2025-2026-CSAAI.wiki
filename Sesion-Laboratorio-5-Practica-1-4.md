# Sesión Laboratorio 5: Práctica 1-4

* **Tiempo**: 2h
* **Fecha**: Jueves, 26 de Febrero de 2026
* **Objetivos de la sesión**:
  * Practicar con CSS y Visual Code
  * Layout básico

## Contenido

* [Introducción](#introduccion)
* [Layout básico](#layout-basico)  
* [Take away](#take-away)  
* [5 Mini Retos](#5-mini-retos)
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En esta práctica vamos a construir un layout web básico desde cero con HTML y CSS, con un objetivo muy concreto: que entiendas cómo se colocan las cajas en pantalla y cómo se adaptan cuando cambia el tamaño del dispositivo. Trabajaremos con una estructura típica (header, menú, sidebar, contenido y footer) y la haremos responsive usando media queries.

Durante la sesión nos centraremos en tres ideas:

**Modelo de cajas**: cómo influyen margin, padding, border y el tamaño real de los elementos.

**Layout clásico**: colocar una barra lateral y un contenido principal sin usar Flex ni JavaScript.

**Responsive**: pasar de dos columnas a una sola columna y adaptar el menú para móvil.

Al final tendrás una base sólida para montar layouts sencillos y, sobre todo, para saber qué tocar cuando algo “no cuadra” en CSS.

## Layout Básico

En este apartado vamos a montar el layout base de la página: una cabecera, una zona principal con sidebar + contenido, y un footer. La idea no es “hacerlo bonito”, sino entender cómo se colocan las cajas y por qué a veces el footer se sube, una columna salta abajo o aparecen huecos raros. Vamos a trabajar con anchos, márgenes y padding, y dejaremos el diseño responsive para el siguiente paso.

Este es el HTML mínimo del ejercicio. No tiene trucos: solo define la estructura y los elementos semánticos que luego vamos a estilizar con CSS (header, main, aside, article, footer). De momento no te preocupes por cómo se ve: el HTML solo pone “las piezas del LEGO”. En los siguientes apartados usaremos CSS para darles tamaño, separación y colocación en pantalla.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sticky Sidebar Responsive</title>

   <!-- Hoja de estilo -->
   <link rel="stylesheet" href="layout-02.css">    

</head>
<body>

<header>
    <h1>Layout Básico</h1>
    <nav class="menu">
    <a href="#">Inicio</a>
    <a href="#">Sección</a>
    <a href="#">Blog</a>
    <a href="#">Contacto</a>
    </nav>    
</header>

<main id="content">

    <aside>
        <h2>Sidebar</h2>
    </aside>    

    <article>
        <h2>Article Content</h2>
    </article>

</main>

<footer>
    <h2>Footer</h2>
</footer>

</body>

</html>
```

Ahora sí: vamos a darle forma al layout con CSS. Este fichero hace tres cosas principales:

* Define unas reglas base para que las cajas se comporten de forma predecible (reset mínimo y box-sizing).

* Estiliza las secciones para que se entiendan visualmente (padding, colores suaves, tamaños de texto).

* Construye el layout: primero en escritorio (sidebar + contenido) y después lo adapta a móvil con una media query.

Mientras lo leas, no te quedes solo con “qué propiedad hay”, fíjate en qué caja afecta y qué cambia cuando pasamos a móvil. Si algo no se ve como esperas, abre DevTools y comprueba qué regla está ganando.

```css
/* Reset básico y box model */
* { box-sizing: border-box; }
* { font: 400 16px/1.15 Arial; margin: 0; }

header, footer, main {
  max-width: 1000px;
  margin: 80px auto;
}

header {
  background-color: rgba(255, 255, 50, 0.3);
  padding: 40px;
}

header h1 { font-size: 3rem; }

h2 { font-size: 2rem; }

/* MENÚ (sin flex) */
.menu {
  margin-top: 20px;
}

.menu a {
  display: inline-block;
  padding: 10px 12px;
  margin-right: 8px;
  text-decoration: none;
  color: #111;
  border: 1px solid #ddd;
  border-radius: 10px;
}

.menu a:hover {
  background: #f2f2f2;
}

/* LAYOUT BASE (sin flex, sin sticky) */
main {
  /* el padding aquí te sirve para hablar de “aire” y caja */
  padding: 0;
}

/* Sidebar a la izquierda */
aside {
  background-color: rgba(50, 50, 255, 0.3);
  padding: 40px;
  width: 30%;
  min-width: 260px;          /* para que no se aplaste demasiado */
  float: left;               /* clave: sale del flujo normal */
  min-height: 500px;            /* para probar scroll */
}

/* Contenido a la derecha */
article {
  background-color: rgba(50, 255, 50, 0.3);
  padding: 40px;
  width: 70%;
  float: left;
  min-height: 500px;            /* como ya tenías, para probar scroll */
}

/* Clearfix: evita que el footer “suba” por culpa de los floats */
main::after {
  content: "";
  display: block;
  clear: both;
}

footer {
  padding: 40px;
  height: 200px;
  background-color: rgba(255, 50, 50, 0.3);
}

/* PASO 2: RESPONSIVE */
@media (max-width: 800px) {
  aside, article {
    float: none;      /* vuelven al flujo normal */
    width: 100%;
    min-width: 0;
  }

  /* PASO 3: MENÚ RESPONSIVE */
  .menu a {
    display: block;
    margin: 0 0 10px 0;
  }
}
```
## Take Away

### 1) El CSS se aplica o no se aplica

Revisa el enlace:

```html
 <link rel="stylesheet" href="layout-02.css">. 
```
Si el nombre o la ruta fallan, todo lo demás da igual. 


### 2) “Esta web no explota” gracias a box-sizing

```css
* { box-sizing: border-box; } 
```

evita que el padding sume ancho extra y te rompa el 30% / 70%. 


### 3) Reset mínimo: por qué quitamos márgenes por defecto

```css
* { … margin: 0; } 
```

elimina los márgenes que los navegadores meten a body, h1, h2, etc. 

Si no lo quitas, te salen huecos que no sabes de dónde vienen.

### 4) Estructura clara: header/main/footer con el mismo ancho

```css
header, footer, main { max-width: 1000px; margin: 80px auto; } 
```

centra el bloque y limita el ancho. 

“auto en horizontal = centrar”.

### 5) Menú sin flex: inline-block en escritorio

```css
.menu a { display: inline-block; … } 
```

pone los enlaces en fila, pero siguen siendo “cajas” (aceptan padding, borde, etc.). 

### 6) Layout de 2 columnas sin flex: float

```css
aside { float: left; width: 30%; }
```
y 

```css
article { float: left; width: 70%; }. 
```

Idea clave: float saca el elemento del flujo normal. Por eso luego pasa “la cosa rara del footer”.

### 7) El “bug clásico”: contenedor sin altura por floats

```css
main::after { clear: both; } 
```

es el “recoge-floats”. Sin esto, el footer podría subir y colocarse donde no toca. 

### 8) Min-height para ver el layout sin contenido real

```css
min-height: 500px 
```

en aside/article te deja ver cajas grandes aunque estén vacías. 

Esto es solo para practicar; en un proyecto real lo normal es que el contenido dé la altura (Lorem).

### 9) Responsive: qué cambia de verdad en móvil

En 

```css
@media (max-width: 800px) 
```

pasan 2 cosas importantes: 

Se quita el float (float: none) y pasan a width: 100% → se apila el layout.

El menú pasa a vertical con display: block.

### 10) Cosas fáciles de romper (para que aprendan a depurar)

Si añades márgenes horizontales a aside o article, pueden superar el 100% y una columna baja abajo.

Si mueves la media query arriba del archivo, luego reglas posteriores pueden pisarla.

## 5 Mini Retos

* Cambia el breakpoint a 900px. ¿Cuándo te parece “más natural” que se apile?

* Haz que el menú tenga más “tacto” en móvil (más padding).

* Pon separación entre sidebar y article sin romper el 30/70.

* Añade un estado “activo” al enlace “Inicio”.

* Quita min-width: 260px y mira qué pasa: ¿por qué se aplasta?

## Conclusiones

Aprende bien las estructuras básicas y como funcionan para poder innovar. 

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