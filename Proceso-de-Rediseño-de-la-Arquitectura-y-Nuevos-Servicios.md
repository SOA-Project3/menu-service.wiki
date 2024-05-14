# SOA Reference Architecture


En el contexto del proyecto My RESTaurant, la arquitectura orientada a servicios (SOA) se define por los siguientes aspectos clave:

* Definición de Servicio: Un servicio en el contexto de SOA es una unidad de funcionalidad autocontenido, accesible a través de una red, que realiza una tarea específica y puede ser utilizado de forma independiente o combinado con otros servicios para crear aplicaciones empresariales.
* Tipos de Servicios: En este proyecto, se utilizarán varios tipos de servicios, como el servicio de Frontend, que maneja la interfaz de usuario, el servicio de Backend, que gestiona la lógica de negocio y la base de datos, el servicio de Autenticación, que maneja la identificación de usuarios, el servicio de Reservas, que gestiona las reservas de los clientes, el servicio de Recomendación de Comida, que ofrece sugerencias de comida basadas en preferencias y el servicio de Análisis de Sentimientos, que analiza el sentimiento del cliente.
* Relaciones entre Servicios: Los servicios se relacionan entre sí de diferentes maneras. Por ejemplo, el Frontend se comunica con el Backend mediante solicitudes REST para obtener y enviar datos. El Backend, a su vez, se comunica con los servicios de Autenticación y Reservas a través de ESBs y REST requests, mientras que se comunica con los servicios de Recomendación de Comida y Análisis de Sentimientos mediante REST requests.
* Conceptos de Diseño e Implementación: En términos de diseño e implementación, se sigue el principio de separación de responsabilidades, donde cada servicio se enfoca en una tarea específica. Además, se utiliza el principio de reutilización, donde los servicios existentes se pueden reutilizar y combinar para crear nuevas funcionalidades.
* Relaciones con otras Arquitecturas y Comunicaciones: La arquitectura SOA se integra con otras arquitecturas y comunicaciones mediante estándares y protocolos de comunicación como REST y ESBs. Esto permite la interoperabilidad entre diferentes sistemas y la fácil integración de nuevos servicios en el futuro.

# Business architecture definition
La definición de la arquitectura empresarial se centra en establecer los procesos de comunicación que se utilizarán, el hosteo de los servicios desde Google Cloud Functions, la organización en GitHub con colaboradores y los repositorios para cada servicio. Esto influye en los procesos, servicios, información y soluciones empresariales que se construirán.
* Procesos de Comunicación: Se establecen procesos de comunicación eficientes entre los diferentes servicios y componentes del sistema. Se utilizará el modelo de comunicación basado en solicitudes REST y Enterprise Service Bus para permitir la interacción entre los servicios de forma segura y eficiente.
* Hosteo de Servicios: Los servicios del proyecto se alojarán en Google Cloud Functions. Esto permite una fácil escalabilidad y mantenimiento de los servicios, ya que Google Cloud Platform se encarga de la gestión de recursos y la escalabilidad automática según la demanda del sistema.
* Organización en GitHub: Se utilizará GitHub como plataforma de gestión de código fuente. Se creará una organización en GitHub para el proyecto, donde se agregarán los colaboradores y se crearán repositorios individuales para cada servicio. Esto facilita la colaboración entre los miembros del equipo y la gestión del código fuente de manera organizada.

# Service identification
La lista de servicios identificados para el proyecto MY RESTaurant:
* Frontend Service: Se encarga de manejar la interfaz de usuario del sistema de menú interactivo.
* Backend Service: Responsable de gestionar la lógica de negocio y la base de datos del sistema.
* Meal Recommendation Service: Ofrece recomendaciones personalizadas de comida basadas en las preferencias del usuario y otros factores.
* Chatbot Service: Proporciona una interfaz de chat para interactuar con los clientes y responder a sus consultas.
* Booking Manager Service: Gestiona las reservas de los clientes, permitiendo ver la disponibilidad de espacios, realizar reservaciones y gestionar reservas futuras.
* Authentication Service: Maneja la autenticación de usuarios, permitiendo registrar nuevos usuarios, autenticar usuarios registrados y gestionar roles de usuario.

# Semantic information model definition
Las relaciones y significados compartidos entre los procesos y servicios se definen de la siguiente manera:

