### Elaborado por:
* Fernado Chitacapa
* Margarita Fajardo
* Diana Nieves
* Jorge Toapanta
* Danny Sigcho

# Resumen
*  Este escrito ofrece una guía datalla sobre la instalación y configuración de servidores en nuestro maquinas virtuales de CentOS y Ubuntu,en el cual se encuentran los servidores de corrreos electrónicos (Posfix y Dovecot), Isabela, Plex, VoIp, incluyendo otras diversas herramientas necesarias. A contunuacion, se presentan los pasos para la instalación cada uno de estos componentes.
# Introducción
* En la actualidad con la innovación de la tecnología podemos encontrar servidores más accesibles y eficientes, los cuales facilitan la comunicación y el acceso a la información digital Entre ellas se encuentran servidores de correo electrónico (Posfix y Dovecot), VoIp, Isabela, Plex, cada uno desempeña un papel  importante en la era moderna, garantizando el almacenamiento y la gestión de datos, favoreciendo a las empresas como tambien a  los usuarios.

# Objetivos
## Objetivo General
* Documentación relacionado a la ejecución y modificación de estos servidores.
* Presentacion de evidencia sobre el correcto funcionamiento de los servidores instalados
## Objetivos Específicos
* Detalle sobre 
*
# Desarrollo:
## Instalación de servidores 
### Posfix y Dovecot 
* Son herramienta fundamentales en todos los ámbitos, ya que permite el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrante entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), sste se encarga de gestionar el correo saliente y enviarlo al servidor de destino.
* Primero actualizamos nuestra maquina vritual para obtenerlas versiones mas recientes
```sh
sudo yum update
```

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

* Para verificar que los paquetes se hayan instalado correctamente y ver la ruta de instalción ponemos el siguiente comando 
 
```sh
whitch potfix
```
![image](https://github.com/user-attachments/assets/c1b0cd30-85d0-46b9-b566-0ec25b27f14e)
