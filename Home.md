El proyecto MY RESTaurant tiene como objetivo principal diseñar e implementar una arquitectura orientada a servicios en Google Cloud Platform (GCP) para desarrollar un sistema de menú interactivo para un restaurante. Este sistema utilizará las capacidades de Google Cloud Functions para crear servicios independientes y altamente escalables que formen parte de la arquitectura, integrando además la Google Cloud Natural Language API para analizar el sentimiento del usuario y mejorar la interacción con la aplicación.

El proyecto se centra en la mejora de la funcionalidad y usabilidad de una aplicación de menú interactivo preexistente, desarrollada anteriormente por un equipo universitario. La implementación anterior será revisada y mejorada, y se agregarán nuevos servicios para alinearse con los principios de una arquitectura orientada a servicios (SOA). Este proyecto no solo busca mejorar la implementación existente, sino también servir como una oportunidad de aprendizaje para aplicar los principios de arquitectura orientada a servicios en un entorno de desarrollo real.

# Objetivos Generales:

* Mejorar la funcionalidad y usabilidad del proyecto universitario existente.
* Aprender y aplicar los principios de arquitectura orientada a servicios en un proyecto práctico.
* Desarrollar habilidades de documentación y seguimiento de procesos de desarrollo de software.
* Cumplir con los estándares de calidad y plazos establecidos para el proyecto.
* Transformar la arquitectura del proyecto hacia un enfoque puramente orientado a servicios.

# Descripción del Problema
El proyecto se centra en la mejora y ampliación de una aplicación de menú interactivo para un restaurante, que incluye funciones de recomendación de comida y gestión de reservas. La aplicación fue construida por un equipo anterior y ahora se requiere verificar el cumplimiento de los requerimientos, agregar nuevos servicios y hacer los cambios necesarios para alinearla con una arquitectura orientada a servicios (SOA). El objetivo principal es mejorar la implementación existente y asumir la correcta funcionalidad de la aplicación a nivel de servicios.

# Requisitos del Proyecto
## Rediseño de la Aplicación
### Arquitectura Orientada a Servicios: 
La aplicación debe cumplir con los requisitos de una arquitectura orientada a servicios, incluyendo un bus de comunicación entre servicios.
### Proceso de Rediseño: 
Seguir los pasos para crear una arquitectura orientada a servicios, incluyendo la creación de arquitectura de referencia, arquitectura de negocio, identificación, especificación e implementación de servicios, y ampliación de pruebas de integración existentes.
## Nuevos Features
### Servicio de Autenticación: 
Se debe agregar un servicio de autenticación que permita gestionar reservas únicamente a los clientes registrados, permita el registro de nuevos clientes y la eliminación de cuentas propias. También se debe permitir a los administradores ampliar el horario disponible para reservas y ver todas las reservas del calendario para modificarlas.
### Acceso Público al Menú y Recomendaciones: 
El menú y las recomendaciones deben estar disponibles para todo público sin necesidad de registro.
### Sistema de Reservas: 
Se debe poder visualizar la disponibilidad de espacios antes de realizar una reservación, teniendo en cuenta el número de personas en la reservación. La duración de la reservación debe ser de dos horas y los usuarios deben poder gestionar sus reservas futuras (cancelar, cambiar de fecha, hora o número de personas) y ver sus reservas anteriores.
### Requerimientos para el Servicio de Autenticación
* Capacidad de registro de nuevos usuarios.
* Autenticación segura de usuarios registrados.
* Restablecimiento de contraseña para usuarios olvidadizos.
* Gestión de roles de usuario para diferentes niveles de acceso.
### Requerimientos para el Sistema de Reservas
* Posibilidad de visualizar la disponibilidad de servicios.
* Proceso de reserva intuitivo y fácil de usar.
* Cancelación o edición de reserva para usuarios.
* Notificaciones de reservas realizadas.