* Frontend Service - Backend Service: La relación entre el servicio frontend y backend se basa en la comunicación RESTful. El frontend envía solicitudes al backend para obtener datos y realizar acciones, como mostrar menús, gestionar reservas y recibir recomendaciones de comida.
* Backend Service - Meal Recommendation Service: El backend se comunica con el servicio de recomendación de comida para obtener sugerencias personalizadas para los clientes. Esta comunicación se realiza mediante solicitudes REST, donde el backend envía información sobre las preferencias del cliente y recibe recomendaciones en respuesta.
* Backend Service - Chatbot Service: El backend se comunica con el servicio de chatbot para proporcionar una interfaz de chat a los clientes. Esta comunicación también se realiza mediante solicitudes REST, donde el backend envía mensajes del cliente al chatbot y recibe respuestas para mostrar al cliente.
* Backend Service - Booking Manager Service: El backend se comunica con el servicio de gestión de reservas para manejar las reservas de los clientes. Esta comunicación implica la verificación de la disponibilidad de espacios, la creación y gestión de reservas, así como la modificación y cancelación de reservas existentes.
* Backend Service - Authentication Service: El backend se comunica con el servicio de autenticación para gestionar la identificación de los usuarios. Esta comunicación implica la autenticación de usuarios registrados, la gestión de roles de usuario y la creación de nuevas cuentas de usuario.

# Service Specification
## Servicio de Recomendación de Comida Cloud Function
* Descripción: Esta función recibe información sobre las preferencias del usuario (plato fuerte, bebida, postre) y recomienda platos del menú del restaurante que se ajusten a esas preferencias, completando la orden según las recomendaciones predeterminadas.
* Interfaz: Utiliza un punto final REST para recibir las preferencias del usuario y devolver las recomendaciones.
* Uso: Los clientes envían solicitudes al servicio con información sobre sus preferencias y reciben las recomendaciones correspondientes.
* Dependencias: Requiere acceso al menú del restaurante para obtener las opciones disponibles y a las preferencias del usuario para generar las recomendaciones.
## Integración con Google Cloud Natural Language API
* Descripción: Implementa un chatbot que consulta al backend y utiliza Google Cloud Natural Language API para analizar el sentimiento del usuario en función de sus interacciones con el bot.
* Interfaz: El servicio de chatbot envía solicitudes REST al backend con las consultas del usuario y recibe las respuestas del Google Cloud Natural Language API.
* Uso: Los usuarios interactúan con el chatbot enviando mensajes, y el chatbot analiza estos mensajes utilizando Google Cloud Natural Language API para determinar el sentimiento del usuario.
* Dependencias: Depende del backend para recibir las consultas del usuario y enviar las respuestas del Google Cloud Natural Language API.
## Servicio de Autenticación
* Descripción: Maneja los usuarios del restaurante, permitiendo gestionar reservas solo a clientes registrados, registrar nuevos clientes y eliminar cuentas propias. La vista de admin permite ampliar el horario disponible para reservas y ver todas las reservas del calendario y modificarlas.
* Interfaz: Tiene endpoints REST para realizar operaciones como registro, inicio de sesión, eliminación de cuentas y gestión de reservas.
* Uso: Clientes y administradores interactúan con el servicio para gestionar sus cuentas y reservas.
* Dependencias: Depende de una base de datos para almacenar la información de los usuarios y sus reservas.
## Servicio de Reservas (Booking Service)
* Descripción: Permite ver la disponibilidad de espacios antes de pedir la reservación, tomando en cuenta el número de personas, con una duración de dos horas por reserva. Permite gestionar reservas futuras (cancelar, cambiar de fecha, hora o número de personas) y ver reservas anteriores.
* Interfaz: Ofrece endpoints REST para consultar disponibilidad, realizar reservas, cancelar reservas y gestionar reservas existentes.
* Uso: Clientes utilizan este servicio para realizar y gestionar sus reservas en el restaurante.
* Dependencias: Depende de una base de datos para almacenar y gestionar la información de las reservas y disponibilidad de espacios.

# Service realization

Ver: [Diseño e Implementación de SOA para My RESTaurant](https://github.com/SOA-Project3/RESTaurant-backend/wiki/Dise%C3%B1o-e-Implementaci%C3%B3n-de-Arquitectura)

# Implementation of service-oriented solutions
Ver repositorios de la organización.