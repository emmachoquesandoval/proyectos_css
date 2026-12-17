# proyectos_css

> Laboratorio práctico para explorar las bases de CSS a través de ejemplos visuales sencillos.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-f39c12?style=for-the-badge)

## Vista general

**proyectos_css** es una colección de ejercicios introductorios que muestran cómo HTML y CSS trabajan juntos para aplicar estilos y construir interfaces. El proyecto incluye ejemplos de estilos en línea, internos y externos, cascada de estilos, reglas `!important`, clases y selectores descendientes.

```mermaid
flowchart LR
    A[HTML] --> B[Selectores CSS]
    B --> C[Clases]
    B --> D[Pseudoestructura]
    B --> E[Descendientes]
    F[CSS externo] --> G[index.html]
    H[CSS interno] --> G
    I[CSS en línea] --> G
    G --> J[Resultado visual]
```

## Demos disponibles

| Ejemplo | Archivo | Conceptos principales |
| --- | --- | --- |
| Introducción a CSS | [`1.intro/index.html`](./1.intro/index.html) | Etiquetas HTML, estilos internos y en línea, clases, títulos y párrafos |
| Selectores descendientes | [`1.intro/descendientes.html`](./1.intro/descendientes.html) | Selección por descendencia, hijo directo y enlaces dentro de listas |

## Cómo se aplican los estilos

El ejemplo principal combina las tres formas básicas de usar CSS:

```mermaid
flowchart TD
    A[CSS externo: estilos.css] --> D[Orden y combinación]
    B[CSS interno: etiqueta style] --> D
    C[Estilo en línea: attribute style] --> D
    D --> E[Estilos finales del elemento]
```

En [`estilos.css`](./1.intro/estilos.css) se utiliza `@import` para cargar [`estilos2.css`](./1.intro/estilos2.css). Esta última hoja establece el fondo rojo con `!important`, lo que permite observar cómo esta declaración modifica la cascada habitual de CSS.

## Estructura del proyecto

```text
proyectos_css/
├── 1.intro/
│   ├── index.html
│   ├── descendientes.html
│   ├── estilos.css
│   └── estilos2.css
└── README.md
```

## Conceptos prácticos

- **Selectores de etiqueta:** permiten aplicar estilos a elementos como `h1`, `p` y `body`.
- **Selectores de clase:** reutilizan estilos mediante atributos como `class="pais"`.
- **Selectores descendientes:** muestran cómo una regla puede alcanzar elementos dentro de otros contenedores.
- **Selector de hijo directo:** utiliza `>` para seleccionar elementos que están directamente dentro de otro elemento.
- **Cascade e herencia:** combina hojas externas, estilos internos y estilos en línea.
- **!important:** fuerza una declaración sobre otras reglas normales.
- **Listas anidadas:** sirven para practicar relaciones entre elementos HTML.

## Ejecutar el proyecto

No requiere instalación ni dependencias.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/emmachoquesandoval/proyectos_css.git
   ```

2. Entra en la carpeta:

   ```bash
   cd proyectos_css
   ```

3. Abre `1.intro/index.html` o `1.intro/descendientes.html` directamente en el navegador.
