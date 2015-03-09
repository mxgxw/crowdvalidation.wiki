## Video Tutorial
[![Video tutorial](http://img.youtube.com/vi/3kbDVurujuM/0.jpg)](http://www.youtube.com/watch?v=3kbDVurujuM) 

## Instalación
Los siguiente pasos describen como instalar el sistema en cualquier sistema operativo, MAC, Windows y Linux, utilizando para ello [Vagrant](https://www.vagrantup.com/) y [Virtualbox](https://www.virtualbox.org/) de esta forma no sera necesario que instales nada más que lo básico, sin tener que montar servidor web o de BD en tu computadora ya que Vagrant lo hará por ti.

### Paso 1: Instalación de programas
Instalar Vagrant, se puede descargar del siguiente sitio:
http://www.vagrantup.com/downloads.html

Instalar Virtualbox:
https://www.virtualbox.org/wiki/Downloads

### Paso 2: Montar la box de vagrant
Hay que tener instalado git y clonar el siguiente repositorio que contendrá las instrucciones para crear una maquina virtual en Virtualbox instalado todos los recursos necesarios con ayuda de vagrant.
El comando es el siguiente:
```bash
git clone https://github.com/FriendsOfCake/vagrant-chef contemos
```
Esto creara una carpeta llamada contemos, entramos desde linea de comandos al directorio `contemos` y con el siguiente comando se creara la maquina virtual e instalara todo lo necesario dentro de la maquina virtual:
```bash
vagrant up
```
### Descargar CakePHP
Descarga la ultima versión de CakePHP 2.x la puedes encontrar en el siguiente enlace:
https://github.com/cakephp/cakephp/tags

Descomprimir CakePHP, esto creara un directorio llamado como la versión cakephp-2.x.x cambia el nombre a app dentro del mismo directorio donde esta vagrant (contemos).

### Trabajando con el repositorio
Hay que crear un fork para que puedas commitear tus cambios y luego hacer pull request.
Clona tu fork.
Entra a tu fork y cambiare de branch a `contemos2015`.

Elimina el directorio dentro de CakePHP llamado `app` y mueve el directorio `app` que esta dentro tu fork a CakePHP ósea al folder app quedado `app/app`.

Mueve el directorio .git dentro de CakePHP ósea dentro de `app`.

Para ver cambios de los archivos solo de app editar el siguiente archivo `.git/info/exclude` y agregarle esto:
```
app/Console/cake.bat
.htaccess
.travis.yml
CONTRIBUTING.md
README.md
app/webroot/src/
build.properties
build.xml
composer.json
index.php
lib/
```

### Editando nginx dentro de vagrant
Para entrar dentro de vagrant se hace utilizando el siguiente comando
```bash
vagrant ssh
```
Puedes editar el fichero con nano o tu editor favorito:
```bash
sudo nano /etc/nginx/sites-available/default
```
y agrega a root un `app` mas ósea quedaría así `root /vagrant/app/app/webroot;` guarda y reinicia nginx `sudo service nginx restart`

### Errores
Hay que crear los siguientes directorios que son necesarios para CakePHP:
* /vagrant/app/app/tmp/cache
* /vagrant/app/app/tmp/cache/persistent
* /vagrant/app/app/tmp/cache/models

```bash
mkdir -p /vagrant/app/app/tmp/cache/persistent
mkdir -p /vagrant/app/app/tmp/cache/models
```