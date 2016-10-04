# Todos Los Scripts Se Encuentran en el directorio /scripts/environment

**setupEnv.sh**

Instala las dependencias necesarias para poder correr la aplicacion, crea la base de datos y su usuario

**dumpData.sh.**

Guarda toda la estructura y la data de la base de datos SPE en un script SQL

**cleanDb.sh**

Script que borra de manera rápida la base de datos interna de web2py, que al cambiarse de rama puede causar conflictos

**loadData.sh**

Restaura la base de datos a un estado anterior cargando un dump hecho anteriormente (alternativamente se puede usar para cargar scripts con solo Inserts)
