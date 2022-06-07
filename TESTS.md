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


A su vez, esta información de igual manera se almacenará en la base de datos en la tabla ALARMS.

<img width="747" alt="Prueba1Alarms" src="https://user-images.githubusercontent.com/106417463/172461485-44d25cfb-4f2d-4e87-b5d5-ad755b215ec2.PNG">

