SQLFORM es un objeto de tipo formulario que se construye automaticamente a partir de un modelo que hayamos definido previamente. La intencion de SQLFORM es ahorrar codigo y tiempo de trabajo ya que no hay que definir los campos ni los validadores ni tampoco definir lo que ocurre al rellenar el formulario ya que tiene implementadas las funcionalidades de creacion, edicion y eliminacion.

**NOTA IMPORTANTE:** SQLFORM solo funciona si se esta trabajando con un objeto que solo pertenece a un modelo, es decir que si tenemos las tablas pasantia y plan de trabajo (siendo este un objeto relacionado a la pasantia), con SQLFORM solo podemos hacer operaciones con pasantia o plan de trabajo por separado. Si necesitamos hacer un form con campos que se encuentran en distintos modelos debemos utilizar SQLFORM.factory

```python
SQLFORM(table, record=None, deletable=False, linkto=None, upload=None, fields=None, labels=None,
    col3={}, submit_button='Submit', delete_label='Check to delete:',
    showid=True, readonly=False, comments=True, keepopts=[],
    ignore_rw=False, record_id=None, formstyle='table3cols',
    buttons=['submit'], separator=': ', **attributes)
```

A continuacion explicare algunos atributos importantes de un SQLFORM

**table**

Define el modelo del cual se basara el SQLFORM

**record**

Es el objeto que se va actualizar con el SQLFORM, si este objeto es igual a None entonces al
rellenar el SQLFORM crearemos una nueva instancia del modelo en base de datos

**deletable**

Define si se va a habilitar la funcionalidad de eliminacion. En caso de ser false, en la vista de se mostrara
un link para eliminar el objeto

**record_id**

Es el id del objeto que se va actualizar con el SQLFORM, si este objeto es igual a None entonces al
rellenar el SQLFORM crearemos una nueva instancia del modelo en base de datos

**fields**

Es un arreglo en el cual estan definidos los campos que apareceran en el formulario, al crear un objeto cualquier campo que no se encuentre en la lista se rellenara con el valor por defecto del campo

**labels**

Es un diccionario de python que define las etiquetas que se colocaran a los campos para que el usuario los identifique

**col3**

Es un diccionario de python que define el text de ayuda que se colocara a los campos para ayudar al usuario

**submit_button**

Indica el texto que tendra el boton para enviar el formulario

**showid**

booleano que indica si en las vistas debe mostrarse o no el id del objeto

**readonly**

Booleano que indica si el formulario sera editable o no. Puede ser deseable que no sea editable para una vista de "ver detalle"

A continuacion tenemos un ejemplo de una vista implementada con SQLFORM:

```python
def display_form():
    record = db.person(request.args(0)) or redirect(URL('index'))
    form = SQLFORM(db.person, record)
    if form.process().accepted:
       response.flash = 'form accepted'
    elif form.errors:`
       response.flash = 'form has errors'
    return dict(form=form)
```

Se puede leer mas sobre esto en la [documentacion oficial](http://www.web2py.com/book/default/chapter/07#SQLFORM): 