# Arquitectura de Referencia SOA para MY RESTaurant

La arquitectura de referencia SOA para MY RESTaurant se basa en la definición de servicios independientes y modulares que se combinan para ofrecer funcionalidades específicas dentro de la aplicación. Estos servicios son unidades de funcionalidad independientes que pueden ser accedidos a través de una red y que pueden ser combinados y compuestos entre sí para crear aplicaciones empresariales.

## Definición de Servicios
### Servicio de Autenticación: 
El servicio de autenticación permite gestionar a los usuarios del restaurante, facilitando el registro de nuevos clientes, la autenticación segura de usuarios registrados y la eliminación de cuentas propias. Además, proporciona una vista de administrador que permite ampliar el horario disponible para reservas, así como ver y modificar todas las reservas del calendario. Este sistema garantiza que solo los clientes registrados puedan realizar reservas, mientras que el menú y las recomendaciones están abiertos al público en general sin necesidad de registro.
### Servicio de Recomendación de Comida: 
El servicio de recomendación de comida del restaurante utiliza una función en la nube para recibir y procesar las preferencias de los usuarios, generando recomendaciones personalizadas de platos del menú que se ajusten a esas preferencias. Esta función es crucial para mejorar la experiencia gastronómica de los clientes, ofreciendo sugerencias relevantes y adaptadas a sus gustos individuales, lo que contribuye a la satisfacción y fidelización de los comensales.
### Servicio de Análisis de Sentimientos con ChatBot: 
El servicio de análisis de sentimientos de los usuarios mediante chatbot en MY RESTaurant utiliza la Google Cloud Natural Language API para interpretar y evaluar las emociones expresadas por los clientes durante las interacciones. Este servicio es fundamental para comprender la satisfacción del cliente y permite al restaurante responder de manera efectiva a sus comentarios y opiniones, mejorando así la experiencia general del cliente y la calidad de los servicios ofrecidos.
### Servicio de Gestión de Reservas: 
El servicio de gestión de reservas en MY RESTaurant facilita a los clientes la visualización de la disponibilidad de mesas y horarios, así como la realización de reservas de manera intuitiva y sencilla. Este servicio permite a los usuarios seleccionar la fecha, hora y número de personas para su reserva, y también les brinda la opción de cancelar o modificar sus reservas existentes. Además, el servicio de gestión de reservas proporciona notificaciones automáticas de confirmación de reserva y recordatorios antes de la fecha reservada, garantizando una experiencia fluida y sin problemas para los clientes.
### Servicio de Frontend:
El servicio de frontend en MY RESTaurant es la interfaz de usuario principal que permite a los clientes interactuar con la aplicación de menú interactivo del restaurante. Este servicio se implementa utilizando Google Cloud Functions para proporcionar una interfaz escalable y independiente. El frontend muestra el menú del restaurante, las recomendaciones de comida, y facilita la gestión de reservas. Además, el frontend se integra con otros servicios, como el de autenticación y el de gestión de reservas, para garantizar una experiencia completa y cohesiva para los usuarios.
### Servicio de Backend:
El servicio de backend en MY RESTaurant es responsable de gestionar la lógica de negocio y la base de datos del sistema. Se implementa como una Cloud Function en Google Cloud Platform para garantizar la escalabilidad y la independencia de servicios. Este servicio maneja las solicitudes del frontend, procesa la información necesaria para ofrecer funcionalidades como la gestión de menús, las recomendaciones de comida y la gestión de reservas, y se comunica con otros servicios, como el de autenticación y el de análisis de sentimientos, para proporcionar una experiencia completa a los usuarios.
## Relaciones entre Servicios
* El frontend se comunica con el backend a través de solicitudes REST HTTPS para enviar y recibir datos.
* El frontend envía solicitudes al backend para obtener información del menú, recomendaciones de comida, gestionar reservas, entre otras funcionalidades.
* El backend procesa estas solicitudes y envía las respuestas correspondientes al frontend para mostrar la información al usuario.
* El backend se comunica con los servicios de chatbot y recomendación de comida mediante solicitudes REST.
* Para la autenticación y la gestión de reservas, el backend utiliza un bus de servicios empresariales (ESB) junto con solicitudes REST para comunicarse con los servicios correspondientes.
* Las solicitudes REST se utilizan para transmitir datos entre el backend y los servicios, mientras que el ESB coordina y gestiona la comunicación entre el backend y los servicios de autenticación y gestión de reservas.
* El servicio de Autenticación utiliza una base de datos SQL para almacenar y gestionar la información de los usuarios registrados, incluyendo credenciales, roles y datos de contacto.
* El servicio de Gestión de Reservas también utiliza una base de datos SQL para almacenar información sobre las reservas realizadas, incluyendo fecha, hora, número de personas y detalles de contacto del cliente.
* Ambos servicios acceden a la base de datos SQL para realizar operaciones de lectura y escritura, garantizando la integridad y la seguridad de los datos de autenticación y reservas.
## Diseño e Implementación
* Cada servicio se implementa como una Cloud Function en Google Cloud Platform para garantizar la escalabilidad y la independencia de servicios.
* Los servicios se diseñan con interfaces claras y contratos de servicio que especifican cómo interactuar con ellos.
* Se utilizan estándares y protocolos de comunicación, como REST y Enterprise Service Bus, para facilitar la integración entre los servicios.


