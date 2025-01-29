### Elaborado por:
* Fernado Chitacapa
* Margarita Fajardo
* Diana Nieves
* Jorge Toapanta
* Danny Sigcho

# Resumen
Este escrito ofrece una guía datalla sobre la instalación y configuración de servidores en nuestro maquinas virtuales de CentOS y Ubuntu,en el cual se encuentran los servidores de correos electrónicos (Posfix y Dovecot), Issabela, Plex, incluyendo otras diversas herramientas necesarias. A continuación, se presentan los pasos para la instalación cada uno de estos componentes.

# Introducción

En la actualidad con la innovación de la tecnología podemos encontrar servidores más accesibles y eficientes, los cuales facilitan la comunicación y el acceso a la información digital Entre ellas se encuentran servidores de correo electrónico (Posfix y Dovecot), Isabela, Plex, cada uno desempeña un papel  importante en la era moderna, garantizando el almacenamiento y la gestión de datos, favoreciendo a las empresas como también a  los usuarios.

# Objetivos
## Objetivo General
* Documentación relacionado a la ejecución y modificación de estos servidores.
* Configurar el puerto de cada uno de esto servidores para la correcta conexión.
## Objetivos Específicos
* Modificación de archivos de los servidores para el correcto funcionamiento y envío de mensajes
* Pruebas de accesibilidad para verificar el envió de mensajes.
# Desarrollo:
## Instalación de servidores 
### Posfix y Dovecot
 
Son herramienta fundamentales en todos los ámbitos, ya que permite el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrante entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), este se encarga de gestionar el correo saliente y enviarlo al servidor de destino.

* Instalación de paquetes necesarios 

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

Para configurar y editar el archivo principal de postfix usamos el comando vim, mediante este comando:

```sh
nano main.cf
```

Una vez dentro vamos ha descomentar, editar las líneas de códifo necesarias.Al final del proceso esto permitira que las líneas se ejecuten y cumplan su función.

* Línea 95, agregamos el nombre del hostname de nuestro servidor.

```sh
myhostname = dnieves 
 ```
* Línea 102, añadimos el nombre de dominio.

```sh
mydomain = centos.org
```
* Línea 118, borramos el #

```sh
myorigin = $mydomain
```
Línea 132 descomentamos el #

```sh
inet_interfaces = all
```

Línea 135 comentamos con un #
```sh
#inet_interfaces = localhost
```
* Línea 138, agregamos la versión del Protocolo de Internet para identificar los dispositivos de red.

```sh
inet_protocols = ipv4
```

* Línea 135 comentamos con un #
```sh
#inet_interfaces = all
```
* Línea 183, ponemos el #

```sh
mydestination
```
* Línea 183 borramos el #
```sh
mydestination = $myhostname, localhost.$mydomain, localhost
```

Línea 283, dirección de red
 
```sh
mynetworks = 192.168.100.0/24
```
Línea 438, borramos el #

```sh
home_mailbox = Maildir/
```
Línea 593 añadimos la siguiente línea.

```sh
smtpd_banner = $myhostname ESMTP
```
* Edición de líneas al final,y ponemos :wq para que se guarden los cambios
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

