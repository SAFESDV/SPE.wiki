1) Descargar Bitnami Wildfly https://bitnami.com/stack/wildfly

2) Descargar MySQL Workbench http://dev.mysql.com/downloads/workbench/

3) Instalar Bitnamy Wildfy. Esto instalara el MySQL Server 5.6 de manera que 
   podemos usarlo con una interfaz grafica.
   
        3.1) IMPORTANTE: Bitnami pedirá una contraseña para mysql usar: root.
        cuando pida la configuracion del numero de puerto, dejar el puerto por
        defecto (3306).

        3.2) Colocar en el resto de las configuraciones como contraseña o usuario: root

        3.3) Finalizar de manera normal la instalación. Se abrirá luego una ventana
        dando la bienvenida. Ir a la pestaña "manage servers". Verificar que el 
        servidor MySQL Server esté en estado "running". Se pueden detener los otros dos
        si se quiere.
        
5) Instalar MySQL Workbench y correrlo.

6) Abrir MySQL Workbench. 

       6.1) En la ventana del programa en el area de "MySQL Connections" aparecera 
       un recuadro "Local instance 3306". Hacer click, colocar contraseña (root).

       6.2) Ir al menu de Workbench "File/Run SQL Script". Buscar el script de la base de datos.

7) Ya deberia estar la base de datos cargada y lista. Actualizar el repositorio y correr
  Web2py. Deberia abrir la aplicacion SPE de manera normal, para probar la base de datos, 
  ir al area de empresas y registrar una empresa cualquiera.

8) Al apagar y encender la PC, y antes de correr el proyecto, recordar revisar que el 
   servidor MySQL este corriendo (ir a la carpeta home/wildfly-10.0.0-0 y ejecutar el wildfy manager).