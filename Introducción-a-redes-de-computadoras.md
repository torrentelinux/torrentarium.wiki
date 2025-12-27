 <div align="center">
<h1>Introducción a redes de computadoras</h1>
</div>
<div align="right">
<pre>por Eugenio Martínez</pre>
</div>
<br>
<br>
<br>
<h2 class="title">Capítulo: Conectores</h2>

* Programación en lenguaje C y C++: construcción de aplicaciones servidoras y clientes.
* Uso de protocolos TCP/IP mediante el mecanismo de sockets.
* Programación en GNU Linux:
  * Funciones de _<sys/socket.h>_
  * Herramienta de desarrollo: **Apache NetBeans IDE**.
* Programación en Microsoft Windows:
  * Funciones de _<winsock2.h>_
  * Herramienta de desarrollo: **Embarcadero RAD Studio**.

Comunicación cliente/servidor orientada a la conexión (TCP)
![Conexión cliente/servidor.](https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/sockets-01.png)

***

<h2 class="title">Capítulo: Red privada virtual (RPV)</h2>
<h4 class="title">Conexiones seguras entre equipos informáticos<img
src="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/vpn-logotipo02.jpg" alt="" width="250" height="240"
align="right"><br>
</h4>
<br>
VPN quiere decir, en inglés, <i>Virtual private network</i>.<br>
Es una red que conecta una o más computadoras hacia una red más
grande, como una red comercial, que usa Internet.<br>
</div>
Las comunicaciones en una VPN están encriptadas, por lo que sólo las
personas autorizadas tienen acceso a ella.<br>
<br>
Una red privada virtual (RPV) es una sesión cifrada entre el cliente
y el servidor remoto al que está conectado. El servidor remoto puede
actuar como enrutador, enviando los paquetes recibidos del cliente
en su adaptador de red pública a una red segura e independiente
conectada a un segundo adaptador de red privada. <br>
<br>
[Inglés]<br>
A network that connects one or more computers to a large network,
such as a business network, using the Internet. A VPN is encrypted,
so only authorized people have access to it. <br>
<br>
<h2>Antecedentes históricos</h2>
La tecnología VPN se utilizó por primera vez en 1996 cuando un
empleado de Microsoft desarrolló el protocolo <a href="https://github.com/torvalds/linux/blob/master/drivers/net/ppp/pptp.c"
target="_blank" moz-do-not-send="true">PPTP</a> para la familia
de sistemas Windows NT y Windows 95 (consultar en <a
href="https://es.wikipedia.org/wiki/PPTP" target="_blank">Wikipedia</a>).<br>
El protocolo creó una conexión privada más segura entre un
dispositivo de usuario y la internet. Y en Julio de 1999, se publicó
<a href="https://datatracker.ietf.org/doc/html/rfc2637"
target="_blank">su especificación</a> en <a href="#IETF">IETF</a>.<br>
En el siguiente gráfico se muestra un ejemplo de conexión remota
entre el <u>usuario remoto</u> y la infraestructura de una empresa:
<u>oficina central</u> y <u>sede remota</u>.<br>
<br>
<div align="center"><img src="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/conexion-remota-pptp.jpg"
title="Conexión remota con PPTP" alt="Conexión remota con PPTP."
longdesc="Uso del protocolo PPTP." width="801" height="529"><br>
</div>
<br>
<h2>Funcionamiento de una RPV</h2>
Una RPV es dos o más computadoras conectadas a través de una
conexión cifrada a través de Internet.<br>
Esta es una descripción simplificada de cómo funciona una RPV:<br>
<br>
<br>
<div align="center"><img alt="" src="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/rpv-funcio.png" title="Cómo
funciona una red privada virtual." width="730" border="2" height="452"><br>
</div>
<br>
Cuando un usuario se conecta a una RPV, se crea un "túnel". Este
túnel actúa como una línea segura de comunicación. La información
que pasa a través de él no se puede leer si es interceptada porque
se ha cifrado.<br>
El cliente RPV en su computadora y el servidor RPV conocen la clave
del cifrado, por lo que los datos sólo se cifran en tránsito, pero
se pueden descifrar instantáneamente en el origen y en el destino.<br>
Aunque todo suena muy complicado, en lo que respecta al usuario,
este proceso es tan simple como iniciar sesión. El proveedor de RPV
elegido se encarga del resto.<br>
<br>
<h2>¿Cuándo utilizar una RPV?</h2>
    Si la privacidad es importante para Usted, debe usar una RPV cada
    vez que se conecte a Internet.<br>
    Una aplicación RPV se ejecuta en segundo plano en su dispositivo
    para que no se interponga mientras usa otras aplicaciones, transmite
    contenido y navega por Internet.<br>
    Y tendrá la tranquilidad de saber que su privacidad siempre está
    protegida.<br>
    Pero aquí hay algunas situaciones en las que una RPV es
    especialmente útil:<br>
    <ul>
      <li>Mientras se viaja.</li>
      <li>Mientras se transmite.</li>
      <li>Mientras estás en un Wi-Fi público.</li>
      <li>Mientras se juega.</li>
      <li>Mientras se compra en línea.</li>
      <li>Mientras se hacen operaciones financieras, bancarias,
        bursátiles.</li>
      <li>Mientras se comparten archivos.</li>
    </ul>
<br>
 <h2> Tipos de RPV</h2>
