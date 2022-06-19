**TServer** es un servidor de tiempo escrito en lenguaje Java.<br>
Se ha utilizado como herramienta de desarrollo a [Apache NetBeans IDE](https://netbeans.apache.org/) para Windows aunque también puede ser desarrollado en Linux.<br>
El código fuente puede ser leído [desde aquí](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/NetBeans/TServer/TServer.java).
<br>Gráfico que describe el uso que se le puede dar a esta aplicación:<br>
![tserver-02](https://user-images.githubusercontent.com/21251195/166391478-2c8586ee-b863-4d5f-b303-23604fba2d58.png)
<br>
Haga clic sobre el siguiente enlace para descargar el fichero [TServer.zip](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/NetBeans/TServer.zip) y presione el botón "Download".<br>
Siendo administrador del sistema, abra una consola de comandos y ubicarse en el directorio 'TServer' mediante el siguiente comando:<br>
`cd \base\Proyecto\NetBeans\TServer`<br>
Para conocer la dirección IP de su adaptador de red inalámbrica, ejecute el comando _ipconfig_, por ejemplo:<br>
<br>
`c:\base\Proyecto\NetBeans\TServer>ipconfig|find "LAN"&&ipconfig|find "IPv4"`<br>
`Adaptador de LAN inalámbrica TPLinkWiFi:`<br>
`Adaptador de LAN inalámbrica EncoreWiFI:`<br>
`Adaptador de LAN inalámbrica Conexión de red inalámbrica 5:`<br>
   `Dirección IPv4. . . . . . . . . . . . . . : 192.168.1.12`<br>
   `Dirección IPv4. . . . . . . . . . . . . . : 192.168.1.4`<br>
   `Dirección IPv4 de configuración automática: 169.254.249.137`<br>
<br>
En este caso, la computadora cuenta con varias tarjetas de redes, se elije la 1ra.<br>
Ejecute la siguiente orden, recuerde que tiene que estar instalado Java JVM en su computadora:<br>
`java -jar dist\TServer.jar 337`<br>
Ver en la siguiente imágen:<br>
![TServer en ejecución](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/NetBeans/tserver-03.png)
Para consultar la hora del sistema tiene que hacerlo, por ejemplo, desde un celular/tablet con Android.<br>
Vaya a Google Play Store, busque y descargue la aplicación "[TCP/UDP Test Tool](https://play.google.com/store/apps/details?id=jp.gr.java_conf.tcp_udp_testtool)" e instálelo en su celular/tablet. Puede ser cualquier otra aplicación similar a la mencionada.<br>
Desde la pantalla principal de "TCP/UDP Test Tool" presione el botón __{TCP CLIENT}__.<br>
Luego tiene que ajustar el comportamiento de la prueba, entonces, seleccione el botón "tres puntos verticales" que se encuentra a su derecha, parte superior. Le va a aparecer un menú contextual. Seleccione "Settings".<br>
![tserver01c](https://user-images.githubusercontent.com/21251195/166343686-10cac327-31c6-482e-ac6b-8660a2c4b004.png)
<br>Observe en la imagen superior y active los controles que aparecen en dicha imágen.<br>
Ahora las demás opciones:<br>
![tserver01d](https://user-images.githubusercontent.com/21251195/166344189-11f2631a-71b3-4e31-a152-8cb74318aa99.png)
<br>
Ahora es momento de establecer la 1º conexión al servidor TServer. Donde dice "Target IP" escriba la IP de TServer y en "Target port" ponga 337. Por último presione el botón __{CONNECT}__<br>
![tserver01e](https://user-images.githubusercontent.com/21251195/166344675-92e43c4c-6d6a-429b-bb98-4194f292c631.png)
<br>
En el último renglón de abajo escriba _hora_ y presione el botón __{SEND}__ para consultar la hora del servidor TServer.<br>
El servidor devolverá el mensaje que comienza por "Tiempo actual:", ver imágen superior.<br>
Para consultar la hora desde una aplicación de Windows puede utilizar ClienteTCP.exe que se encuentra en [ClienteTCP.zip](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/RadStudio10.2/ClienteTCP.zip) y [ClienteTCPv1.zip](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/RadStudio2010/ClienteTCPv1.zip) y [ClienteTCPv2.7z](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/RadStudio10.4/ClienteTCPv2.7z)<br>
Contiene el ejecutable, el proyecto para Embarcadero RAD Studio 2010 (ClienteTCPv1), 10.2 (ClienteTCP), 10.4 (ClienteTCPv2) y todo su código fuente en lenguaje C++.<br>
Es compatible con versiones más recientes de [Embarcadero RAD Studio](https://www.embarcadero.com/es/products/rad-studio/start-for-free).<br>
También puede utilizar la edición [C++ Builder: Community Edition](https://www.embarcadero.com/es/products/cbuilder/starter).<br>
Ver en las siguientes imágenes:<br>
![ClienteTCP en ejecución.](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/RadStudio10.2/ClienteTCP-02.png)
<br>
![ClienteTCP en ejecución.](https://github.com/torrentelinux/torrentarium/blob/master/base/Proyecto/RadStudio2010/ClienteTCP-01.png)
<br>
Haga [clic aquí](https://github.com/torrentelinux/torrentarium/tree/master/base/Proyecto/RadStudio10.4/ClienteTCP) para leer el código fuente (RAD Studio 10.4).<br>
Haga [clic aquí](https://github.com/torrentelinux/torrentarium/tree/master/base/Proyecto/RadStudio10.2/ClienteTCP) para leer el código fuente (RAD Studio 10.2).<br>
Haga [clic aquí](https://github.com/torrentelinux/torrentarium/tree/master/base/Proyecto/RadStudio2010/ClienteTCP) para leer el código fuente (RAD Studio 2010).<br>
