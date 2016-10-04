0) OPCION RAPIDA PARA LINUX: Correr el script setupEnv.sh, si este metodo no le funciona siga el resto de las instrucciones

1) Clonar el repositorio

2) Instalar las siguientes dependencias:

     sudo apt-get install libsasl2-dev python-dev libldap2-dev libssl-dev ldap-utils

     pip install python-ldap

     pip install Pillow

     pip install reportlab (Algunas distribuciones de ubuntu lo traen por defecto)

     pip install wheel

     sudo apt-get -y install mysql-client-5.6 mysql-client-core-5.6 mysql-common-5.6 mysql-server-5.6 mysql-server-core-5.6

3) Corremos el script cleanDb.sh para limpiar las bases de datos auth de web2py, o borramos el contenido de las carpetas databases dentro del directorio de SPE y de Empresas

4) Activamos un servidor local de MySQL

     Nota: El servidor deberá estar configurado para correr en el puerto 3306 y con clave y usuario root:root, al instalarlo por consola deberia estar siempre activo, pero se puede activar haciendo uso de la siguiente instruccion: 

    sudo service mysql start

    sudo service mysql stop (para detenerlo)

5) Ejecutamos en nuestro terminal las siguientes instrucciones

     mysql -uroot -proot <<MYSQL_SCRIPT
     CREATE DATABASE SPE;
     GRANT ALL PRIVILEGES ON SPE.* TO 'speclient'@'localhost' IDENTIFIED BY 'spe2016';
     FLUSH PRIVILEGES;
     MYSQL_SCRIPT

6) Ejecutamos el comando python web2py.py en nuestra consola
