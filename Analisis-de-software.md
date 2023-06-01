#Analisis de software 

El Cliente Syslink Srl. nos envio un archivo.apk que es su aplicacion:

## Instalacion
Se instalo el apk en un dispositivo movil, se realizo un analisis rapido y nos dimos cuenta de que no teniamos las credenciales para usar el apk.

## Ingenieria inversa
Se realizo una ingenieria inversa al apk y se encontro la ip publica del servidor y sus archivos .php expuestos y sin seguridad alguna.

Datos encontrados:

Public Ip: 181.188.139.50

Puerto: 9090

Ruta del server: DHM

Ruta completa al server [DHM](http://181.188.139.50:9090/DHM/)

Se encuentran los siguientes archivos .php

![image](https://github.com/ruddypazd/syslink/assets/7370358/1df5fcb4-fb59-4590-9c88-4196262c6067)


Si quisiera saber los clientes simplemente debe ingresar aca [Clientes](http://181.188.139.50:9090/DHM/conex_c.php)

Y asi se identificaron diferentes archivos expuestos:

- Clientes
- Productos
- Visitas
- Horarios

Y muchos otros.



## 3.- 
