El proyecto MY RESTaurant se basa en una arquitectura orientada a microservicios en Minikube para desarrollar un sistema de menú interactivo para un restaurante. La arquitectura consta de varios componentes principales que interactúan entre sí para proporcionar funcionalidades específicas al sistema.

## Componentes Principales:

- **Frontend Service:** Este microservicio maneja la interfaz de usuario del sistema de menú interactivo. Se implementa utilizando Google Cloud Functions para proporcionar un microservicio escalable e independiente.

- **Backend Service:** Encargado de gestionar la lógica de negocio y la base de datos del sistema. También se implementa como una Cloud Function para garantizar la escalabilidad y la independencia

- **Recommendation Service:** Un microservicio independiente que utiliza Google Cloud Functions para ofrecer recomendaciones personalizadas de comida basadas en las preferencias del usuario y otros factores.

- **Authentication Service:** Un microservicio dedicado a la autenticación de usuarios, permitiendo el registro de nuevos usuarios, autenticación segura de usuarios registrados, restablecimiento de contraseñas para usuarios olvidadizos y gestión de roles de usuario para diferentes niveles de acceso.

- **Booking Service:** Un microservicio para la gestión de reservas, que incluye la visualización de disponibilidad de servicios, un proceso de reserva intuitivo y fácil de usar, la cancelación o edición de reservas para usuarios y notificaciones de reservas realizadas.

