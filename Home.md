El proyecto MY RESTaurant tiene como objetivo principal diseñar e implementar una arquitectura orientada a microservicios desplegados en Minikube para desarrollar un sistema de menú interactivo para un restaurante. Cada microservicio se ejecutará en un contenedor Docker separado, proporcionando servicios independientes y altamente escalables como parte de la arquitectura orientada a microservicios.

El proyecto se centra en la mejora de la funcionalidad y usabilidad de una aplicación de menú interactivo preexistente, desarrollada anteriormente por un equipo universitario. La implementación anterior será revisada y mejorada, y se agregarán nuevos servicios para alinearse con los principios de una arquitectura orientada a microservicios. Este proyecto no solo busca mejorar la implementación existente, sino también servir como una oportunidad de aprendizaje para aplicar los principios de arquitectura orientada a microservicios en un entorno de desarrollo real.

# Objetivos Generales:

* Mejorar la funcionalidad y usabilidad del proyecto universitario existente.
* Aprender y aplicar los principios de arquitectura orientada a servicios en un proyecto práctico.
* Desarrollar habilidades de documentación y seguimiento de procesos de desarrollo de software.
* Cumplir con los estándares de calidad y plazos establecidos para el proyecto.
* Cambiar la arquitectura del proyecto hacia una puramente orientada a microservicios.

# Descripción del Problema
Este proyecto tiene como objetivo desarrollar un sistema basado en microservicios para un sitio web de restaurante, que permita a los usuarios realizar reservaciones en diferentes localidades del restaurante.
La solución implementará varios modelos de seguridad para asegurar la integridad, confidencialidad, y disponibilidad de la información. El sistema será desplegado en un entorno local utilizando Minikube

### Funcionalidades del Sitio Web

El sitio web del restaurante ofrecerá las siguientes funcionalidades:

1. **Pedir Recomendaciones del Menú:**
   - Los usuarios podrán solicitar recomendaciones del menú sin requerir el uso de inteligencia artificial.

2. **Hacer Reservaciones:**
   - Los usuarios podrán hacer y editar reservaciones en cualquiera de las tres localidades del restaurante.

3. **Administrar Reservaciones:**
   - Un usuario con rol de administrador podrá gestionar las reservaciones, incluyendo la creación, actualización y cancelación de las mismas.

### Componentes del Proyecto

El sistema estará compuesto por una arquitectura de microservicios, cada uno responsable de funcionalidades específicas, tales como la gestión de reservaciones, administración de localidades, manejo de menús y notificaciones a los usuarios.

### Modelos de Seguridad

Para garantizar la seguridad del sistema, se considerarán los siguientes modelos de seguridad. Se debe elegir al menos dos modelos e implementar una o más de sus viñetas:

1. **Cifrado y Seguridad de Datos:**
   - HTTPS/TLS: Para asegurar la transmisión segura de datos entre los usuarios y los servicios.
   - Message-Level Encryption: Cifrado de los datos a nivel de mensaje para proteger la información durante su transmisión.
   - Advanced Encryption Standard (AES): Para proteger la información almacenada.

2. **Integridad y No Repudio:**
   - Digital Signatures: Para garantizar la autenticidad e integridad de los datos transmitidos.
   - Hash Functions (e.g., SHA-256): Para asegurar que los datos no han sido alterados.

3. **Seguridad de la Comunicación:**
   - JSON Web Tokens (JWT): Para autenticar y autorizar solicitudes API de manera segura.

4. **Auditoría y Monitoreo:**
   - Logging y Monitoring: Registro detallado de accesos y acciones realizadas por los usuarios y servicios.
   - Intrusion Detection Systems (IDS): Para detectar actividades sospechosas y potenciales amenazas.

### Despliegue en Minikube

El sistema será desplegado en un entorno local utilizando Minikube, lo cual permitirá una fácil gestión y escalabilidad de los microservicios en un clúster Kubernetes local.