* Cambiar la red interna es necesario cuando utilizamos postfix y dovecot ya que garantiza que la función sea más rápida y eficiente.
```sh
nmtui
```
![Captura de pantalla 2025-01-25 060435](https://github.com/user-attachments/assets/8d5b9b5d-9611-4370-b767-b72c49b6c531)

* Para verificar que la dirección IP se haya cambiado correctamente, ingresamos en la configuración de nuestra máquina virtual en este caso, CentOS STREAM 9

![Captura de pantalla 2025-01-19 221255](https://github.com/user-attachments/assets/56296aa5-4e95-4f3a-829f-84441f127a4b)

Configuración del archivo dhcp

Esta seccion es importante , ya que configura archivos que tienen fallos en el sistema asegurando de que los dispositivos conectados a la red y tengan un mejor rendimiento.

```
sudo dhcpd -d -cf /etc/dhcp/dhcpd.conf
```


![Captura de pantalla 2025-01-22 221016](https://github.com/user-attachments/assets/49510239-9e57-4290-9c59-152a836a75a7)


Verificación del estatus de dependencias 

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

Habilitar y arrancar Postfix

```
systemctl enable --now postfix
```

Configuración del firewall:
```
firewall-cmd --add-service=smtp
```
```
firewall-cmd --runtime-to-permanent
```
```
firewall-cmd --list-all
```

Reiniciar Postfix
```
systemctl restart postfix
```

Ingresamos a la carpeta carpeta de configuración de Dovecot

```
cd /etc/dovecot
```

Editatamos el archivo dovecot con el comando vim

```
vim dovecot.conf
```
Procedemos a descomentar en la línea 30 y eliminamos los ::

```
listen = *
```
Presionamos :wq para guardar y salir

Desopues nos ubiacmos en el archivo de configuración princial de dovecot y editamos el archivo con vim 

```
cd conf.d
```

```
vim 10-auth.conf
```
Lina 10 descomentamos el #
```
disable_plaintext_auth = yes
```
linea 100, borramos numeral y agregamos login al final

```
auth_mechanisms = plain login
```
Ingresamos al archivo vim 10-mail.conf y lo modificamos.

```
vim 10-mail.conf
```
línea 30 descomentamos el # y añadimos maildir:~/Maildir

```
mail_location = maildir:~/Maildir
```

Porosegimos con el suguiente comando 
```
vim 10-master.conf
```
Descomentamos las linea 107 - 109  y agregar debajo del mode = 0666 lo siguiente:
```
user = postfix
```

```
group = postfix
```

POrteriromente entramos en el siguiente comando:
```
vim 10-ssl.conf
```
en la linea 8 agreganmos yes   

```
ssl = yes
```
Activamos los servicios de POP y IMAP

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
# Verificar el estado de Postfix

```
systemctl status postfix
```

## Configuración de la variable en el entorno mail

Cambiamos la ubicación de nuestra carpeta ingresando a /etc

```
cd /etc
```
Creamos un archivo llamado profile.c, creamos dentro de /etc.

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

* Mostrar usuarios creados

![image](https://github.com/user-attachments/assets/4382b7eb-e58a-498c-90c7-e48ced8a7a85)

## Envio de mensajes 

Para enviar los paquetes ingresamos a un usuario creado.

```
su Diana
```
Después añadimos el nombre del usuario, al cual queremos enviar el mensaje junto con el dominio, utilizando el comando mail.

```
mail Fernando@centos9.org
```
![image](https://github.com/user-attachments/assets/ae8c1ed0-6735-4f1a-a2b3-d5443123a4df)

Metiente al siguiente comando podremos ver el mensaje que se ha enviado de un usuario a otro usuario.

```
cat dead.letter
```
![image](https://github.com/user-attachments/assets/ca929253-2c17-460f-8a96-136c164f8e93)



## Instalación plex

* Añadimos el repositorio de Plex a nuestro sistema.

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
* Instalar Plex Media Server usando yum:
```
sudo yum install plexmediaserver -y
```
* Habilitar e iniciar el servicio de Plex
```
sudo systemctl enable plexmediaserver
```
* Iniciar el servicio
```
sudo systemctl start plexmediaserver
```
* Verificar el estado del servicio
```
sudo systemctl status plexmediaserver
```
Configurar el firewall 
**Si tienes un firewall habilitado, necesitas abrir el puerto que utiliza Plex ****(por defecto, el puerto 32400).**
**Abrir el puerto de Plex**
```
sudo firewall-cmd --zone=public --add-port=32400/tcp –permanent
```
* Recargar el firewall:
```
sudo firewall-cmd --reload
```
* Acceder a la interfaz web de Plex

* Abrimos nuestro navegador y ingresamos la siguiente dirección para ingresar a Plex

```
 http://<192.168.100.254:32400/web
```

![Captura de pantalla 2025-01-25 071721](https://github.com/user-attachments/assets/e1915b19-279b-45c9-b9cc-4f4c4057f05b)
 
#Instalación del servidor Issabel en VirtualBox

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


Después de reiniciarse, aparecerá una ventana donde debes ingresar el usuario `root` y la contraseña. Esto te proporcionará información detallada del sistema, incluida la dirección IP.

![image](https://github.com/user-attachments/assets/8cfacec3-d5be-4539-ae50-884497c12be1)

Acceso al servidor de Isabel

Abrimos nuestro navegador y accedemos a https://192.168.45 para entrar a la interfaz web de administración del sistema Issabel. A través de esta interfaz, podemos gestionar todas las funcionalidades del sistema. Ingresamos con el usuario admin y la contraseña que creamos previamente para acceder a toda la información del servidor Issabel.
 
## Configuración de extensión telefónica   

Accedemos en la configuración de PBX en el apartado de aplicaciones en extensiones y ponemos en enviar. 

## Añadir extensión

Agregamos el número de extensión de usuario que vamos a crear para facilitar la comunicación, lo cual es fundamnetla para identificar de manera única a cada usuario. Esto nos permite gestionar y contactar a cada persona de forma rápida y eficiente dentro del servidor.Por ejemplo, en este casohemmos añadimo al usuario Margarita con su extension que es 7071 y asi hacemos sucesivamente con los otros usurauios. 
![Captura de pantalla 2025-01-28 115506](https://github.com/user-attachments/assets/a8727a47-26da-4342-8c33-c949d36a8010)

## Visualización de los usuarios creados.

![Captura de pantalla 2025-01-28 121454](https://github.com/user-attachments/assets/a53a9fda-5b3e-4293-bcfb-d6915d38a5ba)

Instalación de FTP



# Conclusióm

A través de la instalación de estos servidores, hemos tenido la oportunidad de familiarizarnos con herramientas fundamentales que pueden ser implementadas en un futuro, especialmente en la tecnología ya que está en constante evolución. Esta Este aprendizaje se convierte en una herramienta valiosa que podemos aprovecharlo para potenciar la comunicación y generar estrategias.
Además la experiencia aprendida nos puede abrir mas puertas en el ámbito laboral, por el hecho tener habilidades conocimientos  nos hace competitivos para las empresas.

# Recomendaciones 
* Disponer de un tamaño de memoria de 32 GB y de 64 GB Para instalar estos servidores y que permitan un mejor rendimiento.
* Tener una dirección IP, es esencial para comunicarnos con otros dispositivos o plataformas.


