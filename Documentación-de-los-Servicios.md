## Frontend Cloud Function
Esta función en la nube se encarga de manejar las solicitudes de los usuarios desde la interfaz de usuario de una aplicación web. Su funciones principales son mostrar el menú del restaurante y permitir a los usuarios seleccionar opciones, darle al usuario recomendaciones según su selección de menú. Permite que los usuarios consultar por disponibilidad de reservaciones, además de propocionar un espacio para mandar retroalimentación. Utiliza la biblioteca Next.js para manejar el enrutamiento y la renderización del lado del servidor, lo que proporciona una experiencia de usuario más rápida y receptiva. 
## Backend Cloud Function
Esta función es el núcleo de la lógica de la aplicación. Se encargar de manejar las solicitudes del frontend, procesarlas y proporcionar respuestas
adecuadas. Se encarga de realizar el manejo de errores y la integración de las demás funciones. Por lo que sea crea un API RESTful que proporciona la obtención de recomendaciones de menú, sugerencias de hora, envío y recuperación de retroalimentación, y acceso al menú del restaurante. La aplicación está configurada para permitir solicitudes CORS desde http://localhost:5555/, lo que facilita el desarrollo y la integración con clientes web. Con el fin de mantener un código modular y organizado, la aplicación utiliza controladores para manejar diferentes rutas y operaciones lógicas asociadas a cada una.

## Recomendación de Comida Cloud Function
Esta función se encarga de gestionar las solicitudes para obtener recomendaciones personalizadas de comidas basadas en los parámetros proporcionados por el usuario. Recibe parámetros de consulta (query) a través de la URL y valida si los parámetros son válidos y corresponden a comidas disponibles en el menú.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.

### Salida Esperada:
Respuesta HTTP con un objeto JSON que contiene la recomendación de comida personalizada basada en los parámetros proporcionados por el usuario.
En caso de que los parámetros no sean válidos o no se encuentren en el menú, la función devuelve un mensaje de error con el estado HTTP correspondiente.

### Relación con Otras Funciones:
Esta función es llamada por la Backend Cloud Function para obtener información sobre la disponibilidad de horarios según la solicitud del usuario.

### Contribución al Funcionamiento General de la Aplicación:
Esta función es fundamental para proporcionar recomendaciones personalizadas de comidas a los usuarios, lo que mejora la experiencia del usuario al interactuar con la aplicación. Su implementación garantiza que los usuarios reciban recomendaciones precisas y relevantes basadas en sus preferencias. Además, forma parte de la arquitectura orientada a servicios al ser un servicio independiente y altamente escalable en Google Cloud Functions.

## Servicio de Autenticación

Este servicio proporciona funciones para el registro, inicio de sesión, obtención de usuario por ID, eliminación de usuario, restablecimiento de contraseña y actualización de contraseña.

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

El servicio está implementado en Node.js utilizando Express para el enrutamiento y la lógica del servidor. Utiliza el módulo `body-parser` para analizar los cuerpos de las solicitudes JSON y `bcrypt` para el hash de contraseñas. Se comunica con una base de datos SQL Server para almacenar y recuperar información de usuario.

### Relación con Otros Servicios

- **Meal Recommendation Service:** El servicio de autenticación se comunica con este servicio para validar las credenciales de inicio de sesión y obtener recomendaciones personalizadas de comidas.
- **ChatBot Service:** Utilizado para enviar notificaciones por correo electrónico al restablecer la contraseña del usuario.
- **Booking Service:** Se comunica para eliminar las reservaciones asociadas a un usuario al eliminar su cuenta.


## Servicio de Booking Manager
Este servicio se encarga de gestionar las reservas en el restaurante. Proporciona funcionalidades para ver todos los horarios disponibles, horarios reservados, horarios reservados por un usuario específico, así como para realizar y cancelar reservas.

### Funcionalidades Principales:
* allScheduleSlots: Devuelve todos los horarios disponibles para reserva.
* availableScheduleSlots: Devuelve los horarios disponibles para reserva.
* bookedScheduleSlots: Devuelve los horarios que ya han sido reservados.
* userScheduleSlots: Devuelve los horarios reservados por un usuario específico.
### Implementación:
* Utiliza una conexión a una base de datos SQL Server para almacenar y gestionar los horarios de reserva.
* Utiliza Google Cloud Functions para implementar la lógica de negocio y manejar las solicitudes HTTP.
* Utiliza Pub/Sub de Google Cloud para manejar las suscripciones y mensajes entre los servicios.
### Funciones Específicas:
* bookScheduleSlot: Maneja la solicitud de reserva de un horario específico. Verifica la disponibilidad del horario, actualiza la base de datos y envía una notificación por correo electrónico al usuario.
* cancelScheduleSlot: Maneja la solicitud de cancelación de una reserva. Verifica la validez de la solicitud y cancela la reserva correspondiente en la base de datos.
* updateScheduleSlotQuantity: Maneja la solicitud de actualización de la cantidad de personas en una reserva. Verifica la validez de la solicitud y actualiza la cantidad de personas en la reserva correspondiente en la base de datos.
* createScheduleSlot: Crea un nuevo horario de reserva en la base de datos.
* deleteScheduleSlot: Elimina un horario de reserva de la base de datos.

### Relación con Otros Servicios:
Se comunica con otros servicios a través de solicitudes RESTful API y ESBs para funciones como la recomendación de comidas y la autenticación de usuarios.

## Integración con Google Cloud Natural Language API
### Función:
Esta Cloud Function maneja las solicitudes de retroalimentación del usuario para analizar el sentimiento asociado al feedback proporcionado y almacenarlo.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.
- next: Función de middleware para pasar el control al siguiente middleware.'

### Salida Esperada:
Envía una respuesta HTTP con un mensaje de confirmación (`res.status(statusCodes.OK).send({ message })`) basado en el sentimiento analizado.

### Módulos Utilizados:
- **@google-cloud/language:** Utilizado para acceder a la API de Google Cloud Natural Language y realizar el análisis de sentimiento del feedback del usuario.

### Relación con otras funciones:
- **Relación con detectEmotion:** Utiliza la función `detectEmotion` para analizar el sentimiento del feedback proporcionado.
- **Relación con saveFeedback:** Utiliza la función `saveFeedback` para guardar el feedback junto con su sentimiento en Google Cloud Storage.

### Contribución al Funcionamiento General de la Aplicación:
Esta función es crucial para procesar la retroalimentación del usuario, analizando su sentimiento y almacenándolo para futuros análisis. Ayuda a mejorar la interacción usuario-aplicación al proporcionar respuestas apropiadas según el sentimiento detectado.