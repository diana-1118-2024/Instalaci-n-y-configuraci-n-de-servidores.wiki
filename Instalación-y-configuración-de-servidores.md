
**UNIDAD ACADÉMICA DE FORMACIÓN TÉCNICA Y TECNOLÓGICA SALVADOR ALLENDE**

# Instalación de servidores en GENIUSSOLUTIONS


### Elaborado por:
* Fernando Chitacapa
* Margarita Fajardo
* Diana Nieves
* Jorge Toapanta
* Danny Sigcho

# Resumen
Esta documentación ofrece una guía detallada sobre la instalación y configuración de servidores en nuestro máquinas virtuales de CentOS y Ubuntu.
Para mejorar la conectividad entre la empresa GeniusSolutions y sus clientes, hemos implementado servidores fundamentales que garantizan un mejor rendimiento en áreas como la comunicación por telefonía, la administración de contenidos multimedia, la gestión de nombres de dominio, y además servidores de correo para la trasferencia de datos y entrega de paquetes.
Todo esto es posible gracias a los benéficos que nos brinda la tecnología hoy en día.

# Introducción

En la actualidad, con la innovación de la tecnología, podemos encontrar servidores más accesibles y eficientes, los cuales facilitan la comunicación y el acceso a la información digital entre ellas se encuentran servidores de correo electrónico (Posfix y Dovecot), Isabela, Plex, DNS y FTP, cada uno desempeña un papel  importante en la era moderna, garantizando el almacenamiento y la gestión de datos, favoreciendo a las empresas como también a  los usuarios.

# Objetivos
## Objetivo General
* Implementar configuraciones de servidores de manera segura y optimizar el rendimiento del mismo.
* Configurar el puerto de cada uno de esto servidores para la correcta conexión.
## Objetivos Específicos
* Modificación de archivos de los servidores para el correcto funcionamiento y envío de mensajes.
 Crear copias de seguridad para que no se pierdan los datos.
* Pruebas de accesibilidad para verificar el envío de mensajes.
# Desarrollo:
## Instalación de servidores 
### Postfix y Dovecot
 
Son herramientas fundamentales en todos los ámbitos, ya que permiten el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrantes entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), este se encarga de gestionar el correo saliente y enviarlo al servidor de destino.

## Instalación de paquetes necesarios 

```sh
sudo yum -y install postfix
```

```sh
sudo yum -y install dovecot
```

```sh
sudo yum -y install s-nail
```
Para verificar que los paquetes se hayan instalado correctamente y ver la ruta de instalación ponemos el siguiente comando: 
 
```sh
whitch potfix
```

```sh
whitch dovecot
```
Editar y modificar los archivos y configuraciones, requiere ciertos permisos del sistema, por ello es recomendable ingresar con el superusuario para no tener inconvenientes.

```sh
su -
```

Una vez dentro del superusuario, entramos al paquete que descargamos de postfix

```sh
cd /etc/potfix
```

## Copia de seguridad

Creamos una copia de seguridad del archivo main.cf y al nuevo lo denominamos main.cf.orig, esto es fundamental ya que en caso de que tengamos algun fallo en el sistema, podemos recuperar la información con la copia de seguridad.

```sh
cp main.cf main.cf.orig
```

## Configuración mediante Vim 

Para configurar y editar el archivo principal de postfix usamos el comando vim:

```sh
vim main.cf
```

Una vez dentro vamos ha descomentar, editar las líneas de código necesarias. Al final del proceso, esto permitirá que las líneas se ejecuten y cumplan su función.

Línea 95: Agregamos el nombre del hostname de nuestro servidor.

```sh
myhostname = dnieves 
 ```
Línea 102, añadimos el nombre de dominio.

```sh
mydomain = centos.org
```
Línea 118, borramos el #

```sh
myorigin = $mydomain
```
Línea 132, descomentamos el #

```sh
inet_interfaces = all
```

