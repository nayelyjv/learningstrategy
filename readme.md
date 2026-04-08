```markdown
# Infografía Interactiva: Aprendizaje Adaptativo

Una infografía web de tipo "lista interactiva" (basada en el Modelo RISEN) desarrollada exclusivamente con HTML y CSS puro. Este proyecto visualiza los hallazgos clave de la investigación sobre estrategias de aprendizaje adaptativo en la educación superior, transformando una lista tradicional en una experiencia de usuario dinámica y atractiva.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![No JavaScript](https://img.shields.io/badge/0%25_JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## ✨ Características Principales

*   **Efecto de Semicírculo (#18):** Los íconos de la lista inician con un semicírculo de fondo. Al pasar el cursor, el segundo semicírculo se desliza mediante una rotación 3D (`rotateY`) para completar la figura.
*   **Línea de Menú Ondulada (#24):** Al hacer hover sobre los títulos, se revela una línea ondulada animada debajo del texto utilizando un SVG codificado en Base64 y animaciones de `background-position`.
*   **Diseño Mobile First:** Totalmente responsivo. En pantallas móviles, se garantiza un área táctil (touch target) amplia y cómoda para la interacción con los dedos.
*   **Código Vanilla:** Cero dependencias. No se utiliza JavaScript, ni Tailwind, ni Bootstrap. Solo HTML semántico y CSS estructurado.

## 🚀 Cómo utilizar

Dado que es un desarrollo frontend estático, no requiere instalaciones, servidores ni compiladores.

1. Clona o descarga este repositorio.
2. Abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).

## ⚙️ Guía de Personalización (Didáctica)

Dentro del bloque `<style>` del archivo HTML, encontrarás comentarios específicos para modificar los efectos principales:

### 1. Cambiar la línea ondulada del título
Busca la clase `.titulo-item`. La línea ondulada está generada por una imagen SVG en formato Base64:
```css
background-image: url('data:image/svg+xml;base64,PHN2ZyB4bWxu...');
```
**¿Cómo cambiarla?** Reemplaza la cadena de texto larga que empieza con `data:image/svg+xml;base64,...` por el código Base64 de tu propio archivo SVG. Puedes convertir tu SVG a Base64 usando herramientas online gratuitas.

### 2. Ajustar la velocidad del semicírculo
Busca el bloque donde se declaran los pseudoelementos del contenedor del ícono:
```css
.contenedor-icono::before,
.contenedor-icono::after {
    /* ... */
    transition: all 0.4s ease-in-out; 
}
```
**¿Cómo ajustarla?** Modifica el valor `0.4s`. 
* Usa `0.2s` para un giro más rápido y repentino.
* Usa `0.8s` para un movimiento más lento y suave.

## 📁 Estructura del Proyecto

```text
├── index.html   # Contiene toda la estructura HTML y los estilos CSS embebidos
└── README.md    # Este archivo de documentación
```

## 📚 Créditos y Fuente Académica

El contenido textual de esta infografía es un resumen sintetizado de la siguiente publicación científica:

*   **Artículo:** *Improving the learning-teaching process through adaptive learning strategy*
*   **Autores:** Elvira G. Rincon-Flores et al.
*   **Revista:** Smart Learning Environments (2024) 11:27
*   **DOI:** [10.1186/s40561-024-00314-9](https://doi.org/10.1186/s40561-024-00314-9)

**Diseño y Desarrollo Frontend:** Nayely Jimenez
```