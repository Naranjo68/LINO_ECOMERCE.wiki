# Gestión de versiones – Git y GitHub

## 1. Descripción general

El proyecto LINO utiliza Git como sistema de control de versiones y GitHub como plataforma de alojamiento del repositorio remoto.

Estas herramientas permiten registrar los cambios realizados en el código fuente, mantener un historial de modificaciones y facilitar el trabajo colaborativo entre los integrantes del equipo.

## 2. Herramientas utilizadas

- Git: sistema de control de versiones distribuido.
- GitHub: plataforma de alojamiento y colaboración.
- Visual Studio Code: entorno utilizado para desarrollar y gestionar el código.

## 3. Repositorio del proyecto

Nombre del repositorio: LINO_ECOMERCE.

Repositorio remoto:

https://github.com/Naranjo68/LINO_ECOMERCE

El repositorio contiene el código fuente del frontend, backend, scripts, pruebas automatizadas y archivos de configuración del proyecto.

## 4. Organización mediante ramas

El proyecto utiliza ramas para organizar los cambios y evitar trabajar directamente sobre la rama principal.

### 4.1. Rama principal

`main`

Contiene la versión principal del proyecto y recibe las modificaciones después de su revisión e integración.

### 4.2. Ramas de trabajo

Se utilizan ramas independientes para desarrollar funcionalidades y realizar modificaciones específicas.

Ejemplo de rama implementada:

`feature/github-actions-ci`

Esta rama fue utilizada para incorporar la configuración de integración continua mediante GitHub Actions.

## 5. Commits

Los commits permiten registrar los cambios realizados en el repositorio.

Cada commit contiene un identificador y un mensaje que describe la modificación incorporada.

Ejemplo de commit:

`ci: implementar GitHub Actions para LINO`

También se registró una modificación para corregir la configuración del workflow.

## 6. Pull Requests

Los Pull Requests permiten proponer la incorporación de cambios desde una rama de trabajo hacia la rama principal.

En LINO se utilizó este mecanismo para integrar GitHub Actions.

### Pull Request número 6

- Rama de origen: feature/github-actions-ci.
- Rama de destino: main.
- Descripción: implementación de GitHub Actions para automatizar las verificaciones del proyecto.
- Resultado: integrado correctamente.

## 7. Proceso de trabajo colaborativo

El procedimiento utilizado comprende las siguientes actividades:

1. Obtener una copia local del repositorio.
2. Crear una rama para desarrollar una modificación.
3. Realizar los cambios correspondientes en el código.
4. Registrar los cambios mediante commits.
5. Enviar la rama al repositorio remoto.
6. Crear un Pull Request hacia main.
7. Ejecutar las verificaciones automatizadas mediante GitHub Actions.
8. Revisar los resultados y comprobar que no existan errores.
9. Integrar los cambios mediante Merge Pull Request.

## 8. Comandos principales de Git

### Clonar el repositorio

```bash
git clone https://github.com/Naranjo68/LINO_ECOMERCE.git
```

### Consultar el estado del repositorio

```bash
git status
```

### Crear una rama

```bash
git switch -c nombre-de-la-rama
```

### Agregar modificaciones

```bash
git add .
```

### Registrar un commit

```bash
git commit -m "descripcion del cambio"
```

### Enviar cambios a GitHub

```bash
git push -u origin nombre-de-la-rama
```

### Actualizar información del repositorio remoto

```bash
git pull
```

## 9. Beneficios del control de versiones

- Conservación del historial de modificaciones.
- Organización del desarrollo mediante ramas.
- Identificación de los cambios realizados.
- Trabajo colaborativo entre los integrantes.
- Integración controlada de funcionalidades.
- Reducción de conflictos durante el desarrollo.
- Integración con los procesos automatizados de GitHub Actions.

## 10. Conclusión

La utilización de Git y GitHub permite mantener organizado el desarrollo de LINO, facilitando el seguimiento de modificaciones, la colaboración entre integrantes y la integración controlada de nuevas funcionalidades.

La combinación del control de versiones con GitHub Actions contribuye a establecer un proceso de desarrollo más ordenado y verificable.