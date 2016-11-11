Otra herramienta que nos ofrece web2py ya de paquete es el SQLFORM.grid, esta funcionalidad nos puede construir una tabla en la que cual se renderizacion los resultados de un query de manera ordenada y paginada. Ademas de esto trae muchas funcionalidades por defecto que podemos activar, modificar o desactivar a nuestra preferencia.

Aqui explicare brevemente algunas opciones importantes de este grid como: 
```python
form = SQLFORM.grid(, =fields, =headers, =default_sort_order,
                =64, =25,=False,
                links=,csv=False,=db.Tutor_Industrial.id)
```
**query**

Se trata de la busqueda que efectuara el grid cuando sea renderizado, debe ser un query sin haber hecho select(), algo como 
```python
db((db.UsuarioExterno.id==db.Tutor_Industrial.usuario))
```
**fields**

Son los campos del objeto resultante en el query que van a estar incluidos en el grid

**headers**

Es la lista de los nombres que apareceran al tope de cada columna de la tabla

**orderby**

Indica el atributo con el cual se va a ordenar las filas

**create,deletable,editable,details**

Indican si las funcionalidades pre-hechas de creación,eliminación, edición y detalle del grid estarán habilitadas. Estas utilizan el mismo CRUD de SQLFORM, el cual asumo que el query del grid solo se hace en un mismo modelo (o tabla), en la mayoría de las situación no es así pero podemos vincular nuestros propios métodos en el atributo link

**maxtextlength**

Indica el tamaño maximo del texto a aparecer en la tabla

**paginate**

Indica cuantos elementos puede haber en cada pagina del grid

**links**

Es una list de objetos de tipo url que apareceran en cada fila del grid, suelen estar asociados a funcionalidades como "ver detalle","eliminar",etc. Esto funciona ya que se pueden dar los atributos del objeto en esa fila para la funcion.

Ahora veremos un ejemplo de un elemento de link, en este ejemplo si el atributo de comfirmado_Por_Empresa del
objeto (nota que colocan row.Tutor_Industrial, esto se deberia a que se hizo un query con joins) es 0, entonces el link se muestra en el grid, de lo contrario no se muestra

**Ejemplo De Un SQLFORM.grid:**
```python
comfirmarTutor = lambda row: A('Comfirmar', _href=URL(c='Empresa', f='comfirmarTutor',args=[row.Tutor_Industrial.id])) if row.Tutor_Industrial.comfirmado_Por_Empresa == 0 else None
```
**csv**

Indica si estara habilitado la funcionalidad de exportacion a csv,xml y otros formatos del contenido de la tabla.

**field_id**

Indica que campo del objeto se utilizara como el id de cada fila de la tabla, normalmente es deseable colocarle el id del objeto principal que se esta buscando, en el caso del ejemplo de abajo seria los tutores industriales.

**Ejemplo:**
```python
    # Buscamos el id de la empresa
    userId = auth.user.id

    # Buscamos los tutores de la empresa
    tutores=db((db.UsuarioExterno.id==db.Tutor_Industrial.usuario) & (db.Tutor_Industrial.Empresa == userId))

    #Define the fields to show on grid. Note: (you need to specify id field in fields section in 1.99.2
    # this is not required in later versions)
    fields = [db.UsuarioExterno.nombre, db.Tutor_Industrial.apellido, db.Tutor_Industrial.comfirmado_Por_Empresa]

    #Define headers as tuples/dictionaries
    headers = {
            'UsuarioExterno.nombre': 'Nombre',
            'Tutor_Industrial.apellido':'Apellido',
            'Tutor_Industrial.comfirmado_Por_Empresa': 'Comfirmado' }

    comfirmarTutor = lambda row: A('Comfirmar', _href=URL(c='Empresa', f='comfirmarTutor',args=[row.Tutor_Industrial.id])) if row.Tutor_Industrial.comfirmado_Por_Empresa == 0 else None


    #Let's specify a default sort order on date_of_birth column in grid
    default_sort_order=[db.UsuarioExterno.nombre]


    links = [comfirmarTutor]

    #Creating the grid object
    form = SQLFORM.grid(query=tutores, fields=fields, headers=headers, orderby=default_sort_order,
                create=False, deletable=False, editable=False, maxtextlength=64, paginate=25,details=False,
                links=links,csv=False,user_signature=False,field_id=db.Tutor_Industrial.id)

    response.view = 'Empresa/Consultar_Tutores.html'
    return locals()
```


Para Colocar este grid en una vista es suficiente con colocar:

```python
{{=form}}
```