Línea 135, comentamos con un #
```sh
#inet_interfaces = localhost
```
Línea 138: Agregamos la versión del Protocolo de Internet para identificar los dispositivos de red.

```sh
inet_protocols = ipv4
```

Línea 135, comentamos con un #
```sh
inet_interfaces = all
```
Línea 183, ponemos el #

```sh
#mydestination
```
Línea 183: borramos el #
```sh
#mydestination = $myhostname, localhost.$mydomain, localhost
```

Línea 283, dirección de red
 
```sh
mynetworks = 192.168.100.0/24
```
Línea 438, borramos el #

```sh
home_mailbox = Maildir/
```
Línea 593: Añadimos la siguiente línea.

```sh
smtpd_banner = $myhostname ESMTP
```
Edición de líneas al final,y ponemos :wq para que se guarden los cambios.

```
smtp_tls_security_level = may
meta_directory = /etc/postfix
shlib_directory = /usr/lib64/postfix
disable_vrfy_command = yes
smtpd_helo_required = yes
message_size_limit = 10240000
#SMTP - configuración de autenticacion
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
smtpd_recipient_restrictions = permit_mynetworks, permit_auth_destination, permit_sasl_authenticated, reject
```

Cambiar la red interna es necesario cuando utilizamos Postfix y Dovecot, ya que garantiza que la función sea más rápida y eficiente.
```sh
nmtui
```
![Captura de pantalla 2025-01-25 060435](https://github.com/user-attachments/assets/8d5b9b5d-9611-4370-b767-b72c49b6c531)

Para verificar que la dirección IP se haya cambiado correctamente, ingresamos en la configuración de nuestra máquina virtual; en este caso, CentOS STREAM 9

![Captura de pantalla 2025-01-19 221255](https://github.com/user-attachments/assets/56296aa5-4e95-4f3a-829f-84441f127a4b)

Configuración del archivo DHCP

Esta sección es importante, ya que configura archivos que tienen fallos en el sistema, asegurando de que los dispositivos conectados a la red tengan un mejor rendimiento.

```
sudo dhcpd -d -cf /etc/dhcp/dhcpd.conf
```


![Captura de pantalla 2025-01-22 221016](https://github.com/user-attachments/assets/49510239-9e57-4290-9c59-152a836a75a7)


## Verificación de dependencias 

```sh
systemctl status dhcpd
```

```sh
systemctl status named
```
```sh
systemctl status httpd
```

```sh
systemctl status vsftpd
```

## Habilitar y arrancar Postfix

```
systemctl enable --now postfix
```

## Configuración del firewall:
```
firewall-cmd --add-service=smtp
```
```
firewall-cmd --runtime-to-permanent
```
```
firewall-cmd --list-all
```

## Reiniciar Postfix
```
systemctl restart postfix
```

Ingresamos a la carpeta de configuración de Dovecot a través de /etc

```
cd /etc/dovecot
```

Editamos el archivo dovecot con el comando vim.

```
vim dovecot.conf
```
Procedemos a descomentar en la línea 30 y eliminamos los ::

```
listen = *
```
Presionamos :wq para guardar y salir.

Después nos ubicamos en el archivo de configuración principal de Dovecot y editamos el archivo con vim.

```
cd conf.d
```

```
vim 10-auth.conf
```
Lina 10, descontentamos el #
```
disable_plaintext_auth = yes
```
Línea 100, borramos numeral y agregamos login al final

```
auth_mechanisms = plain login
```
Ingresamos al archivo vim 10-mail.conf y lo modificamos.

```
vim 10-mail.conf
```
línea 30: descomentamos el # y añadimos maildir:~/Maildir

```
mail_location = maildir:~/Maildir
```

Prosegimos con el siguiente comando. 
```
vim 10-master.conf
```
Descomentamos las líneas 107-109 y debajo del mode = 0666 agregamos lo siguiente:

```
user = postfix
group = postfix
```

Posteriormente entramos en el siguiente comando:
```
vim 10-ssl.conf
```
En la línea 8 agregamos = yes   

```
ssl = yes
```
## Activamos los servicios de POP y IMAP

```
firewall-cmd --add-service={pop3,imap}
```

```
firewall-cmd --runtime-to-permanent
```

```
firewall-cmd --list-all
```

```
shutdown now
```
## Verificar el estado de Postfix

```
systemctl status postfix
```

## Configuración de la variable en el entorno mail

Cambiamos la ubicación de nuestra carpeta ingresando a /etc

```
cd /etc
```
Creamos un archivo llamado profile.c, dentro de /etc.

```
mkdir profile.c
```
Una vez creado el archivo, vamos a configurar la ubicación de almacenamiento de los correos electrónicos.

```
echo 'export MAIL=$HOME/Maildir' >> /etc/profile.c/mail.sh
```

## Creación de usuarios para el envío de correo electrónicos

En esta sección vamos a crear los usuarios con sus respectivas contraseñas y enviar correos electrónicos y  datos, para eso utilizamos el siguiente comando:
```
mkdir nombre de usuario
```
```
passwd nombre de usuario
```
Mostrar usuarios creados

![image](https://github.com/user-attachments/assets/4382b7eb-e58a-498c-90c7-e48ced8a7a85)

## Envío de mensajes 

Para enviar los paquetes ingresamos a un usuario creado.

```
su Diana
```
Después añadimos el nombre del usuario, al cual queremos enviar el mensaje junto con el dominio, utilizando el comando mail.

```
mail Fernando@centos9.org
```
![image](https://github.com/user-attachments/assets/ae8c1ed0-6735-4f1a-a2b3-d5443123a4df)

Mediante al siguiente comando podremos ver el mensaje que se ha enviado de un usuario a otro usuario.

```
cat dead.letter
```
![image](https://github.com/user-attachments/assets/ca929253-2c17-460f-8a96-136c164f8e93)



## Instalación PLEX
Plex es una aplicación con la que puedes convertir tu ordenador en un centro multimedia utilizando el contenido digital que tengas en él.

Añadimos el repositorio de PleX a nuestro sistema.

```
sudo tee /etc/yum.repos.d/plex.repo <<EOF
[plex]
name=Plex Repository
baseurl=https://downloads.plex.tv/repo/rpm/\$basearch/
enabled=1
gpgkey=https://downloads.plex.tv/plex-keys/PlexSign.key
gpgcheck=1
EOF
```
Instalamos Plex Media Server usando yum:
```
sudo yum install plexmediaserver -y
```
Habilitar e iniciar el servicio de Plex
```
sudo systemctl enable plexmediaserver
```
Iniciar el servicio
```
sudo systemctl start plexmediaserver
```
Verificar el estado del servicio
```
sudo systemctl status plexmediaserver
```
Configurar el firewall 
**Si tienes un firewall habilitado, necesitas abrir el puerto que utiliza Plex ****(por defecto, el puerto 32400).**
**Abrir el puerto de Plex**

```
sudo firewall-cmd --zone=public --add-port=32400/tcp –permanent
```

Recargar el firewall:

```
sudo firewall-cmd --reload
```

Acceder a la interfaz web de Plex 

Abrimos nuestro navegador y ingresamos la siguiente dirección para ingresar a Plex.

```
 http://192.168.1.3:32400/web
```

## Evidencia de configuración

Mediante el servidor Plex vamos a subir un video, en el cual demuestra el correcto funcionamiento de los herramientas. Dicho Video servirá como evidencia visual de que están operando las funcionalidades.
 
![Imagen de WhatsApp 2025-01-29 a las 13 38 54_f2c3b5f0](https://github.com/user-attachments/assets/f93a7473-68e4-4e05-9e4f-d289a54a8fba)

 
# Servidor de comunicación ISSABEL

Issabel es un versátil software libre y de código abierto que facilita las comunicaciones unificadas, ofreciendo la flexibilidad para mejorar la funcionalidad con complementos adaptados a sus requisitos únicos. Potencie sus comunicaciones con la capacidad de crear complementos personalizados o aprovechar la experiencia colectiva de la comunidad para el desarrollo. (Issabel Project – Unified Communications And More. . ., 2024)
Instalación del servidor Issabel en VirtualBox
Abrimos nuestro navegador web y nos dirigimos a la página oficial para descargarlo mediante el siguiente enlace: https://www.issabel.org/

## Creación de máquina virtual en VirtualBox

Seleccionamos en "Nuevo" en VirtualBox para generar una nueva máquina virtualy le asignamos un nombre y elegimos el tipo de sistema operativo.

## Asignación de recursos 
 
De la misma manera, le ponemos el tamaño de memoria RAM y disco duro que vamos a ocupar junto con otras configuraciones y hacemos click en iniciar. 

## Inicio del sistema

Después nos aparecerá esta ventana, el cual indica que está iniciándose el sistema.

![Captura de pantalla 2025-01-26 184859](https://github.com/user-attachments/assets/187b49d9-b9ef-4638-a7d8-0fa8a81633c7)


## Método de instalación

Una vez iniciado, el sistema nos irá guiando paso a paso en el proceso de la instalación.

## Configuración de contraseñas

Establecimos la contraseña para el usuario root y para la cuenta del usuario, añadimos el disco duro que anteriormente creamos, elegimos la versión a instalar (en este caso, la versión 16)


![Captura de pantalla 2025-01-26 220546](https://github.com/user-attachments/assets/6396fa6b-c677-4872-874a-0cb7b21ce345)
 

Hacemos clic en continuar para que se instale.

![Captura de pantalla 2025-01-26 185753](https://github.com/user-attachments/assets/46a7967d-27ab-4628-a0b9-9259fcf12abb)

## Registro de usuarios

En esta sección nos aparecerá una ventana en el cual tendremos que crear una nueva contraseña para el usuario root con permisos administrativos y para el usuario admin para que gestione mediante la interfaz web.

## Proceso de instalación

Una vez configuradas y ubicadas todas las opciones necesarias, la instalación se iniciará automáticamente. El sistema se configurará según la información proporcionada, creará una copia de seguridad de todos los archivos necesarios y, al finalizar el proceso, se reiniciará para aplicar los cambios.


Después de reiniciarse, aparecerá una ventana donde debes ingresar el usuario root y la contraseña. Esto te proporcionará información detallada del sistema, incluida la dirección IP.

![image](https://github.com/user-attachments/assets/8cfacec3-d5be-4539-ae50-884497c12be1)

Acceso al servidor de Isabel

Abrimos nuestro navegador y accedemos a https://192.168.45 para entrar a la interfaz web de administración del sistema Issabel. A través de esta interfaz, podemos gestionar todas las funcionalidades del sistema. Ingresamos con el usuario admin y la contraseña que creamos previamente para acceder a toda la información del servidor Issabel.
 
## Configuración de extensión telefónica   

Accedemos en la configuración de PBX en el apartado de aplicaciones en extensiones y ponemos en enviar. 

## Añadir extensión

Agregamos el número de extensión de usuario que vamos a crear para facilitar la comunicación, lo cual es fundamental para identificar de manera única a cada usuario. Esto nos permite gestionar y contactar a cada persona de forma rápida y eficiente dentro del servidor. Por ejemplo, en este caso hemos añadimos al usuario Margarita con su extensión que es 7071 y así hacemos sucesivamente con los otros usurauios. 

![Captura de pantalla 2025-01-28 115506](https://github.com/user-attachments/assets/a8727a47-26da-4342-8c33-c949d36a8010)

## Visualización de los usuarios creados.

![Captura de pantalla 2025-01-28 121454](https://github.com/user-attachments/assets/a53a9fda-5b3e-4293-bcfb-d6915d38a5ba)

# Instalación de DNS

Como una guía telefónica, un sistema de nombres de dominio (DNS) hace de puente entre los humanos y los ordenadores al vincular los [nombres de dominio](https://www.hostinger.mx/tutoriales/que-es-un-dominio-web) con sus respectivas direcciones de Protocolo de Internet (IP).
Descargamos el paquete de bind, aunque también añadiremos el paquete bind-utils, para tener más utilidades mas intere4santes.(B & B, 2024b)

```
sudo yum install -y bind bind-utils
```
```
Arrancamos el sistema
```
```
sudo systemctl enable named
```
Configurar el firewall
El firewalld sabe estar activo, sin embargo es recomendable agregar una regla que permita el ingreso al servidor.

```
sudo firewall-cmd --permanent --zone=public --add-service=dns
```
```
sudo firewall-cmd --reload
```
## Configuración del servidor DNS Bind
Abrimos el archivo principal mediante  /etc/named.conf

```
sudo nano /etc/named.conf
```
En primer lugar permitiremos que el servicio escuche peticiones de red desde todas las interfaces disponibles, ya que por defecto sólo permite conexiones desde el adaptador loopback, es decir, desde la propia máquina local. Para ello buscaremos las directivas listen-on y listen-on-v6  ( )
```
#       listen-on port 53 { 127.0.0.1; };
#       listen-on-v6 port 53 { ::1; };
```

Cambiamos los valores de esta sección y ubicamos any para que todas las columnas de los clientes sean trasmitidas.

```
allow-query     { any; };
```

Después guardamos los cambios 

Para verificar que no haya errores en el sistemas ejecutamos el siguiente comando, el cual si se visualiza ninguna salida quiere decir que esta correcta la configuración.

```
sudo named-checkconf
```

Verificación del status
```
systemctl status named
```

Configuración del del protocolo de internet

Seleccionamos  la versión ipv4, ya que con esa sección vamos ha trabajar en su mayoría. 


## Instalación de FTP
Ubicamos la dirección ipv4, ya que trabajaremos principalmente con esta para nuestras configuraciones

```
sudo nano /etc/sysconfig/named
OPTIONS="-4"
```

Reiniciamos el DFS

```
sudo systemctl restart named
```

```
Configuración de los clientes de la red
```
Configuramos la red de manera estática o manual para los servidores actuales por la dirección ip del servidor DNS, permitiendo que CentOS 9 actúa también como cliente de su propio servicio.

```
sudo nano /etc/NetworkManager/conf.d/10-dns.conf
```
Y añadimos lo siguiente y guarda os los cambios.

```
[main]
dns=none
```

Mediante el siguiente podemos  incluir una nueva dirección ip para el servidor de CentOS, para un mejor rendimiento, un ejemplo podría ser utilizar  la red local que es 127.0.0.1 , como también dejar la misma, ya que eal cambiarle puede traer ciertos inconvenientes.

![Captura de pantalla 2025-01-29 011207](https://github.com/user-attachments/assets/a7004217-a117-4491-86bf-274c25294b6e)

Con el comando nslookup podemos visualizar la resolución de nombres de cualquier dispositivo de red.

![Captura de pantalla 2025-01-29 011300](https://github.com/user-attachments/assets/f0efd53c-c661-460a-9402-2a5556eb02bc)


CentOS 9 como servidor de nombres del dominio de la red local
Creamos un archivo de base de datos en formato texto (named.dominio.lan) en la ruta /var/named para asociarla aun dominio.

```
sudo nano /var/named/named.dominio.lan
```
Ponemos también su estructura y los datos que corresponden

![image](https://github.com/user-attachments/assets/fe29687d-cdcb-4005-99a4-12ce1badd0d1)

```
$TTL    1D
@       IN      SOA     ns.dominio.lan. root.dominio.lan. (
                            1       ; serial
                            604800  ; refresh
                            86400   ; retry
                            2419200 ; expiration
                            604800  ; TTL negative cache
    );
; Servidores de nombres
                        IN      NS      ns.dominio.lan.
; Registros
ns.dominio.lan.       IN      A       192.168.100.18
router.dominio.lan.   IN      A       192.168.1.1
nas.dominio.lan.      IN      A       192.168.1.2
centos9.dominio.lan.  IN      A       192.168.100.18

```

Con el comando named-checkzone comprobamos la sintaxis del archivo, en el cual indicamos el dominio y el nombre del archivo.

```
sudo named-checkzone dominio.lan /var/named/named.dominio.lan
zone dominio.lan/IN: loaded serial 1
OK
```

Ahora ya podemos incluir este archivo de zona en el archivo named.conf, así que lo editamos:

```
sudo nano /etc/named.conf
```
Ingresamos al final del archivo y ubicamos el dominio.

```
zone "dominio.lan" IN {
        type master;
        file "named.dominio.lan";
};

```

![image](https://github.com/user-attachments/assets/0cda1272-2058-4910-88f4-58f4ca5a5b39)

Guardamos los cambios y ingresamos en named-checkconf:
```
sudo named-checkconf
```
Reiniciamos 
```
sudo systemctl reload named
```
 Hacemos ping al dominio 
```
ping geniussolutions.net
```
![Captura de pantalla 2025-01-29 014825](https://github.com/user-attachments/assets/9da296f6-0363-4664-98b3-40638c156938)

Resolución inversa de nombres en CentOS 9

```
nslookup 192.168.100.18
```
** server can't find 18.100.168.192.in-addr.arpa: NXDOMAIN
Guardados los cambios comprobamos la sintaxis del nuevo archivo:

~$ sudo named-checkzone .18100.168.192 /var/named/named.18..100.168.192
zone 1.168.192/IN: loaded serial 1
OK

![Captura de pantalla 2025-01-29 020622](https://github.com/user-attachments/assets/c8c6d567-567e-4db5-8311-dab50df5af1b)

Ya podemos añadir esta zona de resolución inversa editando de nuevo el archivo named.conf:
```
~$ sudo nano /etc/named.conf
```
A continuación de la definición de zona directa que incluimos anteriormente, añadiremos la siguiente:

```
zone "1.168.192.in-addr.arpa" {
        type master;
        file "named.1.168.192";
};

```
![Captura de pantalla 2025-01-29 021459](https://github.com/user-attachments/assets/b43edc61-b0d5-4379-bfc9-356346518e6b)

Guardamos los cambios y comprobamos la configuración:

```
~$ sudo named-checkconf
```
Recargamos la configuración del servicio named:

```
~$ sudo systemctl reload named
```

Instalación de FTP
Descargamos el paquete de ftp con el siguiente comando:

```
sudo dnf install vsftp
```
Arrancamos el sistema para que se inicie
```
sudo systemctl enable vsftpd
```
Inicamos el sevicio 
```
sudo systemctl start vsftpd
```
configuramos y editamos el archivo segun nustras nesecidades
```
sudo nano /etc/vsftpd/vsftpd.conf
```
Una vez finalizado reicnicamos el sitema
```
sudo systemctl restart vsftpd
```
El comando añade de forma permanente el servicio FTP a la zona pública de firewalld, facilitando el acceso al servidor FTP.
```
sudo firewall-cmd --zone=public --add-service=ftp --permanent
```
```
sudo firewall-cmd --reload
```
Inatalsmos el repositario de EPEL
```
sudo yum install epel-release
```
Inatsalmos un cliente FTP a trves de FiliZilla para conectarnos a FTP
```
sudo yum install filezilla
``` 
![Captura de pantalla 2025-01-18 183718](https://github.com/user-attachments/assets/79718932-5e94-488e-afb0-3125bd85167a)

Iniciamos la aplicación FileZilla
```
filelzilla
```

![Captura de pantalla 2025-01-18 183749](https://github.com/user-attachments/assets/12b306f5-7540-408d-a813-79f8763b50a2)

Abrimos la aplicación la de filezilla y accedemos con nuestro datos: direccion ip usuario y contraseña para enviar mensajes.

![image](https://github.com/user-attachments/assets/c3edec31-413d-4db8-b110-2f38f29479d4)

Creamos un archivo para la verificación de compartir archivos.

![image](https://github.com/user-attachments/assets/687ebd0a-7e8c-4c36-9a21-8ad90c82ebf9)

Como se observa lo creamos en Documentos por ende en FileZilla ubicamos la misma y lo enviaremos a nuestro cliente en Windows.

![image](https://github.com/user-attachments/assets/a950ab4e-14a5-4858-a841-d03fe240c8bc)

![image](https://github.com/user-attachments/assets/7f089a24-f7ed-4d2c-9071-938dcfcc4f5b)

Y se puede realizar desde el cliente hasta nuestro servidor, intentaremos hacerlo con el mismo archivo, pero modificado.

![image](https://github.com/user-attachments/assets/bce26afe-3262-4092-8aff-55c6f014af24)

![image](https://github.com/user-attachments/assets/d8837fc5-7f09-467b-bd38-ef2db501763e)

# Conclusióm

A través de la instalación de estos servidores, hemos tenido la oportunidad de familiarizarnos con herramientas fundamentales que pueden ser implementadas en un futuro, especialmente en la tecnología ya que está en constante evolución. Esta Este aprendizaje se convierte en una herramienta valiosa que podemos aprovecharlo para potenciar la comunicación y generar estrategias.
Además la experiencia aprendida nos puede abrir mas puertas en el ámbito laboral, por el hecho tener habilidades conocimientos  nos hace competitivos para las empresas.

# Recomendaciones 
* Disponer de un tamaño de memoria de 32 GB y de 64 GB para instalar estos servidores y que permitan un mejor rendimiento.
* Estar conectada mediante el cable de ethernet es esencial para el correcto funcionamiento de estos  servidores.
* Actualizar los sistemas operativos para mejorar la eficiencia del sistema. 
* Generar contraseñas fáciles de recordar y evitar problemas de acceso.

# Referencias

[1]FuckTutospc. (2024, 20 julio). CONFIGURACION DEL SERVICIO CORREO DE POSTFIX EN CENTOS 9 [Vídeo]. YouTube. https://www.youtube.com/watch?v=bJ4t9PZewsA

[2] Fernández, Y. (2023, 2 junio). Plex, qué es y cómo funciona. Xataka. https://www.xataka.com/basics/plex-que-es-y-como-funciona

[3] Orovengua, J. (s. f.). Cómo configurar un servidor de correo con Postfix y Dovecot para diferentes necesidades - LinuxParty.

[4] https://www.linuxparty.es/29-internet/9093-como-configurar-un-servidor-de-correo-con-postfix-y-dovecot-para-diferentes-necesidades.html

[5]Cómo configurar un servidor de correo electrónico Postfix con Dovecot. (s. f.). https://es.linux-console.net/?p=5648

[6] Cómo configurar un servidor de correo con Postfix y Dovecot para diferentes requerimientos. (s. f.-b). https://es.linux-console.net/?

[7] mp=9428#google_vignette

[8] DANILO YEPES CARDONA. (2025, 8 enero). Configuración de una central telefónica PBX  con ISSABEL [Vídeo]. YouTube. 

[9] https://www.youtube.com/watch?v=HgdFy_ed6yY B, G., & B, G. (2024b, septiembre 11). ¿Qué es DNS y cómo funciona? Tutoriales Hostinger. https://www.hostinger.mx/tutoriales/que-es-dns

[10] https://comoinstalar.me/como-instalar-el-servidor-dns-bind-en-centos-9/

[11]https://www.adslzone.net/como-se-hace/plataformas-tv/instalar-configurar-plex/

[12]Issabel Project – Unified Communications and more. . . (2024, 26 abril). Issabel.org. https://www.issabel.org/

[13] Ip, M. (2024, 21 junio). ▷ Issabel: Qué es, cómo funciona y Ventajas - Mas IP. Más IP. https://www.masip.es/blog/que-es-issabel/
