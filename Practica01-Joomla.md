# Práctica 01 - Instalación de Joomla

## Datos generales

- **Estudiante:** Bryam Villalva
- **Asignatura:** Software Aplicativo
- **Fecha:** 27/11/2026
- **Tema:** Instalación y configuración de Joomla

---


## 3. Herramientas utilizadas

| Herramienta | Función |
|-------------|---------|
| Joomla 5.4.11 | Gestión de contenidos |
| XAMPP | Servidor local |
| Apache | Servidor web |
| PHP | Lenguaje de programación |
| MySQL/MariaDB | Gestión de bases de datos |
| phpMyAdmin | Administración de bases de datos |
| GitHub | Documentación de la práctica |

---

## 4. Procedimiento de instalación

### 4.1. Descarga de Joomla

Se ingresó a la página oficial de Joomla y se descargó la versión **5.4.11**, utilizando el paquete completo en formato ZIP.

[Página oficial de descarga](https://downloads.joomla.org/)

### 4.2. Configuración de XAMPP

Se iniciaron los servicios necesarios para ejecutar Joomla:

- Apache.
- MySQL.

Posteriormente, se descomprimieron los archivos de Joomla en la siguiente ruta:

```text
C:\xampp\htdocs\joomla
```

### 4.3. Inicio de la instalación

Se ingresó desde el navegador a la siguiente dirección:

```text
http://localhost/joomla
```

Se seleccionó el idioma español y se configuró el nombre del sitio web como **mi_web**.

### 4.4. Configuración del administrador

Se configuraron los siguientes datos:

- Nombre del administrador.
- Nombre de usuario.
- Contraseña de acceso.
- Correo electrónico.

> Por motivos de seguridad, no se incluyen las credenciales personales en este repositorio.

### 4.5. Configuración de la base de datos

Se configuró la conexión utilizando los siguientes parámetros:

| Parámetro | Valor |
|-----------|-------|
| Tipo de conexión | MySQLi |
| Servidor | localhost |
| Usuario de MySQL | root |
| Base de datos | joomla_db |
| Cotejamiento | utf8mb4_unicode_ci |
| Cifrado | Predeterminado |

Se verificó mediante phpMyAdmin que la base de datos `joomla_db` existe correctamente.



### 4.6. Finalización de la instalación

Después de configurar la conexión, se completó la instalación de Joomla y se verificó el funcionamiento del sitio web.

### 4.7. Acceso al panel de administración

Se ingresó al panel administrativo mediante la siguiente dirección:

```text
http://localhost/joomla/administrator
```

Desde este panel se pueden administrar:

- Artículos.
- Usuarios.
- Menús.
- Plantillas.
- Extensiones.
- Configuraciones generales.

---

## 5. Evidencias

### Descarga de Joomla

<!-- Insertar captura de la descarga -->

### Archivos de Joomla

<!-- Insertar captura de los archivos -->

### Instalador de Joomla

<!-- Insertar captura del instalador -->

### Configuración de la base de datos

<!-- Insertar captura de la configuración -->

### Base de datos en phpMyAdmin

<!-- Insertar captura de phpMyAdmin -->

### Panel de administración

<!-- Insertar captura del panel -->

---

## 6. Verificación de la práctica

- [x] Descargar Joomla.
      <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2ea92828-c67b-456f-a751-33c930035200" />
- [x] Descomprimir los archivos.
      <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8b18c32a-799f-486d-8bb6-483570f0de46" />
- [x] Configurar el servidor local.
- [ ] <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1c209897-2b34-4b6e-b066-bc8aed6a9926" />

- [x] Acceder al panel de administración.
      <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e2a0a602-6c65-45a4-a996-eae931b37d0c" />


## Funcionalidades del panel administrativo

### 1. Home Dashboard

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5e5ee96d-a96f-4f2e-8278-8bb6cb86bf99" />


Muestra el estado general del sitio web y los accesos rápidos a las herramientas de administración.

### 2. Content

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e4ddedb8-7a71-4927-a731-b60f53a11c14" />


Permite crear, editar y organizar el contenido del sitio web.

### 3. Menus

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c9f1016d-b4da-44e3-b5c5-03d950fd838b" />


Permite crear y modificar los menús de navegación.

### 4. Components

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bb77e091-49f0-4190-b13d-9d207cc1d7bf" />


Permite administrar las funcionalidades adicionales de Joomla.

### 5. Users

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9ef9b432-7ca2-4195-88f4-a9af6ce87ea1" />


Permite gestionar los usuarios, sus roles y permisos.

### 6. System

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5c854ad1-b928-483e-9e62-378c17ec5d0a" />


Permite administrar la configuración general del sistema.

### 7. Help

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/142c6611-62c2-40a0-bd04-cc80fe8e34a0" />


Proporciona documentación y recursos de ayuda.

### 8. Articles

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3b3cdc3a-9dd1-411e-9e5d-a0cf2dd0bda7" />


Permite crear, editar y publicar artículos.

### 9. Article Categories

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8017c46d-2644-4667-baba-8b2615a165d9" />


Permite clasificar y organizar los artículos por categorías.

### 10. Media

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4ed37041-50f1-4fb6-9754-585319aed7fc" />


Permite subir y administrar imágenes y archivos multimedia.

### 11. Modules

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b98c45ec-a67e-4de2-a4ad-85b8f7fc65d4" />


Permite gestionar los bloques de contenido del sitio web.

### 12. Plugins

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/733cd965-152f-4ccf-a72c-e8b097dff29d" />


Permite activar, desactivar y configurar complementos.

### 13. Global Checkin

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f57d09ff-51c0-4cc1-bba5-50a7fec2650b" />


Permite desbloquear elementos reservados durante su edición.

### 14. Cache

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8adaf9b9-34a0-47c8-a82c-9bdd2679e772" />


Permite limpiar y administrar la memoria caché del sitio.

### 15. Global Configuration

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d6d7cee9-0ecc-447e-9471-9d0f210763e1" />


Permite modificar los ajustes generales del sitio web.
