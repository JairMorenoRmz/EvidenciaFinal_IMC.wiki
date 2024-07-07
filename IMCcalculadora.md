Bienvenido al proyecto para poder calcular el IMC de la persona que se registre en nuestro software.

El proyecto tiene como objetivo desarrollar una aplicación web que permite a los usuarios calcular su Índice de Masa Corporal (IMC). El IMC es un valor que se calcula a partir de la altura y el peso de una persona y se utiliza para evaluar si una persona tiene un peso saludable. La aplicación está diseñada utilizando Spring Boot para el backend, MySQL como base de datos y NetBeans como entorno de desarrollo. El proyecto está desarrollado en Java y cuenta con una interfaz web sencilla implementada en HTML.

El proyecto está organizado en varias capas para mantener una arquitectura limpia y modular.

controllers: Contiene las clases controladoras que manejan las solicitudes HTTP y dirigen las operaciones necesarias.
IMCController.java
models: Contiene las clases que representan los modelos de datos.
User.java
repositories: Contiene las interfaces que extienden JpaRepository para la interacción con la base de datos.
UserRepository.java
services: Contiene las clases que implementan la lógica de negocio.
IMCService.java
utils: Contiene clases utilitarias y funciones auxiliares.
IMCCalculator.java
src/main/resources/templates

Contiene los archivos HTML que forman la interfaz de usuario.
index.html
result.html
error.html
form.html

Objetivo del Proyecto:
Cálculo del IMC: Permitir a los usuarios ingresar su altura y peso para calcular su IMC.
Almacenamiento de Datos: Guardar los datos del usuario en una base de datos MySQL.
Interfaz Web: Proporcionar una interfaz de usuario sencilla y accesible para interactuar con la aplicación.
Validación de Datos: Asegurar que los datos ingresados por el usuario sean válidos antes de realizar el cálculo del IMC.
Modularidad y Escalabilidad: Diseñar el proyecto de manera que sea fácil de mantener y escalar en el futuro.