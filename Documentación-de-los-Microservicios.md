## Frontend
Este microservicio en la nube se encarga de manejar las solicitudes de los usuarios desde la interfaz de usuario de una aplicación web. Su funciones principales son mostrar el menú del restaurante y permitir a los usuarios seleccionar opciones, darle al usuario recomendaciones según su selección de menú. Permite que los usuarios consultar por disponibilidad de reservaciones, además de propocionar un espacio para mandar retroalimentación. Utiliza la biblioteca Next.js para manejar el enrutamiento y la renderización del lado del servidor, lo que proporciona una experiencia de usuario más rápida y receptiva.
Al utilizar microservicios y Minikube, el frontend se conecta directamente con los microservicios que desea utilizar y los cuales permiten solicitudes CORS desde los puertos 3000, 3001, 5555 y el 8000. 

## Menú
Este microservicio se encarga de retornar las opciones de menú que el restaurante ha dispuesto para la venta. Estos se distribuyen en meals, drinks y desserts. 

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.

### Salida Esperada:
Respuesta HTTP con un objeto JSON que contiene todas las opciones de comida separadas por meals, drinks y desserts.

### Relación con Otros Microservicios:
Este microservicio es llamado por Frontend para mostrar el menú al usuario.

## Recomendación de Comida
Este microservicio se encarga de gestionar las solicitudes para obtener recomendaciones personalizadas de comidas basadas en los parámetros proporcionados por el usuario. Recibe parámetros de consulta (query) a través de la URL y valida si los parámetros son válidos y corresponden a comidas disponibles en el menú.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.

### Salida Esperada:
Respuesta HTTP con un objeto JSON que contiene la recomendación de comida personalizada basada en los parámetros proporcionados por el usuario.
En caso de que los parámetros no sean válidos o no se encuentren en el menú, la función devuelve un mensaje de error con el estado HTTP correspondiente.

### Relación con Otros Microservicios:
Este microservicio es llamado por Frontend para obtener información sobre la disponibilidad de horarios según la solicitud del usuario.

### Contribución al Funcionamiento General de la Aplicación:
Este microservicio es fundamental para proporcionar recomendaciones personalizadas de comidas a los usuarios, lo que mejora la experiencia del usuario al interactuar con la aplicación. Su implementación garantiza que los usuarios reciban recomendaciones precisas y relevantes basadas en sus preferencias. Además, forma parte de la arquitectura orientada a servicios al ser un servicio independiente en Minikube.

## Servicio de Autenticación

Este microservicio proporciona funciones para el registro, inicio de sesión, obtención de usuario por ID, eliminación de usuario, restablecimiento de contraseña y actualización de contraseña. Se utilizan JWT para autenticar y autorizar solicitudes API de manera segura. Los tokens contienen información firmada digitalmente, que garantiza la autenticidad y la integridad de los datos transmitidos, evitando accesos no autorizados.

### Endpoint: /register
- **Descripción:** Registra un nuevo usuario en la base de datos.
- **Método HTTP:** POST
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).
  - Fullname: Nombre completo del usuario (string).
  - Rol: Rol del usuario (string).
  - Password: Contraseña del usuario (string).
- **Códigos de respuesta:**
  - 201: Usuario registrado exitosamente.
  - 403: El Id de usuario ya existe.
  - 500: Error interno del servidor.

### Endpoint: /login
- **Descripción:** Inicia sesión con las credenciales proporcionadas.
- **Método HTTP:** POST
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).
  - Password: Contraseña del usuario (string).
- **Códigos de respuesta:**
  - 200: Inicio de sesión exitoso.
  - 403: Credenciales inválidas.
  - 500: Error interno del servidor.

### Endpoint: /getUserById
- **Descripción:** Obtiene los datos de un usuario por su ID.
- **Método HTTP:** GET
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).
- **Códigos de respuesta:**
  - 200: Usuario encontrado.
  - 403: Usuario no encontrado.
  - 500: Error interno del servidor.

### Función: deleteUser
- **Descripción:** Elimina un usuario de la base de datos.
- **Método de activación:** Pub/Sub.
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).

### Función: resetPassword
- **Descripción:** Restablece la contraseña de un usuario y envía una nueva contraseña temporal por correo electrónico.
- **Método de activación:** Pub/Sub.
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).

### Función: updatePassword
- **Descripción:** Actualiza la contraseña de un usuario.
- **Método de activación:** Pub/Sub.
- **Parámetros de entrada:**
  - Id: Identificador único del usuario (string).
  - Password: Nueva contraseña del usuario (string).

### Implementación

Este microservicio está implementado en Node.js utilizando Express para el enrutamiento y la lógica del servidor. Utiliza el módulo `body-parser` para analizar los cuerpos de las solicitudes JSON y `bcrypt` para el hash de contraseñas. Se comunica con una base de datos SQL Server para almacenar y recuperar información de usuario.

### Relación con Otros Servicios

- **Meal Recommendation Service:** El servicio de autenticación se comunica con este servicio para validar las credenciales de inicio de sesión y obtener recomendaciones personalizadas de comidas.
- **Booking Service:** Se comunica para eliminar las reservaciones asociadas a un usuario al eliminar su cuenta.

## Microservicio de Booking Manager
Este microservicio se encarga de gestionar las reservas en el restaurante. Proporciona funcionalidades para ver todos las sucursales disponibles, sus respectivos horarios disponibles, horarios reservados, horarios reservados por un usuario específico, así como para realizar y cancelar reservas. Se utiliza AES para proteger la información almacenada en la base de datos mediante cifrado simétrico ya que proporciona una alta seguridad al cifrar y descifrar datos mediante clave secreta.

### Funcionalidades Principales:
* allScheduleSlots: Devuelve todos los horarios disponibles para reserva.
* availableScheduleSlots: Devuelve los horarios disponibles para reserva.
* bookedScheduleSlots: Devuelve los horarios que ya han sido reservados.
* userScheduleSlots: Devuelve los horarios reservados por un usuario específico.

### Implementación:
* Utiliza una conexión a una base de datos SQL Server para almacenar y gestionar los horarios de reserva.
