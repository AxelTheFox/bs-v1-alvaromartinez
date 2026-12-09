# Wake Up Coffee

## Descripción
Wake Up Coffee es una página web desarrollada con Vue 3 y Bootstrap que representa la página principal de una cafetería ficticia situada en Alcoi (Alacant).
El objetivo del proyecto es mostrar los productos de la cafetería, sus horarios de apertura y sus datos de contacto mediante una interfaz visual, sencilla y adaptable a diferentes dispositivos.

## Tecnologías utilizadas
- Vue 3
- JavaScript
- Vite
- Bootstrap 5
- HTML5
- CSS3

## Instalación y ejecución
Para ejecutar el proyecto en local, sigue estos pasos:

1. Clonar o descargar el repositorio.
2. Instalar las dependencias:

   ```bash
   npm install
   ```

3. Iniciar el servidor de desarrollo:

   ```bash
   npm run dev
   ```

4. Abrir en el navegador la dirección que aparece en la terminal.

## Estructura del proyecto
```text
src/
├── components/
│   ├── NavBar.vue
│   ├── Carrusel.vue
│   ├── Carta.vue
│   ├── Producto.vue
│   ├── Horario.vue
│   └── PieDePagina.vue
├── data/
│   └── productos.js
├── App.vue
└── main.js
```

## Componentes principales
- **NavBar.vue:** barra de navegación con enlaces a las diferentes secciones.
- **Carrusel.vue:** carrusel de imágenes de la cafetería.
- **Carta.vue:** muestra los productos de la cafetería mediante un recorrido con `v-for`.
- **Producto.vue:** tarjeta individual de cada producto, utilizando props y directivas `v-if` para mostrar etiquetas.
- **Horario.vue:** tabla con los días y horarios de apertura.
- **PieDePagina.vue:** información de contacto, dirección y mapa de ubicación.
- **productos.js:** array de objetos con la información de los productos.

## Funcionalidades
- Diseño adaptable a móviles, tablets y ordenadores.
- Navegación entre las distintas secciones.
- Carrusel de imágenes.
- Productos generados dinámicamente mediante `v-for`.
- Etiquetas condicionales con `v-if`.
- Tabla de horarios con Bootstrap.
- Mapa integrado de Google Maps.

## Autor
Proyecto realizado como práctica de desarrollo web con Vue 3 y Bootstrap.