![image](https://github.com/SOA-Project3/RESTaurant-backend/assets/79022669/270c7f54-b399-491a-9ebb-bb34bf383b4f)

## Naturaleza Orientada a Microservicios:

La arquitectura del proyecto se basa en el paradigma de arquitectura orientada a microservicios , lo que significa que cada funcionalidad se encapsula en servicios independientes y modulares. Esto proporciona varios beneficios clave:

- **Modularidad:** Cada microservicio se enfoca en una tarea específica, lo que facilita la comprensión, el mantenimiento y la escalabilidad del sistema.

- **Independencia:** Los microservicios son independientes entre sí, lo que permite realizar actualizaciones y modificaciones en uno sin afectar a los otros. Además, esto facilita la integración de nuevos servicios en el futuro.

- **Escalabilidad:** Al implementar cada microservicio en un contenedor Docker dentro de Minikube, se garantiza la capacidad de escalar de acuerdo con la demanda del sistema. Kubernetes, que gestiona el clúster Minikube, permite la orquestación y escalabilidad automática de los microservicios, asignando recursos según sea necesario.

## Actualización del Proyecto:

### Cambios en la Arquitectura y Comunicación entre Servicios

Para mejorar la arquitectura del sistema y simplificar la comunicación entre los servicios de autenticación y gestión de reservas (booking manager), se ha eliminado el Enterprise Service Bus (ESB). En su lugar, se han adoptado solicitudes de formato REST para la comunicación entre los microservicios. Esta nueva aproximación permite una comunicación más directa y eficiente, simplificando la integración y el mantenimiento del sistema.

### Implementación de Microservicios en Minikube

El proyecto MY RESTaurant ha migrado a una arquitectura de microservicios desplegados en Minikube. Cada microservicio se ejecuta en un contenedor Docker independiente, proporcionando mayor modularidad, independencia y escalabilidad. Minikube facilita la gestión y orquestación de los microservicios en un entorno de clúster Kubernetes local, permitiendo una fácil escalabilidad según la demanda.
### Medidas de Seguridad Implementadas

Para garantizar la seguridad del sistema, se han implementado las siguientes medidas de seguridad:

#### Advanced Encryption Standard (AES)

**Descripción:**
AES (Advanced Encryption Standard) es un algoritmo de cifrado simétrico ampliamente utilizado en la seguridad de la información. Fue establecido como un estándar por el Instituto Nacional de Estándares y Tecnología (NIST) en 2001 y es conocido por su alta seguridad y eficiencia.

**Funcionamiento:**
AES cifra los datos utilizando la misma clave secreta para la encriptación y la desencriptación. Esto significa que cualquier entidad que desee cifrar o descifrar datos debe tener acceso a esta clave secreta. AES puede operar en varias longitudes de clave (128, 192 y 256 bits), siendo AES-256 la más segura y recomendada para la protección de datos sensibles.

**Beneficios:**
- **Seguridad:** AES proporciona un alto nivel de seguridad y es resistente a ataques criptográficos conocidos.
- **Eficiencia:** Es eficiente en términos de rendimiento y puede ser implementado tanto en hardware como en software.
- **Estándar Global:** Es ampliamente aceptado y utilizado como un estándar en la industria.

**Implementación en el Proyecto:**
En el proyecto MY RESTaurant, AES se utiliza para cifrar la información almacenada en la base de datos. Esto incluye datos sensibles como credenciales de usuario y detalles de las reservas. El cifrado asegura que estos datos permanezcan inaccesibles para usuarios no autorizados, incluso si la base de datos es comprometida.

#### JSON Web Tokens (JWT)

**Descripción:**
JWT (JSON Web Tokens) es un estándar abierto (RFC 7519) que define una forma compacta y autónoma de transmitir información entre partes como un objeto JSON. Esta información puede ser verificada y confiable porque está firmada digitalmente.

**Funcionamiento:**
Un JWT consta de tres partes: 
1. **Header (Encabezado):** Contiene el tipo de token (JWT) y el algoritmo de firma (por ejemplo, HMAC SHA256).
2. **Payload (Carga Útil):** Contiene las declaraciones (claims). Las claims son afirmaciones sobre una entidad (normalmente, el usuario) y datos adicionales. Existen tres tipos de claims: registered, public y private claims.
3. **Signature (Firma):** Para crear la firma, se toma el header y el payload, se codifican en base64url, y se firma con un algoritmo especificado en el header usando una clave secreta.

Cuando un usuario se autentica, se emite un JWT que incluye la identidad del usuario y otros datos necesarios. Este token se envía con cada solicitud posterior al servidor. El servidor puede verificar la firma del JWT para asegurarse de que la solicitud es auténtica y autorizar el acceso a los recursos solicitados.

**Beneficios:**
- **Autenticidad y Integridad:** La firma digital garantiza que el contenido del token no ha sido alterado.
- **Eficiencia:** Al ser autónomo, un JWT contiene toda la información necesaria para la autenticación, evitando la necesidad de consultar una base de datos en cada solicitud.
- **Flexibilidad:** JWT puede contener cualquier tipo de información relevante para la autenticación y autorización, lo que facilita la implementación de políticas de acceso complejas.

**Implementación en el Proyecto:**
En el proyecto MY RESTaurant, JWT se utiliza para autenticar y autorizar solicitudes API de manera segura. Cuando un usuario inicia sesión, se emite un JWT que contiene la identidad del usuario y sus permisos. Este token se envía con cada solicitud posterior para asegurar que solo los usuarios autenticados y autorizados puedan acceder a recursos específicos del sistema, como realizar reservas o administrar cuentas.

### Beneficios de la Implementación de Medidas de Seguridad

- **Protección de Datos Sensibles:** El uso de AES para el cifrado de datos asegura que la información almacenada esté protegida contra accesos no autorizados.
- **Seguridad en la Comunicación:** La utilización de JWT para la autenticación y autorización de solicitudes API garantiza que solo usuarios legítimos puedan interactuar con los servicios del sistema.
- **Cumplimiento de Normativas:** La implementación de estas medidas de seguridad ayuda a cumplir con diversas normativas y estándares de seguridad de la información.

Estas medidas de seguridad refuerzan la confianza en el sistema MY RESTaurant, asegurando que la información de los usuarios y las operaciones del restaurante estén protegidas contra posibles amenazas y accesos no autorizados.


