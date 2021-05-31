## Descripción del proyecto: 
                            Este proyecto tiene como propósito crear un servidor TFTP, en el lenguaje de programación Java, permitiendo una conexión con base de datos, con el gestor de datos SQL Management Studio, que permita transferir archivos de tipo jpg, png y pmp, mediante sockets.

## Requerimientos
La Corporación Límite Infinito es una multinacional dedicada a la venta de productos básicos de alimentación y cuenta con una cadena de supermercados en Costa Rica, Chile,Japón, Holanda y Canadá. Las oficinas centrales de la empresa se encuentran en Berlín, Alemania. Por lo que sus ejecutivos deben desplazarse frecuentemente a diferentes países y la dirección general está preocupada por mantener respaldos de los datos de cada usuario. Por lo que el departamento de desarrollo debe implementar un sistema para realizar copias
automáticas de los archivos de los usuarios, y los últimos cambios que se realizan a los
archivos.
Teniendo en consideración lo anterior, el responsable de desarrollo le asigna la tarea
de programación a su equipo de trabajo y le pide puntualmente:
1. Programar un servidor y un cliente TFTP, que se pueden ejecutar.
2. El proceso del servidor se ejecuta de forma continua y cada vez que un cliente establece
una petición de transferencia de archivo se crea un socket que se lanza en un thread
independiente.
3. Tanto el servidor como el cliente TFTP deben tener una interfaz sencilla para la
configuración de parámetros y la carga de archivos (investigar sobre herramientas en
el mercado).
4. El servidor debe administrar n usuarios. La información de los usuarios se guarda en
una base de datos (de su preferencia). Sin embargo, los archivos de cada usuario se
almacenan en una carpeta individual con el nombre del usuario.
5. El cliente puede enviar y descargar imágenes desde el servidor.
6. Los usuarios se crean en el servidor usando una interfaz gráfica (puede ser web) desde
el cliente, y en el cliente es necesario autenticarse para poder hacer uso del sistema.
7. El servidor no cuenta con interfaz gráfica ni consola, solo es un proceso que se ejecuta
e indica que se ha iniciado para que los usuarios se puedan conectar.
8. La carpeta de cada usuario está asociada a este y se puede acceder haciendo uso de la
interfaz del cliente TFTP. 
9. Adicionalmente, el cliente TFTP debe tener la capacidad de enviar al servidor y recibir
archivos del servidor.
10. El servidor y el cliente permiten la transferencia de archivos .png, jpg y bmp de gran
tamaño.
11. Los archivos se dividen en n partes de forma aleatoria y cada parte se transmite de
forma individual tanto desde el cliente como el servidor.
12. Tanto el cliente como el servidor reensamblan el archivo original en el orden
apropiado y permite que se pueda abrirlo para verlo en forma completa.
13. El sistema debe funcionar de forma similar al ejemplo del video:
https://www.youtube.com/watch?v=FyshjtkuCZ4

# Objetivos

## General: 
* Aplicar os conocimientos par la creación de un servidor TFTP mediante una investigación que permita conectar un cliente a un servidor y transferir imágenes.

## Específicos: 
*Realizar una conexión Cliente-Servidor en Java.
* Investigar el proceso de creación de un servidor TFTP.