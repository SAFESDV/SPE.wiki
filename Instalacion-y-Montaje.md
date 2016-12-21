0) OPCION RAPIDA PARA LINUX: Correr el script setupEnv.sh, si este metodo no le funciona siga el resto de las instrucciones

1) Clonar el repositorio

2) Instalar ambiente virtual (PROXIMAMENTE)

3) Instalar las siguientes dependencias:

     sudo apt-get install libsasl2-dev python-dev libldap2-dev libssl-dev ldap-utils virtualenv

     pip install -r requirements.txt

     sudo apt-get -y install mysql-client-5.6 mysql-client-core-5.6 mysql-common-5.6 mysql-server-5.6 mysql-server-core-5.6

4) Corremos el script cleanDb.sh para limpiar las bases de datos auth de web2py, o borramos el contenido de las carpetas databases dentro del directorio de SPE y de Empresas

5) Activamos un servidor local de MySQL

     Nota: El servidor deberá estar configurado para correr en el puerto 3306 y con clave y usuario root:root, al instalarlo por consola deberia estar siempre activo, pero se puede activar haciendo uso de la siguiente instruccion: 

    sudo service mysql start

    sudo service mysql stop (para detenerlo)

6) Ejecutamos en nuestro terminal las siguientes instrucciones

     mysql -uroot -proot <<MYSQL_SCRIPT
     CREATE DATABASE SPE;
     GRANT ALL PRIVILEGES ON SPE.* TO 'speclient'@'localhost' IDENTIFIED BY 'spe2016';
     FLUSH PRIVILEGES;
     MYSQL_SCRIPT

7) Ejecutamos el comando python web2py.py en nuestra consola
