# Presentación del Análisis de Software y Propuesta de Desarrollo enfocada en Visitas y Cobranzas

## Análisis de Software Actual

1. **Instalación y Acceso**: Tras la instalación de la aplicación móvil en nuestro dispositivo, identificamos la necesidad de credenciales para acceder a todas las funcionalidades de la aplicación.

2. **Ingeniería Inversa y Seguridad**: Realizamos un proceso de ingeniería inversa en la aplicación, durante el cual descubrimos varios problemas de seguridad.

   - Dirección IP pública del servidor: `181.188.139.50`
   - Puerto: `9090`
   - Ruta del servidor: `DHM`
   - Ruta completa al servidor: [DHM](http://181.188.139.50:9090/DHM/)
   - Archivos .php expuestos: 

![](https://github-production-user-asset-6210df.s3.amazonaws.com/7370358/242468336-1df5fcb4-fb59-4590-9c88-4196262c6067.png)

3. **Vulnerabilidades identificadas**: 

- La aplicación usa una dirección IP estática en lugar de un dominio, lo que puede provocar problemas de seguridad y escalabilidad.
- No se utiliza encriptación SSL para las comunicaciones entre el cliente y el servidor, lo que puede poner en riesgo la información transmitida.
- Las APIs no están protegidas por tokens o cualquier otra forma de autenticación, permitiendo el acceso no autorizado a la información.
- Se utilizan códigos de usuario simples, que pueden ser fácilmente comprometidos, en lugar de contraseñas o claves más seguras.

## Propuesta de Desarrollo de Software enfocada en Visitas y Cobranzas

Propuesta de Desarrollo de Software enfocada en Visitas y Cobranzas
Para abordar las deficiencias identificadas y mejorar la seguridad y funcionalidad, proponemos el desarrollo de una nueva aplicación con enfoque en la gestión de visitas a tiendas y cobranzas:

1. Frontend - React Native:
Desarrollaremos una aplicación móvil en React Native, permitiendo la creación de una interfaz de usuario intuitiva y amigable tanto para Android como para iOS.

2. Backend - Java:
Utilizaremos Java para implementar el servidor, garantizando un rendimiento óptimo, seguridad y escalabilidad.

3. Base de Datos - PostgreSQL:
Implementaremos PostgreSQL para la gestión de datos, asegurando alta integridad y rendimiento.

4. Seguridad Mejorada:
Implementaremos medidas de seguridad robustas, incluyendo encriptación SSL, tokens de autenticación para las APIs, contraseñas hash y roles de usuario.


### Enfoque en Visitas y Cobranzas con Geolocalización

1. **Visitas a Tiendas**: La aplicación permitirá a los repartidores registrar sus visitas a las tiendas en tiempo real, y los administradores podrán ver un registro completo de todas las visitas.

2. **Cobranzas**: Los repartidores podrán registrar las cobranzas realizadas en cada tienda directamente en la aplicación, y esta información estará disponible en tiempo real para los administradores.

3. **Geolocalización**: Con la ayuda de la geolocalización, los administradores podrán asignar tareas basándose en la ubicación del repartidor, mejorando así la eficiencia operativa.

4. **Transparencia para los Clientes**: Los clientes podrán ver la ubicación de su repartidor en tiempo real, incrementando su confianza y satisfacción.

---

## Conclusión

Nuestra propuesta es desarrollar una aplicación segura, escalable y centrada en el usuario, que mejore la gestión de las visitas a tiendas y las cobranzas mediante el uso de geolocalización. Creemos que esta propuesta aportará un gran valor a su empresa y a sus clientes.


## Anexos

![WhatsApp Image 2023-06-01 at 12 15 32 AM](https://github.com/ruddypazd/syslink/assets/7370358/266fc35a-ff02-469a-b9dc-86b94c42073f)


![WhatsApp Image 2023-06-01 at 12 15 30 AM](https://github.com/ruddypazd/syslink/assets/7370358/10883811-afbe-484a-ae95-2e0d332ea75d)

