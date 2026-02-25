# Sesión Laboratorio 4: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 26 de Febrero de 2026
* **Objetivos de la sesión**:
  * Practicar con CSS y Visual Code
  * Layout básico

## Contenido

* [Layout básico](#layout-basico)  
* [Take away](#take-away)  
* [5 Mini Retos](#5-mini-retos)
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Layout Básico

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

css```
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

## 5 Mini Retos

## Conclusiones


**NOTA**: Aprende bien las estructuras básicas y como funcionan para poder innovar. 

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