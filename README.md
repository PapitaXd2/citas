# Barbería · Sistema de citas

Sistema web para agendar citas en un negocio local. Equipo: Augusto Pale Hernández, Alexis Isai López Quiroz y Alexis Daniel Perez Becerra.

## Instalación
1. Copiar la carpeta en htdocs (Windows) o /var/www/html (Ubuntu).
2. En PostgreSQL crear la base `citas` y el usuario `citas_app`.
3. Ejecutar `crear_base.sql` en la base `citas`.
4. Copiar `config/db.ejemplo.php` como `config/db.php` y poner la contraseña.
5. Registrarse y dar rol de administrador con UPDATE usuarios SET rol = 'admin' ...

## Arquitectura cliente-servidor

    Navegador (HTML, CSS, JS)
         |  petición HTTP / fetch           ^ HTML o JSON
         v                                   |
    Apache + PHP (index.php -> controlador -> modelo -> vista)
         |  consultas SQL con PDO            ^ resultados
         v                                   |
    PostgreSQL (usuarios, servicios, citas)

## Mapa del sitio


## ¿Web 1.0 o Web 2.0?
[Nuestro sistema es Web 2.0 porque permite que los usuarios interactúen con la página, puedan crear una cuenta, iniciar sesión, consultar los servicios y agendar sus propias citas. Además, la información se guarda en una base de datos. Si fuera Web 1.0, solamente mostraría información de la barbería, como precios y servicios, pero los usuarios no podrían realizar citas ni modificar información.]

## Prueba con usuarios
[El sistema fue probado por integrantes del equipo y algunos compañeros. Durante las pruebas se revisó el registro de usuarios, el inicio de sesión y el apartado de citas. Algunas dificultades fueron entender cómo agendar una cita y encontrar ciertas opciones. Por eso se hicieron algunos ajustes en los botones, los apartados y los mensajes para que fuera más fácil utilizar la página.]

## ¿Qué nos habría ahorrado Laravel?
Laravel nos habría ahorrado tiempo al momento de crear las rutas y organizar las diferentes partes del sistema. También facilita el uso de modelos y vistas para conectar la base de datos y mostrar la información. Además, cuenta con herramientas para el registro y el inicio de sesión, evitando tener que programar esas funciones desde cero.
