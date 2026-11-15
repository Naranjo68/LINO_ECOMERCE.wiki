# Gestión de datos – LINO

## 1. Descripción general

El proyecto LINO utiliza archivos en formato JSON para almacenar y gestionar la información necesaria para el funcionamiento de la tienda online.

Este mecanismo permite organizar los datos del catálogo y las operaciones del sistema sin requerir inicialmente un gestor de bases de datos externo.

## 2. Tecnología utilizada

**JSON (JavaScript Object Notation)**

JSON es un formato ligero de intercambio y almacenamiento de información que permite representar datos mediante estructuras organizadas.

En LINO se utiliza para mantener información de la tienda y facilitar su procesamiento desde el backend desarrollado con Node.js.

## 3. Organización de los datos

El proyecto cuenta con el siguiente archivo principal de datos:

`data/tienda.json`

Este archivo contiene información utilizada por el sistema para gestionar los datos de la tienda.

La información se procesa desde el backend y permite realizar operaciones relacionadas con el catálogo y los pedidos.

## 4. Inicialización de datos

El proyecto incorpora un script para generar los datos iniciales:

`scripts/init-data.js`

Para ejecutarlo se utiliza el siguiente comando:

```bash
npm run init:data
```

Este procedimiento permite crear los datos ficticios necesarios para preparar el entorno de ejecución y las pruebas del sistema.

## 5. Validación de datos

LINO incorpora un mecanismo de validación mediante:

`scripts/validate-data.js`

Su ejecución se realiza mediante:

```bash
npm run check:data
```

Este proceso comprueba que el archivo JSON cumpla con la estructura y las reglas básicas establecidas por el proyecto.

## 6. Gestión de la información

La gestión de datos contempla las siguientes operaciones:

- Consulta de información del catálogo.
- Filtrado de productos por categoría.
- Procesamiento de información relacionada con pedidos.
- Registro de operaciones de compra.
- Validación de cantidades solicitadas.
- Control de disponibilidad de productos.
- Prevención de registros duplicados.

## 7. Integridad de la información

El sistema incorpora validaciones para evitar inconsistencias durante las operaciones comerciales.

Entre los controles implementados se encuentran:

- Rechazo de cantidades iguales a cero.
- Validación de disponibilidad de stock.
- Control de compras concurrentes.
- Prevención de pedidos duplicados.
- Validación de la estructura de los datos almacenados.

## 8. Integración con GitHub Actions

La gestión de datos también forma parte del proceso de integración continua.

El workflow de GitHub Actions ejecuta automáticamente los siguientes comandos:

```bash
npm run init:data
npm run check:data
```

De esta manera, se verifica que los datos necesarios para las pruebas se inicialicen y cumplan las reglas de validación.

## 9. Ventajas de la gestión de datos

- Organización de la información.
- Facilidad de inicialización del entorno.
- Validación de la estructura de almacenamiento.
- Integración con las pruebas automatizadas.
- Simplificación del desarrollo y mantenimiento del proyecto.

## 10. Conclusión

La gestión de datos de LINO permite organizar y procesar la información de la tienda mediante archivos JSON, incorporando mecanismos de inicialización, validación e integridad que contribuyen al correcto funcionamiento del sistema.