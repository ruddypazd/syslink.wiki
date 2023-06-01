# Presentación del Análisis de Software y Propuesta de Desarrollo

## Análisis de Software Actual

1. **Instalación**: Realizamos una instalación de la aplicación móvil proporcionada en un dispositivo para realizar un análisis preliminar. Nos dimos cuenta de la falta de credenciales necesarias para un uso completo.

2. **Ingeniería Inversa**: A través de la ingeniería inversa, identificamos problemas de seguridad importantes, como la exposición de la dirección IP pública del servidor y archivos .php sin seguridad.

3. **Vulnerabilidades**: Las principales vulnerabilidades detectadas incluyen la falta de encriptación SSL, uso de una IP estática en lugar de un dominio, ausencia de tokens de seguridad para las APIs, y códigos de usuario simples que son altamente vulnerables.

---

## Propuesta de Desarrollo de Software

Para abordar las deficiencias identificadas y mejorar la seguridad y funcionalidad, proponemos lo siguiente:

### 1. React Native para el Frontend:

Desarrollaremos una aplicación móvil utilizando React Native, un marco de trabajo de alto rendimiento que permite la creación de aplicaciones nativas para Android e iOS simultáneamente.

### 2. Java para el Backend:

Utilizaremos Java para implementar el servidor, aprovechando su robustez, seguridad y escalabilidad.

### 3. PostgreSQL para la Base de Datos:

Implementaremos PostgreSQL para la gestión de datos, debido a su alta integridad de datos y rendimiento excelente.

### 4. Seguridad Mejorada:

Aseguraremos todas las comunicaciones entre la aplicación y el servidor mediante SSL, utilizaremos tokens de autenticación para las APIs, implementaremos contraseñas hash para proteger las credenciales de los usuarios y desarrollaremos roles y permisos de usuario.

---

## Enfoque en la Geolocalización en Tiempo Real de los Repartidores

Uno de los aspectos más importantes de nuestra propuesta es la implementación de la geolocalización en tiempo real para los repartidores. Esta funcionalidad ofrecerá varios beneficios:

1. **Transparencia para los clientes**: Los clientes podrán ver exactamente dónde se encuentra su repartidor en tiempo real, lo que puede aumentar la confianza y satisfacción del cliente.

2. **Eficiencia operativa**: Los gestores de la empresa podrán monitorizar y gestionar mejor las rutas y tiempos de entrega, mejorando así la eficiencia.

3. **Seguridad del Repartidor**: En caso de cualquier incidente, la localización exacta del repartidor será conocida, lo que puede contribuir a su seguridad.

Implementaremos esta funcionalidad utilizando tecnologías modernas y seguras para garantizar un funcionamiento preciso y en tiempo real.

---

## Conclusión

Nuestra propuesta es desarrollar una aplicación segura, escalable y centrada en el cliente. Creemos que la geolocalización en tiempo real de los repartidores será un fuerte diferenciador y aportará un gran valor a la empresa y a sus clientes. Nos comprometemos a colaborar estrechamente con usted en cada paso del proceso para asegurar un resultado exitoso.
