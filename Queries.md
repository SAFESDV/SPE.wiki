Si estamos trabajando en una aplicación web, es de vital importancia poder obtener y modificar información de bases de datos, web2py busca simplificar este trabajo a los desarrolladores por medio del su Database Abstraction Layer (DAL). 

Lo que esto significa es que web2py nos permite manejar operaciones de bases de datos programar directamente en SQL, si recordamos la definicion del los archivos models, los models eran los objetos que se crean en bases de datos, las cuales debajo de la DAL crean las tablas físicas del base de datos.

Los queries son objetos de por si, para obtener datos de ellos luego hay que aplicarles la funcion .select(<filtros>) con la cual podemos seleccionar filtros opcionales a nuestro query.

EJ:



    # Query Con Inner Join (operador &)
    pasantias=db((db.UsuarioExterno.correo==correo) & (db.Tutor_Industrial.usuario==db.UsuarioExterno.id)
                 & (db.Pasantia.tutor_industrial == db.Tutor_Industrial.id) & (db.Etapa.id == db.Pasantia.etapa))

En el caso de un query con inner join, cada elemento del query tendra un atributo del tipo de cada tabla unida, en nuestro caso si obtenemos un objeto del query anterior tendriamos los siguientes atributos:

    pasantia.UsuarioExterno, pasantia.Tutor_Industrial, pasantia.Etapa

