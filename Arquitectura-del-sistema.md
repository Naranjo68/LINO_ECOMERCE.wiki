
# Arquitectura del sistema – LINO

## 1. Descripción general

LINO utiliza una arquitectura cliente-servidor que separa la interfaz de usuario, la lógica de negocio y la gestión de datos.

La solución está desarrollada con React para el frontend y Node.js con Express para el backend.

## 2. Componentes principales

### 2.1. Frontend

Tecnologías:
- React 18.
- Vite.
- JavaScript.
- React Router.
- Lucide React.

Responsabilidades:
- Mostrar el catálogo de prendas.
- Gestionar la navegación entre páginas.
- Permitir la selección de productos.
- Gestionar el carrito de compras.
- Mostrar las opciones de pago.
- Presentar la información de los pedidos.

### 2.2. Backend

Tecnologías:
- Node.js.
- Express 4.

Archivo principal:
- backend/src/server.js

Responsabilidades:
- Gestionar las solicitudes HTTP.
- Procesar las operaciones de la tienda.
- Validar los pedidos.
- Controlar las cantidades y el stock.
- Gestionar las operaciones relacionadas con las compras.

### 2.3. Gestión de datos

El proyecto utiliza archivos JSON para el almacenamiento local de información.

Sus responsabilidades incluyen:
- Mantener la información del catálogo.
- Gestionar los datos de los productos.
- Registrar información relacionada con los pedidos.
- Validar la estructura de los datos.

## 3. Flujo de comunicación

1. El usuario ingresa a la tienda LINO.
2. El frontend React presenta la interfaz.
3. El usuario consulta los productos y realiza operaciones.
4. React envía solicitudes al backend mediante HTTP.
5. Express procesa las solicitudes y aplica las validaciones.
6. El backend gestiona los datos correspondientes.
7. El frontend presenta la respuesta al usuario.

## 4. Diagrama de arquitectura

```text
       USUARIO
          |
          v
   FRONTEND REACT
       + VITE
          |
       HTTP/API
          |
          v
    BACKEND EXPRESS
       + NODE.JS
          |
          v
    GESTION DE DATOS
        JSON
          |
          v
    RESPUESTA AL
       FRONTEND
```

## 5. Herramientas de desarrollo

- Visual Studio Code.
- Node.js.
- npm.
- Git.
- GitHub.
- GitHub Actions.

## 6. Conclusión

La arquitectura de LINO permite separar las responsabilidades del frontend y backend, facilitando el mantenimiento, las pruebas y la evolución de la tienda online.
