# Backend – Express

## 1. Descripción general

El backend de LINO es el componente encargado de procesar las solicitudes del frontend, gestionar las operaciones comerciales y aplicar las validaciones necesarias para el funcionamiento de la tienda online.

Está desarrollado utilizando Node.js y Express, proporcionando servicios que permiten la comunicación entre la interfaz React y la gestión de datos del sistema.

## 2. Tecnologías utilizadas

- Node.js: entorno de ejecución de JavaScript.
- Express 4: framework para desarrollar el servidor y las API.
- JavaScript: lenguaje utilizado para implementar la lógica del servidor.
- JSON: formato utilizado para almacenar información.

## 3. Estructura del backend

El archivo principal del servidor es:

`backend/src/server.js`

El proyecto también incorpora scripts para inicializar y validar la información almacenada.

## 4. Funcionalidades principales

### 4.1. Gestión del catálogo

El backend proporciona operaciones para consultar los productos y filtrar el catálogo según las categorías disponibles.

También contempla respuestas de error cuando se solicita un producto inexistente.

### 4.2. Gestión de pedidos

El servidor procesa las solicitudes relacionadas con la generación de pedidos.

Entre sus responsabilidades se encuentran:

- Recibir la información del pedido.
- Validar los productos seleccionados.
- Comprobar las cantidades solicitadas.
- Verificar la disponibilidad del stock.
- Evitar registros duplicados de pedidos.
- Procesar la información del pedido.

### 4.3. Validación de compras

El backend incorpora controles para evitar operaciones incorrectas, como:

- Cantidades iguales a cero.
- Solicitudes que superan el stock disponible.
- Pedidos sin una sesión iniciada.
- Intentos de registrar compras duplicadas.
- Operaciones concurrentes que puedan comprometer la disponibilidad de productos.

### 4.4. Procesamiento de importes

El sistema contempla el cálculo de los importes correspondientes a los pedidos, incluyendo el costo de envío y el IGV.

### 4.5. Métodos de pago

El proceso de compra contempla las alternativas de pago disponibles en la interfaz:

- Yape.
- Plin.
- Tarjeta.
- Pago en efectivo.

La selección del método de pago forma parte de la información del pedido.

## 5. Comunicación mediante API

El backend utiliza servicios HTTP para recibir y responder las solicitudes realizadas desde el frontend.

Una de las rutas verificadas mediante las pruebas automatizadas es:

`POST /api/pedidos`

Esta operación permite enviar la información necesaria para procesar un pedido y ejecutar las validaciones correspondientes.

## 6. Ejecución del servidor

Para iniciar el backend en el entorno de desarrollo se utiliza:

`npm run dev:api`

Para iniciar el servidor directamente se utiliza:

`npm run start:api`

## 7. Pruebas del backend

El proyecto incorpora pruebas automatizadas mediante el módulo de pruebas nativo de Node.js.

Estas verifican aspectos como:

- Filtrado del catálogo.
- Respuestas para productos inexistentes.
- Validación de cantidades.
- Requerimiento de sesión para realizar pedidos.
- Registro y prevención de duplicados.
- Control del stock.
- Compras concurrentes.
- Cálculo de envío e IGV.

## 8. Importancia del backend

El backend permite centralizar las reglas de negocio y las validaciones del sistema, evitando que las operaciones comerciales dependan exclusivamente de la interfaz gráfica.

## 9. Conclusión

El backend de LINO constituye el componente encargado de procesar las operaciones de la tienda, gestionar los pedidos y garantizar que las solicitudes cumplan las reglas de validación establecidas.