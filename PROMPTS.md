# PROMPTS.MD

Archivo bitácora para la documentación del uso responsable de la IA en la prueba.

## Sección de preguntas frecuentes (#faq)

Primero me pregunté como podría realizar las preguntas desplegables sin el uso de Javascript. En este caso chatGpt me respondió que html ya tiene unas etiquetas integradas para esta funcionalidad.

### Estracto sacado de mi código final
```html
<details name="faq" class="faq-item">
    <summary>¿Cómo me registro en el servicio?
        <span class="faq-icon"></span>
    </summary>
        p>Déjanos tu correo y un asesor te contactará en
        menos de 24 horas.</p>
</details>
```

ChatGPT: "Esta sección es bastante sencilla de hacer sin JavaScript. Para el desplegable de preguntas utilizaría `<details>` y `<summary>`, que son etiquetas nativas de HTML diseñadas precisamente para crear elementos expandibles y contraíbles.

No necesitas :target, checkbox, ni trucos para controlar el estado: el propio navegador gestiona la apertura y el cierre."

### para el css del componete
```css
.faq-icon::before,
.faq-icon::after {
    content: "";
    /* Estilos del icono */
}

.faq-item[open] .faq-icon::after {
    display: none;
}
```

ChatGPT:
Creamos dos líneas con pseudoelementos:
- `::before:` línea horizontal.
- `::after:` línea vertical.
Cuando `<details>` está abierto, HTML agrega automáticamente el atributo open, por lo que CSS oculta la línea vertical y queda el signo menos.


## sección testimonials (carrusel)

