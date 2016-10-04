1) Clonar el repositorio

2) Instalar las siguientes dependencias:

     sudo apt-get install libsasl2-dev python-dev libldap2-dev libssl-dev ldap-utils

     pip install python-ldap

     pip install Pillow

     pip install reportlab (Algunas distribuciones de ubuntu lo traen por defecto)

     pip install wheel

3) Corremos el script cleanDb.sh para limpiar las bases de datos auth de web2py, o borramos el contenido de las carpetas databases dentro del directorio de SPE y de Empresas

4) Activamos un servidor local de MySQL

     Nota: El servidor deberá estar configurado para correr en el puerto 3306 y con clave y usuario root:root

5) Ejecutamos los scripts de SQL ubicados en la carpeta data-bases en el directorio raiz del repositorio

     SPE-DataBases.sql: para construir la base de datos

     usuarioSPE.sql: crea el usuario de MySQL para usar la aplicacion

     basededatos_ejemplo.sql: para agregar datos necesarios para rellenar los formularios

6) Ejecutamos el comando python web2py.py en nuestra consola
