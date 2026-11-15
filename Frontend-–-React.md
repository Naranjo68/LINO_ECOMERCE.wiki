
# Frontend – React

## 1. Descripción general

El frontend de LINO constituye la interfaz gráfica mediante la cual los usuarios interactúan con la tienda online. Está desarrollado utilizando React y Vite, permitiendo organizar la interfaz en componentes reutilizables y facilitar la navegación entre las diferentes secciones del sistema.

## 2. Tecnologías utilizadas

- React 18: construcción de interfaces.
- Vite: servidor de desarrollo y herramienta de compilación.
- JavaScript: implementación de la lógica del frontend.
- React Router DOM: gestión de navegación entre vistas.
- Lucide React: iconografía de la interfaz.
- CSS: estilos y presentación visual.

## 3. Funcionalidades principales

### 3.1. Página de inicio

Presenta la tienda LINO, sus principales secciones y el acceso al catálogo de prendas.

### 3.2. Catálogo de productos

Permite:
- Visualizar las prendas disponibles.
- Consultar información de los productos.
- Explorar las categorías.
- Seleccionar productos para realizar compras.

### 3.3. Carrito de compras

Permite:
- Agregar productos.
- Modificar cantidades.
- Eliminar productos.
- Consultar el resumen de compra.
- Visualizar los importes correspondientes.

### 3.4. Proceso de compra

El frontend permite al usuario revisar su pedido y proporcionar la información necesaria para continuar con la compra.

### 3.5. Métodos de pago

El sistema presenta diferentes alternativas de pago:

- Yape.
- Plin.
- Tarjeta.
- Pago en efectivo.

El usuario puede seleccionar el método correspondiente antes de confirmar su pedido.

## 4. Comunicación con el backend

El frontend se comunica con el backend mediante solicitudes HTTP hacia los servicios API desarrollados con Express.

Esta comunicación permite consultar productos, enviar información de pedidos y recibir respuestas del servidor.

## 5. Estructura y organización

El frontend se organiza mediante componentes, vistas, recursos visuales, estilos y funcionalidades que permiten mantener una separación lógica de responsabilidades.

La estructura facilita el mantenimiento y la incorporación de nuevas funcionalidades.

## 6. Compilación del frontend

Para generar la versión de producción se utiliza el comando:

```bash
npm run build
```

Vite genera los archivos optimizados dentro de la carpeta `dist/`.

## 7. Ejecución en entorno de desarrollo

Para iniciar el entorno de desarrollo del frontend se utiliza:

```bash
npm run dev:web
```

El servidor de desarrollo permite visualizar los cambios realizados durante la programación.

## 8. Conclusión

El frontend de LINO proporciona una interfaz orientada a facilitar la experiencia de compra, integrando el catálogo de productos, carrito de compras y selección de métodos de pago mediante tecnologías modernas de desarrollo web.
