# Resultados Obtenidos

Una vez diseñada la arquitectura del sistema de monitoreo, esta se implementó utilizando el lenguaje de programación _Python_. En esta sección se muestran capturas de los resultados obtenidos del monitoreo de los componentes tanto de la radiobase como del sistema fotovoltaico.

### Prueba 1
Se empieza implementando la parte del cliente, donde se codifica primeramente las clases para cada uno de los parámetros tanto de la radiobase como del sistema fotovoltaico. Estos parámetros se extienden de la clase _Sensors_, la cual devuelve valores que idealmente se deben encontrar dentro de los rangos definidos anteriormente. La siguiente imagen muestra la información recopilada por el cliente de todos los dispositivos que forman parte del sistema:

<img width="681" alt="Prueba1Cliente" src="https://user-images.githubusercontent.com/106417463/172459808-64c11e8a-a1fe-4f2d-ab6e-19d15442e29b.PNG">

Esta información llega al servidor para que sea procesada y formateada:

![Prueba1Server](https://user-images.githubusercontent.com/106417463/172459903-79c3aaa0-c9c0-4dd2-9b78-94ce96d0652b.png)

Luego, se almacena en la base de datos en la tabla STATUS.

<img width="748" alt="Prueba1DB" src="https://user-images.githubusercontent.com/106417463/172460858-a384b615-13c9-4490-80d2-3947488a5054.PNG">

Si existen fallas en algún componente del sistemas, será notificado al usuario mediante correo electrónico:

<img width="723" alt="Prueba1Mail" src="https://user-images.githubusercontent.com/106417463/172460468-4cbb7710-11ff-4593-9880-2d58afaaff06.PNG">

A su vez, esta información se almacenará en la base de datos en la tabla ALARMS.

<img width="747" alt="Prueba1Alarms" src="https://user-images.githubusercontent.com/106417463/172461485-44d25cfb-4f2d-4e87-b5d5-ad755b215ec2.PNG">

### Prueba 2
En la segunda prueba, se realizó el monitoreo de varias radiobases. Es decir, a diferencia de la prueba anterior aquí se va a utilizar varios terminales y cada uno de ellos va a representar a una radiobase, para diferenciarlas se ha cambiado el _client_id_: 

<img width="954" alt="Captura" src="https://user-images.githubusercontent.com/106417463/172463841-1e97e560-b59f-448f-b6b9-bb74f4139efe.PNG">

![Prueba2Client](https://user-images.githubusercontent.com/106417463/172466325-03a580e1-bbcb-474d-b109-b19c37724ac2.jpeg)

Toda esta información llega al servidor para ser procesada y formateada de la misma manera que el caso anterior:

<img width="759" alt="Prueba2Server" src="https://user-images.githubusercontent.com/106417463/172464937-8a330ccd-e05f-4dca-bb7f-bc13d593c4fa.PNG">

Si existen fallas se notificará al usuario mediante correo electrónico y se guardará la información de todas las radiobases en las tablas STATUS y ALARMS de la dase de datos de AWS.

<img width="792" alt="DB" src="https://user-images.githubusercontent.com/106417463/172465292-fbba616e-3413-4e1e-b722-0d8625cb9ff0.PNG">
<img width="748" alt="Prueba2Alm" src="https://user-images.githubusercontent.com/106417463/172465589-88c3c464-3eb2-4d5c-a7de-d76cb2388ffd.PNG">