<p>Observe en el siguiente gráfico:<br>
</p>
<div align="center"><img moz-do-not-send="true" src="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/esquema-02.png"
alt="Alcance de una RPV" title="Alcance de una RPV." width="496"
height="310"><br>
</div><br>
En el caso de una <b>RPV privada y local</b>, una empresa que tiene
un número pequeño de oficinas remotas, que desea conectarlas a todas
ellas para convertirlas en una única red puede usar este tipo de
conexión.<br>
Se establece una conexión perfecta entre todas las ramas remotas de
la empresa, lo que ayuda a compartir sistemas y recursos de red.<br>
Esto da la sensación de que todas las diferentes redes de las
diversas ramas son una única red.<br>
Y por último, para el caso de una <b>RPV privada y externa</b>, una
empresa puede desear conectarse con la red de su socio.<br>
La <a href="#RAL">RAL</a> de una compañía está conectada con la RAL
de otra compañía para compartir cierta información entre las
empresas para mejores relaciones y procesos comerciales.<br>
Por ejemplo, en el caso de la relación de la cadena de suministro,
las empresas permiten a sus socios conectarse a su red para
compartir la base de datos y otra información relevante.<br>
La RPV-<a href="#Extranet">Extranet</a> permite a las empresas
compartir cierta información con sus socios, como ser, una
aplicación específica de base de datos de clientes y nada más.<br>
Si el equipo que trabaja en esta aplicación de base de datos consta
de 10 personas de una compañía y 5 personas de la compañía asociada,
entonces se crea una RPV segura sólo entre esta pequeña red de 10
sistemas y los otros de 5 sistemas. No se comparten otros recursos
de red, excepto la aplicación de la base de datos.<br>
Esto permite a las empresas trabajar juntas en un entorno seguro y
compartido, al tiempo que permite que su red interna esté segura y
disponible sólo para los usuarios internos.<br>
<br>
<h2>Glosario:</h2>
<a name="Extranet"></a>Extranet: <i>Red externa</i>.<br>
<a name="IETF"></a>IETF: <i>Internet Engineering Task Force</i>.<br>
LAN: <i>Local area network</i>.<br>
<a name="RAL"></a>RAL: <i>Red de área local</i>.<br>
RPV: <i>Red privada virtual</i>.<br>
VPN: <i>Virtual private network</i>.<br>
<br>
<h2>Referencias:</h2>
<ol>
<li>Windows Help and Support: Configure a remote access VPN
Server, O. S. Windows Server 2008 Standard.</li>
<li>Una puerta de enlace de RAS como servidor VPN de un solo
inquilino: <a
href="https://learn.microsoft.com/es-es/windows-server/remote/remote-access/vpn/vpn-top"
target="_blank" moz-do-not-send="true">leer aquí</a>.</li>
<li>Archivo ayuda de Radmin (<a href="https://www.radmin.com"
target="_blank" moz-do-not-send="true">Famatech</a>):
descargar desde aquí <a
href="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/Radmin30es.chm"
target="_blank" moz-do-not-send="true">Radmin30es.chm</a>.</li>
<li>Libro <font face="Courier New, Courier, monospace">Los
protocolos de comunicaciones</font> (Eugenio Martínez):
descargar <a
href="https://github.com/torrentelinux/torrentarium/blob/master/base/biblioteca/protocolos-2022.pdf"
target="_blank" moz-do-not-send="true">desde aquí</a>.</li>
<li>¿Qué es una LAN?: <a
href="https://www.cloudflare.com/es-es/learning/network-layer/what-is-a-lan/"
target="_blank">leer aquí</a>.</li>
<li>Gráfico 'pptp/vpn oficina central, oficina remota y usuarios':
<a
href="https://b0505925-a-f1f07a78-s-sites.googlegroups.com/a/oigaa.com/soporte/vpn/pptp-vpn---oficina-central-oficina-remota-y-usuarios/gif_1.gif"
target="_blank">observar aquí</a>.
</li>
<li>Biblioteca de funciones Winsock: <a href="https://en.wikipedia.org/wiki/Winsock" target="_blank">consultar aquí</a>.
</li>
<li>Install Remote Access as a VPN server: <a
href="https://learn.microsoft.com/en-us/windows-server/remote/remote-access/get-started-install-ras-as-vpn"
target="_blank">leer aquí</a>.</li>
<li>VPNs: Your personal tunnel to privacy: <a
href="https://www.emsisoft.com/en/blog/27485/vpn-privacy-2/"
target="_blank">leer aquí</a>.</li>
<li>Windows service: <a
href="https://en.wikipedia.org/wiki/Windows_service"
target="_blank">leer aquí</a>.</li>
<li>What is a VPN ?: <a
href="https://www.expressvpn.com/what-is-vpn" target="_blank">leer aquí.</a></li>
<li>Frequently Asked Questions about Microsoft's PPTP
Implementation: <a
href="https://www.schneier.com/academic/pptp/faq/"
target="_blank">leer aquí</a>.<br>
</li>
</ol>
<h2>Capítulo: Redireccionamiento de puertos para ocultar servicios en la red</h2>
Leer en el siguiente enlace el artículo <a href="https://gratis-4621032.webadorsite.com/redirigir"
target="_blank">"Sobre cómo ofrecer <u>servicios del sistema</u> y que éstos estén ocultos en una red"</a>.
<br>

<h2>Capítulo: Diferencias entre Linux y Windows</h2>
Leer en el siguiente enlace el artículo <a href="https://basetorrente.blogspot.com/2025/12/que-tiene-linux-que-no-tenga-windows.html" target="_blank">"¿Qué tiene Linux que no tenga Windows?"</a>.

<br>
<hr size="2" width="62%"><a href="https://github.com/torrentelinux"
target="_blank">Eugenio Martínez</a> * Redes de computadoras *
Abril de 2025.<br>
<br>
