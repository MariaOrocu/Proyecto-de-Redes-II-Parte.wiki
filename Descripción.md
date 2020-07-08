**Descripción del trabajo**  

En este proyecto se desarrollará un servidor y un cliente FTP en el lenguaje de programación Java que permita la transferencia de archivos entre ambos. Tanto el cliente como el servidor contarán con una interfaz para poder llevar a cabo sus funciones, el servidor no solo tendrá un usuario, podrá tener cuantos sean necesarios y cada usuario contará con una carpeta individual para almacenar sus archivos. Dicha carpeta la podrá acceder el usuario desde la interfaz del cliente, el cual tiene la funcionalidad de enviar y recibir archivos del servidor.
El servidor se ejecutará de manera continua, cuando el cliente envíe una petición, el servidor responderá y se realizará la transferencia de datos.
Para poder llevar a cabo este proyecto se hará uso de sockets los cuales permiten crear un enlace entre dos programas que se ejecutan independientes uno del otro el manejo de sockets se hará mediante el uso de la librería java.net la cual cuenta con dos clases: Socket que permite la conexión desde el cliente y ServerSocket para realizar la conexión desde el servidor. Además, se utilizará la librería java.io para guardar los archivos, ya que brinda la opción de gestionar datos de entrada/salida. El programa trabajará con datos provenientes de una entrada y sus resultados se enviarán por medio de una salida, en este caso utilizando sockets a través de la red. 

Además, se podrán transferir archivos de manera encriptada y el cliente contará con una carpeta en su equipo en la que podrá observar los archivos disponibles. Esta carpeta debe estarse verificando constantemente para mantenerla actualizada con el servidor. Es decir, los archivos que se agreguen o cambien en la carpeta del equipo del usuario, deben transferirse automáticamente al servidor. 


**Objetivos**

Crear un servidor FTP con una interfaz amigable, que se ejecute de manera continua, admita la petición de varios usuarios y les permita el almacenamiento de archivos de manera independiente mediante el uso de sockets en Java.

Desarrollar un cliente FTP con la función de envío y recepción de archivos al servidor. Y la opción de acceso a la carpeta de cada usuario a través de la interfaz del cliente desarrollada en Java con la finalidad de tener un respaldo de la información. 