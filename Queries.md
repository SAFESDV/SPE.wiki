Si estamos trabajando en una aplicación web, es de vital importancia poder obtener y modificar información de bases de datos, web2py busca simplificar este trabajo a los desarrolladores por medio del su Database Abstraction Layer (DAL). 

Lo que esto significa es que web2py nos permite manejar operaciones de bases de datos programar directamente en SQL, si recordamos la definicion del los archivos models, los models eran los objetos que se crean en bases de datos, las cuales debajo de la DAL crean las tablas físicas del base de datos.

Los queries son objetos de por si, para obtener datos de ellos luego hay que aplicarles la funcion .select(<filtros>) con la cual podemos seleccionar filtros opcionales a nuestro query.

EJ:

**Insertando Un Valor A La Base De Datos**
```python
# El Valor de result es el id del objeto insertado
result = db.auth_user.insert(
    first_name=request.vars.nombre,
    password=db.auth_user.password.validate(request.vars.password)[0],
    email=request.vars.correo)
```
**Query Sencillo**
```python
query=(db.person.id==id)
```
**Contando Valores en base datos**
```python
db(query).count()
```
**Borrando valores en la base de datos**
```python
db(query).delete()
```
**Actualizando Valores en la base de datos**
```python
db(query).update(name='Max')
```
**Ordenando un query**
```python
rows = db(query).select(orderby=db.person.name)
```

**Query Con Inner Join (operador &)**
```python
pasantias=db((db.UsuarioExterno.correo==correo) & (db.Tutor_Industrial.usuario==db.UsuarioExterno.id)
         & (db.Pasantia.tutor_industrial == db.Tutor_Industrial.id) & (db.Etapa.id == db.Pasantia.etapa))
```
En el caso de un query con inner join, cada elemento del query tendra un atributo del tipo de cada tabla unida, en nuestro caso si obtenemos un objeto del query anterior tendriamos los siguientes atributos:
```python
pasantia.UsuarioExterno, pasantia.Tutor_Industrial, pasantia.Etapa
```
**Actualizando Un Objeto que ya tenemos en nuestro controlador**

Si Ya tenemos el objeto en una variable, podemos actualizarlo en base de datos directamente con update_record
```python
tutor.update_record(comfirmado_Por_Empresa=1)
```
**Eliminando Un Objeto que ya tenemos en nuestro controlador**

Del mismo modo podemos borrarlo de la base de datos con delete_record
```python
tutor.delete_record(comfirmado_Por_Empresa=1)
```