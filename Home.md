# Estudio Técnico del Monitoreo Remoto de un Sistema Fotovoltaico para la Electrificación de Radiobases de Telecomunicaciones

Debido a la orografía en Latinoamérica y en busca de brindar un servicio más confiable y una cobertura óptima, en los últimos años se han instalado múltiples radiobases en sitios de difícil acceso, donde no existe conexión directa a la red eléctrica. En estos casos el uso de sistemas fotovoltaicos ha despertado un gran interés en la industria de las telecomunicaciones, incluso por encima de los tradicionales grupos electrógenos, como una solución a esta problemática. En este contexto, el presente proyecto propone el diseño y modelado de una arquitectura para un sistema de monitoreo de radiobases de telecomunicaciones electrificadas mediante alimentación fotovoltaica, tomando en cuenta todos los requerimientos necesarios para este propósito. Esta arquitectura, a diferencia de lo que existe actualmente, permite analizar el estado tanto de los elementos que componen el sistema fotovoltaico como los elementos de la radiobase. De esta manera, se obtiene información suficiente para prevenir posibles fallos de funcionamiento y actuar de manera inmediata para contrarrestar los mismos.

La siguiente figura muestra el esquema de la conexión de los componentes de un sistema fotovoltaico (panel, controlador, baterías) y los componentes principales de una radiobase (DCDU, BBU, RRU).

<img width="1024" alt="fig2" src="https://user-images.githubusercontent.com/106417463/171268318-9cd5ba2b-a8d5-4f58-b602-04715c837f95.PNG">

## SISTEMAS DE MONITOREO REMOTO DE RADIOBASES CON AUTONOMÍA ENERGÉTICA
En cada uno de los dispositivos que conforman el sistema, se debe tener en cuenta los parámetros específicos que influyen en su rendimiento. Para este caso, se toma en consideración los parámetros de voltaje, corriente y temperatura para el sistema fotovoltaico, que son los mínimos necesarios para evaluar su rendimiento, debido a que con los dos primeros se puede conocer la potencia que entrega el sistema de alimentación y establecer las horas de autonomía, mientras que la temperatura indica la eficiencia con la que las placas solares generan energía. Para el caso de los dispositivos de la radiobase, se añaden dos parámetros adicionales referentes a especificaciones ambientales como la humedad y la presión atmosférica, es importante conocer estos datos debido a que impactan en el rendimiento de los dispositivos reduciendo su vida útil.

El monitoreo remoto de sistemas fotovoltaicos y radiobases provee información que permite su mantenimiento, operación y supervisión, reduciendo costos de operación y evitando interrupciones de energía eléctrica en zonas aisladas. Estos sistemas están constituidos por sensores inalámbricos, que realizan mediciones eléctricas-físicas para los distintos elementos de la radiobase y del sistema fotovoltaico.

Una arquitectura moderna para un sistema de monitoreo remoto, debe contar con tres capas fundamentales: La capa de adquisición, la capa de procesamiento y la capa de almacenamiento y acceso remoto. La primera capa esta conformada por una red de sensores integrados en una red inalámbrica que obtienen la información destinada desde la radiobase y el sistema fotovoltaico. Esta red envía la información obtenida por los sensores a la capa de procesamiento, donde se almacena temporalmente y luego se envía a la capa de almacenamiento y acceso remoto a intervalos predefinidos. Finalmente, en esta capa se gestionan los datos obtenidos en un servidor web, el cual conecta y publica de forma adecuada la información en internet, almacenándola en una base de datos para que luego sea mostrada a los usuarios finales mediante una interfaz web. La siguiente figura muestra las capas que componen un sistema de monitoreo.

