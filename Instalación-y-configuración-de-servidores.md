### Elaborado por:
* Fernado Chitacapa
* Margarita Fajardo
* Diana Nieves
* Jorge Toapanta
* Danny Sigcho

# Resumen
*  Este escrito ofrece una guía datalla sobre la instalación y configuración de servidores en nuestro maquinas virtuales de CentOS y Ubuntu,en el cual se encuentran los servidores de correos electrónicos (Posfix y Dovecot), Issabela, Plex, incluyendo otras diversas herramientas necesarias. A continuación, se presentan los pasos para la instalación cada uno de estos componentes.
# Introducción
* En la actualidad con la innovación de la tecnología podemos encontrar servidores más accesibles y eficientes, los cuales facilitan la comunicación y el acceso a la información digital Entre ellas se encuentran servidores de correo electrónico (Posfix y Dovecot), Isabela, Plex, cada uno desempeña un papel  importante en la era moderna, garantizando el almacenamiento y la gestión de datos, favoreciendo a las empresas como también a  los usuarios.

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
* Son herramienta fundamentales en todos los ámbitos, ya que permite el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrante entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), este se encarga de gestionar el correo saliente y enviarlo al servidor de destino.

* Instalación de paquetes necesarios 

```sh
sudo yum -y install postfix
```
![Captura de pantalla 2025-01-19 202524](https://github.com/user-attachments/assets/dc391587-cb30-470c-8da2-11d309b5f6de)

```sh
sudo yum -y install dovecot
```
![Captura de pantalla 2025-01-19 202600](https://github.com/user-attachments/assets/2f39194a-a2c7-47d4-8d06-5d18cd803b16)
316fc705e18)

```sh
sudo yum -y install s-nail
```
![Captura de pantalla 2025-01-19 203100](https://github.com/user-attachments/assets/66d9f3d0-c904-4665-ad33-75d03c747049)

* Para verificar que los paquetes se hayan instalado correctamente y ver la ruta de instalación ponemos el siguiente comando 
 
```sh
whitch potfix
```
![image](https://github.com/user-attachments/assets/c1b0cd30-85d0-46b9-b566-0ec25b27f14e)

```sh
whitch dovecot
```
![image](https://github.com/user-attachments/assets/c0485327-a6c6-45a6-bdcb-0b143cd0daa1)


* Cabe mencionar que editar y modificar los archivos y configuraciones, requiere ciertos permisos del sistema, por ello es recomendable ingresar con el superusuario para no tener inconvenientes.

```sh
su -
```
![Captura de pantalla 2025-01-19 204442](https://github.com/user-attachments/assets/279c8d23-5160-4b95-ae52-0186eeea59c9)

* Una vez dentro del superusuario, entramos al paquete que descargamos de postfix

```sh
cd /etc/potfix
```

![Captura de pantalla 2025-01-19 204638](https://github.com/user-attachments/assets/07c0869b-00de-4f46-aa1c-f747d779d3bf)

## Copia de seguridad
* Creamos una copia de seguridad del archivo main.cf y al nuevo lo denominamos main.cf.orig, esto es fundamental ya que en caso de que tengamos algun fallo en el sistema, podemos recuperar la información con la copia de seguridad.
```sh
cp main.cf main.cf.orig
```

![Captura de pantalla 2025-01-19 204620](https://github.com/user-attachments/assets/878d8012-ca3f-43a6-a32f-93b97b8cf14e)

## Configuración mediante Vim 

* Para configurar y editar el archivo principal de postfix usamos el comando vim, mediante este comando:

```sh
vim main.cf
```
![Captura de pantalla 2025-01-19 213225](https://github.com/user-attachments/assets/3cabe6e4-4581-47b6-b377-f997bc28b61a)

* Una vez dentro vamos ha descomentar y editar las líneas:95, 102, 138, 283, 593 , y al final del escrito, al hacerlo permie que la líneas se ejecuten y cumplan su función

**Nombre del hostname**

```sh
myhostname = dnieves 
 ```
![Captura de pantalla 2025-01-19 204946](https://github.com/user-attachments/assets/61d82fed-83dc-4d60-bafe-562e9ce25d16)

**Nombre del dominio**

```sh
mydomain = centos.org
```
![image](https://github.com/user-attachments/assets/725d9ba9-7f60-4d2e-8014-e9992c6eb1ad)

**Protocolo de internet**

```sh
inet_protocols = ipv4
```
![Captura de pantalla 2025-01-19 205843](https://github.com/user-attachments/assets/c7f60764-4965-44c7-913c-13e6e6fe1b13)

**Dirección IP** 
 
```sh
mynetworks = 192.168.100.18/24
```
![Captura de pantalla 2025-01-19 210802](https://github.com/user-attachments/assets/8d998fd1-d757-480c-ba97-94a66cd3cc9d)

**Banner**

```sh
smtpd_banner = $myhostname ESMTP
```
![Captura de pantalla 2025-01-19 211408](https://github.com/user-attachments/assets/97ea2fe2-3cec-409e-bf9d-9ea917e77cc6)

**Edición de líneas al final y ponemos :wq para que se guarden los cambios**

![Captura de pantalla 2025-01-19 213208](https://github.com/user-attachments/assets/60fb85dd-846d-40e0-b074-da599e159cb6)

* Cambiar la red interna es necesario cuando utilizamos postfix y dovecot ya que garantiza que la función sea más rápida y eficiente
```sh
nmtui
```
![image](https://github.com/user-attachments/assets/3b63de76-8faa-4513-8d11-22541a186c8d)

* Para verificar que la dirección se haya cambiado correctamente ingresamos en la configuración de nuestra máquina virtual en este caso CentOS STREAM 9

![Captura de pantalla 2025-01-19 221255](https://github.com/user-attachments/assets/56296aa5-4e95-4f3a-829f-84441f127a4b)

* Configuración del DHCPD

```sh
sudo nano /etc/dhcp/dhcpd.conf
```
![Captura de pantalla 2025-01-22 215951](https://github.com/user-attachments/assets/f70c41b0-dd7a-4e82-86a3-d14099a40678)

* Verificación de se haya ejecutado el DHCPD

```sh
sudo dhcpd -d -cf /etc/dhcp/dhcpd.conf
```
![image](https://github.com/user-attachments/assets/38e6b258-6159-4b1f-8599-1333744d2871)

* Verificación del estado de dhcpd
```sh
sudo systemctl status dhcpd
```
![Captura de pantalla 2025-01-22 221925](https://github.com/user-attachments/assets/23f460c6-6a84-41d1-9a24-03d5c6a742c1)

* Configuración del firewall de nuestro sistema
```sh
firewall-cmd --add-service=smtp
```
![Captura de pantalla 2025-01-22 231422](https://github.com/user-attachments/assets/6384b3f2-ae6b-4142-93a0-c5749de26972)
* Para ingresar a la configuración del sevidor dovecot ingresamos el siguiente comando:
```sh
cd /etc/dovecot
```
![Captura de pantalla 2025-01-22 231422](https://github.com/user-attachments/assets/1bead8f8-ee29-48af-aa01-26c594475484)

* Una vez dentro de dovecod ingresamos al siguiente comando para modificar sus archivos.
```sh
cd conf.d
```
![Captura de pantalla 2025-01-22 231443](https://github.com/user-attachments/assets/73bbabe7-9f08-4714-be51-8a70e66eea55)

```sh
vim 10-auth.conf
```
![Captura de pantalla 2025-01-22 234404](https://github.com/user-attachments/assets/50dd2dfb-3066-415a-add0-2d69bcc54213)

* Configuración del firewalld
```sh
firewall-cmd --add-service={pop3,imap}
```
```
firewall-cmd --runtime-to-permanent
```

* Ingresamos con el usuario con el superusuario y ingresamos en etc y mediante mkdir creamos los usuarios con sus respectivas contraseñas

```
cd /etc
```
```
mkdir nombre de usuario
```
```
passwd nombre de usuario
```

* Mostrar usuarios creados

![image](https://github.com/user-attachments/assets/4382b7eb-e58a-498c-90c7-e48ced8a7a85)


## Instalación plex

* Agregar el repositorio de Plex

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
* Instalar Plex Media Server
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
* Finalmente, puedes acceder a la interfaz web de Plex desde tu 
navegador:
```
 http://<192.168.100.254:32400/web
```

![Captura de pantalla 2025-01-25 071721](https://github.com/user-attachments/assets/e1915b19-279b-45c9-b9cc-4f4c4057f05b)
 
# Conclusión
 * A través de la instalación de estos servidores, hemos tenido la oportunidad de  familiarizarnos con herramientas fundamentales que pueden ser implementadas en un futuro, especialmente en la tecnología ya que está en constante evolución. Esta Este aprendizaje se convierte en una herramienta valiosa que podemos aprovecharlo para potenciar la comunicación y generar estrategias. 

# Recomendaciones 
* Disponer de un tamaño de memoria de 32 GB y de 64 GB Para instalar estos servidores y que permitan un mejor rendimiento.
* Tener una dirección IP, es esencial para comunicarnos con otros dispositivos o plataformas.


