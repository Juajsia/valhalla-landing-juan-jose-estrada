# Valhalla Landing Page

> **Sitio accesible públicamente mediante GitHub Pages:**  
> https://juajsia.github.io/valhalla-landing-juan-jose-estrada

Landing page estática y responsive creada para presentar los servicios de auditoría y acompañamiento de software de Valhalla. El proyecto fue desarrollado por **Juan José Estrada Vélez** como prueba técnica frontend para **RIWI**.

## Características

- Diseño responsive para equipos móviles y de escritorio.
- Navegación interna mediante enlaces a las secciones principales.
- Sección hero con llamado a suscribirse.
- Presentación de servicios y beneficios.
- Preguntas frecuentes implementadas con elementos nativos `<details>` y `<summary>`.
- Carrusel de testimonios construido con HTML y CSS, sin JavaScript ni dependencias externas.
- Estilos basados en variables CSS, gradientes, tarjetas redondeadas y componentes reutilizables.
- Iconos SVG integrados directamente en el HTML.

## Componentes de la landing page

### Navegación

La cabecera contiene el logotipo de Valhalla y enlaces a Inicio, Nosotros, Servicios, Preguntas y Testimonios.

### Hero

Presenta el mensaje principal del negocio, una breve descripción de la propuesta de valor y un formulario de suscripción por correo electrónico.

### Nosotros

Explica qué hace Valhalla: auditar software para detectar errores, vulnerabilidades y deuda técnica, y entregar prioridades y acciones concretas de corrección.

### Servicios

Describe el funcionamiento del acompañamiento mediante tres bloques:

- **Publicación:** planeación y publicación con controles de calidad.
- **Analítica:** medición del rendimiento y generación de reportes.
- **Acompañamiento:** asesoría técnica y revisión conjunta de hallazgos.

### Preguntas frecuentes

Incluye información sobre el registro, los requisitos previos y la necesidad de contar con un equipo técnico propio. Cada pregunta se puede expandir o contraer.

### Testimonios

Muestra tres testimonios de clientes con fotografías, nombre, cargo y opinión. Cuenta con controles de navegación anterior y siguiente que permiten cambiar la tarjeta activa.

### Formulario de suscripción

Hay formularios de correo en el hero y en la sección de ayuda. También se incluye el mismo diseño visual en el bloque de preguntas frecuentes.

### Pie de página

Contiene el aviso de derechos de autor, enlaces a las secciones principales y un acceso para volver al inicio.

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3 con variables personalizadas y media queries.
- CSS moderno para estados del carrusel mediante `:target` y `:has()`.
- SVG para los iconos de servicios.
- GitHub Pages para el despliegue estático.

## Estructura del proyecto

```text
.
├── index.html          # Contenido y estructura de la página
├── css/
│   └── styles.css      # Variables, diseño global y estilos responsive
├── assets/
│   └── img/            # Imagen principal y fotografías de testimonios
├── PROMPTS.md          # Documentación adicional del proceso
└── README.md           # Información del proyecto
```

## Cómo ejecutarlo localmente

No requiere instalación de paquetes ni proceso de compilación. Clona el repositorio y abre `index.html` directamente en el navegador:

```bash
git clone https://github.com/juajsia/valhalla-landing-juan-jose-estrada.git
cd valhalla-landing-juan-jose-estrada
```

## Publicación

El sitio se publica automáticamente como un sitio estático mediante **GitHub Pages** desde la rama configurada del repositorio.

## Autor

Desarrollado por **Juan José Estrada Vélez**.

Proyecto realizado como prueba técnica frontend para **RIWI**.
