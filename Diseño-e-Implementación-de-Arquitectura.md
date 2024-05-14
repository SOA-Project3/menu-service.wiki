El diseño inicial de la arquitectura orientada a servicios para el proyecto implicaba que el servicio de backend se comunicara exclusivamente mediante Enterprise Service Buses (ESBs) con los servicios principales: recommendation, chatbot, authentication y booking. Sin embargo, este enfoque presentaba inconvenientes que llevaron a replantear la estrategia de comunicación.

Inicialmente, la idea de utilizar ESBs para todas las comunicaciones en la aplicación parecía lógica, ya que proporcionaba un punto centralizado para la gestión de las comunicaciones entre los servicios. Sin embargo, se identificó que este enfoque tenía limitaciones importantes. Una de las principales preocupaciones era que al utilizar una estructura de datos QUEUE para manejar los requests, se generaba un potencial problema de concurrencia.

Por ejemplo, si dos usuarios realizaban un request al mismo tiempo, los requests se agregaban a la cola en un orden determinado por la naturaleza LIFO (Last In, First Out) de la cola. Esto podía resultar en respuestas mezcladas, ya que el servicio ESB no garantizaba el orden de procesamiento de los requests. Además, la dependencia exclusiva del ESB para todas las comunicaciones generaba un cuello de botella en el sistema y dificultaba la escalabilidad.

![image](https://github.com/SOA-Project3/RESTaurant-backend/assets/79022669/3131c1d2-8406-4828-b018-19bcdeee67fb)

Por lo tanto, se decidió replantear la estrategia de comunicación. En lugar de depender exclusivamente del ESB, se optó por utilizar RESTful API para las comunicaciones entre el backend y los servicios principales. Esta decisión permitió una comunicación más directa y eficiente entre los servicios, evitando los problemas de concurrencia y cuellos de botella asociados con el uso exclusivo del ESB.

La decisión de replantear la estrategia de comunicación, abandonando la dependencia exclusiva del Enterprise Service Bus (ESB) y optando por combinarlo con RESTful API, se basó en varios factores clave que surgieron durante el diseño inicial de la arquitectura orientada a servicios.

* Problemas de concurrencia: El uso exclusivo del ESB para todas las comunicaciones generaba problemas de concurrencia. Al utilizar una estructura de datos QUEUE para gestionar los requests, existía la posibilidad de que los requests de dos o más usuarios se mezclaran en la cola, lo que podía resultar en respuestas incorrectas o inconsistentes.
* Cuellos de botella: La dependencia exclusiva del ESB también generaba cuellos de botella en el sistema. Como todos los requests pasaban por el ESB, este se convertía en un punto centralizado de comunicación que podía saturarse fácilmente, especialmente en situaciones de alta demanda.
* Eficiencia: La comunicación directa mediante RESTful API permitía una comunicación más eficiente entre los servicios. Al evitar el paso adicional a través del ESB, se reducía la latencia y se mejoraba el rendimiento general del sistema.
* Escalabilidad: La combinación de ESB y RESTful API permitía una mayor escalabilidad del sistema. Al utilizar RESTful API para las comunicaciones entre los servicios principales, se podía distribuir la carga de trabajo de manera más efectiva y escalar los servicios de forma independiente según fuera necesario.

![image](https://github.com/SOA-Project3/RESTaurant-backend/assets/79022669/64fa8388-4caa-4b7f-b06e-7e8a309d7095)
