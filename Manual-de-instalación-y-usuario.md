# Manual de instalación y usuario – LINO

## 1. Introducción

El presente manual describe los procedimientos necesarios para instalar, configurar y ejecutar el sistema LINO – Tienda de Ropa Online.

Está dirigido a desarrolladores que necesiten preparar el entorno de trabajo y a usuarios que deseen conocer las principales funcionalidades de la plataforma.

## 2. Requisitos del sistema

Para ejecutar el proyecto se requieren los siguientes elementos:

- Sistema operativo Windows, Linux o macOS.
- Node.js versión 20 o superior.
- npm.
- Visual Studio Code.
- Conexión a Internet para descargar las dependencias.
- Git para clonar el repositorio.

## 3. Obtener el proyecto

El código fuente se encuentra alojado en GitHub:

https://github.com/Naranjo68/LINO_ECOMERCE

Para descargar el proyecto mediante Git, abrir una terminal y ejecutar:

```bash
git clone https://github.com/Naranjo68/LINO_ECOMERCE.git
```

Ingresar a la carpeta del proyecto:

```bash
cd LINO_ECOMERCE
```

También es posible descargar el repositorio mediante la opción Download ZIP de GitHub.

## 4. Abrir el proyecto en Visual Studio Code

Una vez descargado el repositorio:

1. Abrir Visual Studio Code.
2. Seleccionar File y después Open Folder.
3. Buscar la carpeta LINO_ECOMERCE.
4. Abrir la carpeta principal del proyecto.
5. Comprobar que se encuentre el archivo package.json.

## 5. Instalación de dependencias

Abrir la terminal integrada de Visual Studio Code y ejecutar:

```bash
npm ci
```

Este comando instala las dependencias definidas en package-lock.json, necesarias para ejecutar el frontend y backend.

## 6. Inicialización de datos

Para preparar los datos ficticios iniciales de la tienda, ejecutar:

```bash
npm run init:data
```

El procedimiento genera la información inicial utilizada por el sistema.

Para comprobar la estructura y las reglas básicas de los datos, ejecutar:

```bash
npm run check:data
```

## 7. Ejecución del sistema

Para iniciar simultáneamente el frontend y el backend, ejecutar:

```bash
npm run dev
```

El comando inicia los siguientes procesos:

- Servidor de desarrollo del frontend React mediante Vite.
- Servidor backend desarrollado con Node.js y Express.

La terminal mostrará las direcciones locales de los servicios iniciados. Abrir en el navegador la dirección local que indique Vite.

También es posible iniciar los servicios por separado:

### Frontend

```bash
npm run dev:web
```

### Backend

```bash
npm run dev:api
```

## 8. Funcionalidades para el usuario

### 8.1. Página de inicio

Al ingresar a LINO, el usuario encuentra la interfaz principal de la tienda, desde donde puede acceder a las diferentes secciones y consultar los productos disponibles.

### 8.2. Catálogo de productos

El usuario puede explorar las prendas disponibles, revisar sus características y consultar los productos organizados en el catálogo.

### 8.3. Detalle del producto

Permite consultar información específica de una prenda y seleccionar la cantidad que desea adquirir.

### 8.4. Carrito de compras

El carrito permite:

- Agregar productos seleccionados.
- Modificar cantidades.
- Eliminar productos.
- Revisar el resumen de compra.
- Consultar los importes correspondientes.

### 8.5. Proceso de compra

El usuario puede revisar los productos seleccionados, completar la información requerida y continuar con el proceso de generación del pedido.

### 8.6. Selección de métodos de pago

Antes de confirmar el pedido, el sistema presenta las siguientes alternativas:

- Yape.
- Plin.
- Tarjeta.
- Pago en efectivo.

El usuario selecciona la modalidad que corresponde a su pedido.

Nota: estas opciones forman parte del flujo demostrativo del proyecto académico y no representan una integración con pasarelas de pago reales.

### 8.7. Confirmación del pedido

Después de completar los datos y seleccionar el método de pago, el sistema procesa la solicitud y aplica las validaciones correspondientes antes de registrar el pedido.

## 9. Pruebas del sistema

Para ejecutar las pruebas automatizadas del backend se utiliza:

```bash
npm test
```

El proyecto cuenta con ocho pruebas automatizadas relacionadas con el catálogo, validación de cantidades, sesiones, pedidos, stock, concurrencia y cálculo de importes.

Para compilar el frontend y generar los archivos de producción se utiliza:

```bash
npm run build
```

Los archivos generados se almacenan en la carpeta dist.

## 10. Integración continua

LINO utiliza GitHub Actions para automatizar las verificaciones del proyecto.

El workflow se encuentra en:

`.github/workflows/ci.yml`

Cuando se realiza un Pull Request hacia main o se actualiza dicha rama, se ejecutan las actividades de instalación de dependencias, inicialización de datos, validación JSON, pruebas automatizadas y compilación del frontend.

## 11. Solución de problemas frecuentes

### Error: package.json no encontrado

Este error aparece cuando la terminal no está ubicada en la carpeta principal del proyecto.

Solución: ingresar a la carpeta que contiene package.json y volver a ejecutar el comando.

### Error: npm no se reconoce

Puede ocurrir cuando Node.js no está instalado o no se encuentra configurado en las variables de entorno.

Solución: instalar Node.js y reiniciar la terminal.

### Error durante la instalación de dependencias

Comprobar que exista package-lock.json y que se esté ejecutando el comando desde la carpeta principal.

```bash
npm ci
```

### Error al ejecutar las pruebas

Ejecutar nuevamente la inicialización de datos si se trata de un entorno de pruebas nuevo y revisar el mensaje de error mostrado en la terminal.

```bash
npm run init:data
npm run check:data
npm test
```

## 12. Detener el sistema

Para detener los servidores que se están ejecutando en la terminal, presionar:

`Ctrl + C`

## 13. Conclusión

El presente manual proporciona los procedimientos necesarios para preparar el entorno de desarrollo, instalar las dependencias, inicializar los datos y ejecutar LINO.

Asimismo, describe las principales funcionalidades disponibles para los usuarios y los mecanismos de validación y automatización incorporados en el proyecto.