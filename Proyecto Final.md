# Proyecto de Sistemas Operativos

## **1. Instalación del sistema operativo**

**a).** Debemos descargar e instalar Oracle VirtualBox

**b).** Descargar el iso de ubuntu desde el sisito oficial

**c).** Entrar a virtualbox, abrir el iso y configurar las espificicaciones que queremos para la maquina.

**d).** Al iniciar la maquina virtual se nos abrirá ubuntu para su instalación y debemos seguir el paso a paso hasta tenerlo ya todo instalado con nuestras preferencias (Idioma, disposicion de teclado, Tipo de instalacion, particionado de discos, zona horaria, usuario, contraseña, etc).

## **2.  Implementación de Servidor Web**

Instalar y configurar **Apache**

**a).** En la consola usar el comando "sudo apt update && sudo apt upgrade -y" para actualizar paquetes
![FotoUbuntu](1.jpg)

**b).** sudo apt install apache2 -y para instalar apache
![Foto](2.jpg)

**c).** creamos los directorios para los sitios web.
![Foto](3.jpg)


**d).** Creamos los archivos HTML y configuramos Virtual Hosts.
![Foto](4.jpg)

![Foto](5.jpg)
**e).** Habilitar los sitios y luego reiniciar
![Foto](6.jpg)

**f).** Editar /etc/hosts para resolver dominios
![Foto](7.jpg)


## **3.  Base de datos MySQL**

**a).** Instalar MySQL
![Foto](8.jpg)


**b).** Acceder a MySQL
![Foto](9.jpg)


**c).** Crear base de datos "Proyecto" y sus tablas, ademas añadi un insert de mis dos nomnbres en la tabla usuarios
![Foto](10.jpg)

## **4.  Hacer backup con script**

**a).** Cear backup.sh
![Foto](11.jpg)


**b).** Darle permisos
![Foto](12.jpg)

## **5.  Automatizacion con Cron**

**a).** editar con cron usando contab -e

**b).** Hacer uno con 12 horas por ejemplo
![Foto](13.jpg)


## **6.  Monitoreo de recursos**

**a).** Crear monitor.sh
![Foto](14.jpg)

**b).** darle permisos
![Foto](15.jpg)

## **7.  Control de Versiones con Git**

**a).** Usar git init
git add .
git commit -m "Proyecto final"
git remote add origin <URL>
git push origin main

![Foto](16.jpg)