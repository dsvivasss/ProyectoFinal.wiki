# Velocidad del equipo

[Formato velocidad del equipo](https://uniandes-my.sharepoint.com/:x:/g/personal/m_olaya11_uniandes_edu_co/Eez7gnTzUwtClW_tGQyt5RsBqx5-Gm7tYAek_XgQ8iMZHg?e=YlDueN)
<img width="817" alt="image" src="https://github.com/dsvivasss/ProyectoFinal/assets/98785714/78a3c740-0187-4e12-bf17-ba6060555ac9">

# Definición de Frameworks y ambientes

## Web 

Next.js: Next.js es un framework de desarrollo web de código abierto para crear aplicaciones web modernas en React. Permite una fácil implementación funcionalidades dado a sus características avanzadas de enrutamiento, renderizado desde el servidor, generación de página estáticas y mejoras de rendimiento. 

## Móvil 

React Native: Permite crear aplicaciones móviles multi plataforma por medio del lenguaje de programación JavaScript y React. De esta manera, se pueden construir aplicaciones nativas para iOS y Android con una misma base de código logrando mejorar el tiempo de implementación de nuevas funcionalidades para ambos sistemas operativos.  

## Internacionalización 

React-i18next: Dado que el ecosistema en Next.js y React Native es el mismo de React, por medio de esta librería se definen archivos de traducción en múltiples idiomas facilitando la internacionalización de la aplicación. 

## Pruebas 

Jest: Es un framework de pruebas y está diseñado principalmente para realizar pruebas unitarias en aplicaciones JavaScript, incluyendo aplicaciones web, aplicaciones móviles y código en el lado del servidor. 

Cypress: Es un framework de pruebas E2E utilizado en el desarrollo de aplicaciones web permitiendo imitar la interacción de un usuario real con la aplicación.  

Detox: Es una biblioteca de pruebas E2E diseñada para realizar pruebas en aplicaciones móviles escritas en React Native. Permite verificar el comportamiento de una aplicación móvil en un entorno lo más cercano posible a una experiencia de usuario real, al simular interacciones de usuario en dispositivos virtuales o físicos. 

## Backend 

Express.js: Es un framework de código abierto para Node.js creado para simplificar la construcción de aplicaciones en Node.js. Proporciona una capa de abstracción facilitando la construcción y configuración de rutas, middleware y gestión de solicitudes y respuestas HTTP. 

## Cloud 

AWS: Es una plataforma de servicios en la nube ofrecida por Amazon. Proporciona una amplia gama de servicios de infraestructura y servicios de aplicación que permiten a las organizaciones construir y ejecutar aplicaciones y servicios en la nube. 

API Gateway: Es un servicio de AWS que permite crear, publicar, mantener y monitorear API’s para aplicaciones web o servicios en la nube. Ofrece opciones para autenticar y autorizar solicitudes de usuarios, incluyendo la integración con Amazon Cognito. 

Amazon Cognito: Es un servicio de autenticación y autorización que permite agregar fácilmente funciones de registro y autenticación en aplicaciones web y móviles.  

AWS Lambda: Es un servicio de cómputo sin servidor que permite ejecutar código en respuesta a eventos, como solicitudes HTTP, cambios en la base de datos, o eventos generados por otros servicios de AWS. Una de sus características fundamentales es su escalamiento automático para manejar la carga de trabajo, sin necesidad de administrar la infraestructura. Además, solo se paga por uso, permitiendo ahorrar costos mientras la aplicación no se encuentre en uso. 

Amazon SQS: Es un servicio de cola de mensajes completamente administrado que permite a las aplicaciones distribuidas y los microservicios comunicarse entre sí. Cuenta con integración con AWS API Gateway y AWS Lambda, lo cual permite enviar y consumir mensajes de forma fácil y a su propio ritmo. Es altame 

Amazon SNS: Es un servicio de mensajeria que permite enviar notificaciones y mensajes a través de una variedad de canales como correo electrónico, SMS, notificaciones push, etc. 

AWS S3: Es un servicio de almacenamiento en la nube altamente escalable y se utiliza ampliamente para almacenar y recuperar datos en la nube. Permite hospedar páginas web estáticas o cualquier otro recurso que se quiera almacenar.

AWS RDS: Es un servicio de bases de datos relacionales y simplifica la configuración, operación y escalabilidad de las mismas en la nube. 

# Ambientes de ejecución

## Desarrollo
Se utilizarán funciones Lambda desplegadas en AWS para realizar el testing de las funcionalidades nuevas. La base de datos será de tipo mock.

## Calidad
Se aplicarán pipelines de Continuous Delivery. Se hará uso de una base de datos desplegada. Se hará uso de funciones Lambda deplegadas en AWS.

## Producción
Se aplicarán pipelines de Continuous Deployment. Los recursos serán iguales a los de calidad.