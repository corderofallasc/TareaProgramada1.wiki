# Manual de Usuario, Servidor TFTP

## Servidor.

Antes de ejecutar el programa, en el proyecto cliente, hay un paquete con llamado "sql" en donde se encuentra la clase conexió, para que funcione se debe cambiar el usuario, la contraseña. También debe dirigirse a la carpeta en C:\Windows\SysWOW64 y Busca Sql Server Configuration Manager, ahi debe aparecer como se muestra en la siguiente figura para asegurarse de que  tenga habilitados todos los servicios.

![](https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/manual2_sql.JPG)


Inicio del servidor

En este apartado es donde se controla la autenticación de los clientes. En la ventana los usuarios ingresan su "usuario" y "contraseña" y pueden iniciar sesión o bien registrarse por primera vez. La interfaz de inicio se visualiza como en la figura 1.1

#Figura 1.1

![Figura1](https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/Manual1.JPG)


Si el usuario ingresa por primera vez, debe presionar el botón registrar y le saldrá un mensaje de éxito como se muestra en la figura 1.2

#Figura 1.2

![](https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/manual3.JPG)
 
Una vez registrado en el sistema, el usuario puede ingresar sus datos y presionar el botón de iniciar sesión. El sistema le mostrará un mensaje de éxito, como se muestra en la siguiente figura 1.3

#Figura 1.3

![]( https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/manual4.JPG)


El siguiente paso es elegir el archivo que el usuario desea enviar. Pueden ser archivos de tipo png, jpg y pmp. COmo se muestran en las figuras 1.4

#Figura 1.4

![](https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/manual5.JPG)


Para comprobar que el sistema está funcionando el sistema le mostrará en consola un mensaje como el que se muestra en la figura 1.4

#Figura 1.5

![](https://github.com/corderofallasc/TareaProgramada1/blob/master/Imagenes/Manual6.JPG)


Seguidamente en el proyecto Servidor, se crea una carpeta con el nombre de usuario y la imagen que el usuario escogió.