promp: ayudame a crear la lógica del carrusel usando unicamente html y css, la restricción que tengo es Sin JavaScript, las flechas "anterior/siguiente" de la referencia se reemplazan por 3 indicadores
(enlaces a #testimonial-1, #testimonial-2 y #testimonial-3) con el estilo circular de la
referencia.

### salida de chatGPT
La solución será con **HTML, CSS, `:target` y `:has()`**, sin JavaScript.

La clave es tener tres pares de flechas en el HTML, pero mediante CSS mostrar únicamente el par correspondiente a la tarjeta seleccionada.

(esto anterior fue porque originalmente me recomendó una solución en las que no usaban las 2 flechas, sino solo tres eqiuetas `<a>` con el indicar de cada card)

## 1\. HTML

Fíjate especialmente en que las flechas están fuera del contenedor de las tarjetas.

```html

<section class="testimonials">

    <!-- HEADER -->
    <header class="section-header">

        <div>
            <span class="tag">Testimonials</span>
            <h1>What Our Client Said About Us</h1>
        </div>

        <!-- NAVIGATION -->
        <nav class="carousel-controls">

            <!-- Controls for testimonial 1 -->
            <div class="arrow-set arrows-1">
                <a href="#testimonial-3" class="prev" aria-label="Previous">
                    &#8592;
                </a>
                <a href="#testimonial-2" class="next" aria-label="Next">
                    &#8594;
                </a>
            </div>

            <!-- Controls for testimonial 2 -->
            <div class="arrow-set arrows-2">
                <a href="#testimonial-1" class="prev" aria-label="Previous">
                    &#8592;
                </a>
                <a href="#testimonial-3" class="next" aria-label="Next">
                    &#8594;
                </a>
            </div>

            <!-- Controls for testimonial 3 -->
            <div class="arrow-set arrows-3">
                <a href="#testimonial-2" class="prev" aria-label="Previous">
                    &#8592;
                </a>
                <a href="#testimonial-1" class="next" aria-label="Next">
                    &#8594;
                </a>
            </div>

        </nav>

    </header>

    <!-- CARDS -->
    <div class="testimonial-container">

        <article class="testimonial" id="testimonial-1">

            <div class="user">
                <img src="https://i.pravatar.cc/100?img=47" alt="Amelia Joseph">

                <div>
                    <h2>Amelia Joseph</h2>
                    <span>Chief Manager</span>
                </div>
            </div>

            <p>
                My vision came alive effortlessly. Their blend of
                casual and professional approach made the process
                a breeze. Creativity flowed, and the results were
                beyond my expectations.
            </p>

        </article>

        <article class="testimonial" id="testimonial-2">

            <div class="user">
                <img src="https://i.pravatar.cc/100?img=44" alt="Jacob Joshua">

                <div>
                    <h2>Jacob Joshua</h2>
                    <span>Chief Manager</span>
                </div>
            </div>

            <p>
                I found the digital expertise I needed. Their
                creative-professional balance exceeded expectations.
                Friendly interactions, exceptional outcomes.
            </p>

        </article>
    </div>

</section>

```



## 2\. CSS

```css

/* ARROWS */

.carousel-controls {
    display: flex;
    align-items: center;
}

.arrow-set {
    display: none;
    gap: 16px;
}

/* Default: first testimonial */

.testimonials:not(:has(.testimonial:target))
.arrows-1 {
    display: flex;
}

/* Show controls according to selected card */

.testimonials:has(#testimonial-1:target) .arrows-1,
.testimonials:has(#testimonial-2:target) .arrows-2,
.testimonials:has(#testimonial-3:target) .arrows-3 {
    display: flex;
}

.arrow-set a {
    width: 68px;
    height: 68px;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    text-decoration: none;
    font-size: 26px;
    transition: background 0.3s;
}

.arrow-set .prev {
    background: #253044;
    color: #929baa;
}

.arrow-set .next {
    background: #d4ff78;
    color: #172018;
}

/* CAROUSEL */

.testimonial-container {
    display: flex;
    gap: 16px;
    overflow-x: auto;
    scroll-behavior: smooth;
    scroll-snap-type: x mandatory;
    scrollbar-width: none;
}

.testimonial-container::-webkit-scrollbar {
    display: none;
}

/* DEFAULT ACTIVE CARD */

.testimonials:not(:has(.testimonial:target))
#testimonial-1 {
    background: #d4ff78;
    color: #172018;
}

/* SELECTED CARD */

.testimonial:target {
    background: #d4ff78;
    color: #172018;
}

/* RESPONSIVE */

@media (max-width: 768px) {

    .testimonials {
        padding: 40px 5%;
    }

    .section-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 25px;
    }

    .section-header h1 {
        font-size: 28px;
    }

    .arrow-set a {
        width: 48px;
        height: 48px;
    }

    .testimonial {
        flex: 0 0 85%;
        min-width: 0;
    }
}

```



## 3\. ¿Dónde está la lógica del carrusel?

Esta es la parte más interesante. No necesitas crear funciones ni estados.

**Primero: detectar qué testimonio está seleccionado.**

```css
.testimonials:has(#testimonial-2:target) .arrows-2 {
    display: flex;
}
```



Esto significa\:

- `.testimonials`\: busca dentro de la sección.
- `:has()`\: comprueba si existe un elemento que cumpla la condición.
- `#testimonial-2:target`\: comprueba si el segundo testimonio es el destino actual de la URL.
- `.arrows-2`\: muestra las flechas correspondientes.

**Segundo: cambiar de testimonio.**

```html
<a href="#testimonial-2">&#8594;</a>
```



Al pulsar la flecha derecha del primer testimonio, el navegador cambia la URL a `#testimonial-2`\.

Automáticamente ocurren tres cosas\:

1. El navegador desplaza el carrusel hasta la segunda tarjeta.
2. CSS cambia el fondo de la segunda tarjeta a verde.
3. CSS oculta el primer par de flechas y muestra el segundo.

**Esquema de navegación**

**Testimonio 1** (Inicial)

← Testimonio 3 · Testimonio 2 →

---

**Testimonio 2**

← Testimonio 1 · Testimonio 3 →

---

**Testimonio 3**

← Testimonio 2 · Testimonio 1 →

## 4\. Una consideración importante

Esta solución funciona en navegadores modernos, pero tiene algunas particularidades\:

- `:target` modifica el fragmento de la URL.
- `:has()` permite detectar desde el contenedor qué tarjeta está seleccionada.
- El navegador gestiona el desplazamiento mediante las anclas.
- No hay autoplay ni transición automática entre tarjetas.

**Mi recomendación\:** para tu ejercicio utilizaría esta implementación. Respeta la referencia visual, utiliza las flechas originales, permite recorrer los tres testimonios circularmente y cumple la restricción de no utilizar JavaScript.

## Ayuda en la escritura del README.md

Le pedí a chatgpt que actue como un experto gestor de proyectos, y que me ayude con la redacción de mi archivo README.md, le di la estructura de carpetas, componentes importantes de la landing, contexto del aplicativo, link de githubpages para añadirlo al readme, tecnologías utilizadas y datos del autor y contexto de la prueba.


## Conclusión.

Al momento de usar la IA es importante tener claro lo que esperas conseguir, muchas veces la IA por falta de especificidad o detalle en el promp, o si usamos malas práticas al momento de escribir los promps, suele darnos soluciones que no son lo que esperamos.

al estar manejando chats sueltos, esto también añade una capa de doficultad porque debes tener mucha claridad sobre tu proyecto y como este está funcionando, ya que puede darte en este caso clases o cosas que no sean totalmente compatibles con tu propio código, entonces hay que tener también mucha precaución al momento de copiar el código que nos entrega, revisar primero lo que nos da, probarlo y una ves sabes que funciona integrarlo a tu proyecto. 