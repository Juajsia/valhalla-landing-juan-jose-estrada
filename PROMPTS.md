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