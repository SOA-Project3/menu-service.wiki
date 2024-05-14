El proyecto MY RESTaurant se basa en una arquitectura orientada a servicios en Google Cloud Platform (GCP) para desarrollar un sistema de menú interactivo para un restaurante. La arquitectura consta de varios componentes principales que interactúan entre sí para proporcionar funcionalidades específicas al sistema.

## Componentes Principales:

- **Frontend Service:** Este servicio maneja la interfaz de usuario del sistema de menú interactivo. Se implementa utilizando Google Cloud Functions para proporcionar un servicio escalable e independiente.

- **Backend Service:** Encargado de gestionar la lógica de negocio y la base de datos del sistema. También se implementa como una Cloud Function para garantizar la escalabilidad y la independencia

- **Recommendation Service:** Un servicio independiente que utiliza Google Cloud Functions para ofrecer recomendaciones personalizadas de comida basadas en las preferencias del usuario y otros factores.

- **ChatBot Service:** Utiliza la Google Cloud Natural Language API para analizar el sentimiento del usuario en función de las interacciones con la aplicación.

- **Authentication Service:** Un servicio dedicado a la autenticación de usuarios, permitiendo el registro de nuevos usuarios, autenticación segura de usuarios registrados, restablecimiento de contraseñas para usuarios olvidadizos y gestión de roles de usuario para diferentes niveles de acceso.

- **Booking Service:** Un servicio para la gestión de reservas, que incluye la visualización de disponibilidad de servicios, un proceso de reserva intuitivo y fácil de usar, la cancelación o edición de reservas para usuarios y notificaciones de reservas realizadas.

![](https://estudianteccr-my.sharepoint.com/:i:/g/personal/valesskablanco_estudiantec_cr/EXTDuwJ9-phNp9sdu6n2W4gBIktMBDLvZ0vL_f-ct5wX9A?e=Fxzsbw)

## Naturaleza Orientada a Servicios:

La arquitectura del proyecto se basa en el paradigma de arquitectura orientada a servicios, lo que significa que cada funcionalidad se encapsula en servicios independientes y modulares. Esto proporciona varios beneficios clave:

- **Modularidad:** Cada servicio se enfoca en una tarea específica, lo que facilita la comprensión, el mantenimiento y la escalabilidad del sistema.

- **Independencia:** Los servicios son independientes entre sí, lo que permite realizar actualizaciones y modificaciones en uno sin afectar a los otros. Además, esto facilita la integración de nuevos servicios en el futuro.

- **Escalabilidad:** Al implementar cada servicio como una Cloud Function en GCP, se garantiza una alta escalabilidad según la demanda del sistema, ya que Google Cloud Platform maneja automáticamente la asignación de recursos necesarios para cada función.

## Actualización del Proyecto:
Para mejorar la arquitectura y la comunicación entre los servicios de autenticación y de gestión de reservas (booking manager), se implementó un Enterprise Service Bus (ESB). El ESB actúa como un intermediario entre los servicios, facilitando la comunicación, la integración de datos y la coordinación de las interacciones entre ellos.

El ESB se encarga de enrutar las solicitudes de autenticación y reservas entre los servicios correspondientes, asegurando que la comunicación sea eficiente y segura. Además, el ESB puede realizar transformaciones de datos si es necesario, para que los mensajes enviados entre los servicios estén en el formato correcto.

Al implementar un ESB, se logra una mayor flexibilidad y escalabilidad en la arquitectura del sistema. Los servicios de autenticación y de gestión de reservas pueden evolucionar de forma independiente, ya que el ESB proporciona una capa de abstracción que permite modificar o agregar nuevos servicios sin afectar la funcionalidad existente.

En el contexto actual del proyecto MY RESTaurant, se han agregado nuevos servicios y funcionalidades para mejorar la experiencia del usuario y la eficiencia del sistema.

Estos nuevos servicios se integran en la arquitectura existente como componentes adicionales, manteniendo la modularidad, independencia y escalabilidad que caracterizan a la arquitectura orientada a servicios del proyecto MY RESTaurant en Google Cloud Platform.

Se creó una nueva base de datos que sirve como fuente de datos para los servicios de autenticación y de gestión de reservas (booking manager). Esta base de datos contiene información sobre los espacios disponibles para reservar y los usuarios registrados en el sistema.
Los datos de los espacios disponibles incluyen información como la capacidad máxima, las comodidades disponibles y la disponibilidad en diferentes horarios. Estos datos son utilizados por el servicio de gestión de reservas para mostrar la disponibilidad de espacios y permitir a los usuarios realizar reservas de manera intuitiva y eficiente.

Por otro lado, la información de los usuarios registrados incluye datos como el nombre, correo electrónico, contraseña y roles de acceso. Estos datos son utilizados por el servicio de autenticación para permitir a los usuarios registrarse, iniciar sesión de manera segura y acceder a funcionalidades específicas según sus roles.

Esta nueva base de datos mejora la eficiencia y la escalabilidad del sistema al centralizar la información necesaria para los servicios de autenticación y de gestión de reservas, permitiendo un acceso rápido y seguro a los datos relevantes para cada funcionalidad.
