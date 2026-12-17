# Wake Up Coffee

## Descripción
He realizado la página web de una cafetería de barrio utilizando Vue 3, Vite y Bootstrap. El objetivo es mostrar la carta de productos, los horarios y la información de contacto de la cafetería.

## Tecnologías
- Vue 3
- Vite
- JavaScript
- Bootstrap 5

## Componentes
El proyecto está estructurado en varios componentes:

- NavBar
- Carrusel
- Carta
- Producto
- Horario
- Footer

Los productos se muestran haciendo uso de un array y la directiva `v-for`. Además, se utiliza el paso de datos mediante props para mostrar la información de cada producto en el componente `Producto`.

## Diseño responsive
La web se adapta a móviles, tablets y ordenadores mediante el sistema de rejilla de Bootstrap, utilizando contenedores, filas y columnas con diferentes puntos de ruptura.

La carta muestra un producto por fila en móviles, dos en tablets y tres en ordenadores.

## Funcionalidades
- Barra de navegación fija con el logo y enlaces a las diferentes secciones.
- Carrusel de imágenes de la cafetería y sus productos.
- Carta de productos generada dinámicamente.
- Badges para destacar productos nuevos y veganos.
- Tabla de horarios de apertura.
- Sección de contacto con dirección y mapa.
- Pestañas para separar los productos en Bebidas, Dulces y Salados.
- Precios formateados en euros mediante `Intl.NumberFormat`.

## Instalación
Antes de clonar y ejecutar el proyecto es necesario tener Git y Node.js instalados en el equipo.

Para ejecutar el proyecto hay que realizar estos pasos en una terminal:

```bash
git clone https://github.com/AxelTheFox/bs-v1-alvaromartinez
cd bs-v1-alvaromartinez
npm install
npm run dev
```