![fig3](https://user-images.githubusercontent.com/106417463/171270900-99dc156e-53c2-4b45-be77-fa8f28ac81be.png)


## ARQUITECTURA DEL SISTEMA
 Para el diseño del sistema de monitoreo se plantea un modelo cliente-servidor puesto que se adapta a este caso de uso donde se tienen radiobases alejadas y es necesario concentrar los datos en un único punto al que se pueda acceder desde cualquier lugar. Esta arquitectura esta compuesta de tres partes: el cliente, el servidor y la base de datos. En este caso los clientes son las radiobases que se monitorean, mientras que el servidor funciona como un sistema gestor de la base de datos. El diseño de la arquitectura del cliente, se divide en los componentes del sistema fotovoltaico de alimentación (Paneles, baterías y controlador) y los componentes que conforman el eNodeB (DCDU y BBU ubicados en el gabinete de transmisiones y el RRU ubicado en la torre).

En la siguiente figura se muestran los módulos de los sensores para cada una de las respectivas variables a monitorear, que posteriormente serán heredadas por una superclase denominada Sensors.

<img width="409" alt="fig4" src="https://user-images.githubusercontent.com/106417463/171272712-ee12bef8-a366-4fbf-9de2-3f589602a534.PNG">

Una vez que las clases principales obtienen los datos, se conectan con la clase MainClient para enviar la información al servidor estableciendo un identificador de cliente para diferenciar a cada una de las radiobases monitoreadas. La siguiente figura muestra la arquitectura del cliente:

<img width="702" alt="fig5" src="https://user-images.githubusercontent.com/106417463/171273202-6743582a-a628-49e1-8dcc-dac70bca2658.PNG">

Luego de establecer los diagramas de clases para el cliente, se muestran los diagramas de secuencia donde se visualiza el flujo de la información:

-Diagrama de flujo correspondiente al SFV (Panel).

<img width="649" alt="SecuenPanel" src="https://user-images.githubusercontent.com/106417463/171275221-84bba227-9e7d-4d27-8c35-8aae1acbbc9a.PNG">

-Diagrama de flujo correspondiente al SFV (Batería).

<img width="653" alt="SecuenBateria" src="https://user-images.githubusercontent.com/106417463/171276397-a0cd85b0-4083-4662-9562-125bfd380c2b.PNG">

-Diagrama de flujo correspondiente al SFV (Controlador).

<img width="650" alt="SecuenControl" src="https://user-images.githubusercontent.com/106417463/171276427-9ad8e7df-30d5-49a2-95e0-624d97a07d99.PNG">

-Diagrama de flujo correspondiente a la RB (DCDU).

![SecuenDCDU](https://user-images.githubusercontent.com/106417463/171278765-fd43439f-f24b-4684-bf37-603d97d94ce7.png)

-Diagrama de flujo correspondiente a la RB (BBU).

![SecuenBBU](https://user-images.githubusercontent.com/106417463/171279298-eff8ea8f-9a58-496e-9f53-edecd078ed39.png)

-Diagrama de flujo correspondiente a la RB (RRU).

![SecuenRRU](https://user-images.githubusercontent.com/106417463/171279349-3ba4c245-e5e0-41f9-acb4-3b56b2a1000d.png)

Finalmente, se muestra el diagrama de flujo de toda la información recopilada en el cliente que se envía hacia el servidor mediante el protocolo http:

![Client](https://user-images.githubusercontent.com/106417463/172427099-421d72e3-afdf-4e9f-b807-87f26d900603.png)

Ahora, se muestran cada una de las clases que componen la arquitectura del servidor. Primero se implementa la clase REST Server por medio de la cual el cliente se conecta para el envío de la información. Luego, dicha información llega al Server Engine, que es la unidad de procesamiento principal del sistema de monitoreo, encargada de asignarle un formato y validarla. Ésta clase se conecta con la clase Alarms en caso de que existan fallas, y con la clase Storage Controller para configurar y gestionar el almacenamiento de estas alertas y enviar una notificación al usuario mediante la clase Notification Manager. Además, se conecta con la clase Storage Controller, que es el componente principal encargado del almacenamiento, tanto de los datos del estado de las radiobases como los datos de las alarmas. Luego, se conecta con la clase DBManager que es la encargada de establecer el tipo de base de datos que se va a utilizar para almacenar la información.

![Server](https://user-images.githubusercontent.com/106417463/172430475-027da2ed-b674-4c79-84a2-6af80fc36ac2.png)

Finalmente, el siguiente diagrama muestra el flujo de la información en el server:

![SecuenServer](https://user-images.githubusercontent.com/106417463/172433933-93e67c21-33d6-442a-8ef5-82d4f62d3045.png)


