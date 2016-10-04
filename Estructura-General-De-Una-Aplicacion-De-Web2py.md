En Web2py tenemos varios directorios importantes con usos distintos, aqui se explicara en general el significado de cada uno de ellos.

**Models**

Aqui guardaremos las definiciones de las tablas que utilizaremos en nuestra base de datos junto con todas sus restricciones y validadores.

Tambien podemos guardar fixtures (Data que debe cargarse cada vez que se inicialice la base de datos), en general cada vez que web2py reciba un request a alguna pagina de la aplicacion, el correra todos los models para asegurar la integridad de los datos

Un ejemplo de un model seria:

    db.define_table('Carrera',
                Field('codigo','string',required=True, ondelete='CASCADE', notnull=True, label='Código'),
                Field('nombre','string',required=True, requires=[IS_LENGTH(100)], label='Nombre'),
                Field('duracion','string',required=True, requires=IS_IN_SET(['Larga','Corta']), label="Duración", notnull=True),
                Field('coordinacion','reference Coordinacion', label="Coordinación", required=True),
                format='%(codigo)s %(nombre)s'
               )

    db.Carrera.codigo.requires = [IS_LENGTH(4)
        ,IS_NOT_EMPTY(error_message='Campo Obligatorio')
        ,IS_NOT_IN_DB(db, 'Carrera.codigo',error_message=T('Carrera ya existe'))
        ,IS_MATCH('[0-9]{4}',error_message=T('Solo se permiten numeros de cuatro digitos'))]



**Controllers**

Son los posibles request que se le pueden hacer a la aplicacion, aqui tendremos las funcionalidades de cada vista divididas en funciones

Cuando colocamos en nuestro explorador http://127.0.0.1:8000/Empresas/Pasantia/verDetallePasantia/3, nuestra aplicacion lo tomara de la siguiente manera:

* Empresas seria la aplicacion en la cual buscara la funcion solicitada, si estamos en la aplicacion por defecto de nuestra configuracion de web2py (En el caso de este proyecto es SPE) puede no estar explicitamente
* Pasantia seria el archivo controller
* verDetallePasantia seria la funciona que buscara dentro del controller
* 3 seria un argumento que recibe dicho controller, es opcional

Un Ejemplo De Una funcion en un Controller Seria:

    @auth.requires(auth.is_logged_in() and auth.has_membership(role='Tutor Industrial'))
    def consultarPasantias():
    correo = auth.user.email
    pasantias=db((db.UsuarioExterno.correo==correo) & (db.Tutor_Industrial.usuario==db.UsuarioExterno.id)
                 & (db.Pasantia.tutor_industrial == db.Tutor_Industrial.id) & (db.Etapa.id == db.Pasantia.etapa))

    #Define the fields to show on grid. Note: (you need to specify id field in fields section in 1.99.2
    # this is not required in later versions)
    fields = (db.Pasantia.titulo, db.Pasantia.estudiante,db.Etapa.nombre, db.Pasantia.status)

    #Define headers as tuples/dictionaries
    headers = {
            ''
            'Pasantia.titulo': 'Titulo',
            'Pasantia.estudiante':'Estudiante',
            'Pasantia.etapa':'Etapa',
            'Pasantia.status': 'Status' }

    #Let's specify a default sort order on date_of_birth column in grid
    default_sort_order=[db.Pasantia.titulo]
    links = [lambda row: A('Detalle', _href=URL(a='Empresas',c='Pasantia',f='verDetallePasantia',args=[row.Pasantia.id]))]

    #Creating the grid object
    form = SQLFORM.grid(query=pasantias, fields=fields, headers=headers, orderby=default_sort_order,
                create=False, deletable=False, editable=False, maxtextlength=64, paginate=25,details=False,
                links=links,csv=False,user_signature=False)

    response.view = 'Tutor_Industrial/Consultar_Pasantias.html'
    return locals()

Con response.view estamos definiendo la vista que se renderizara al ejecutar este controller
Con return locals() estamos enviando todas las variables locales definidas en el controller a la vista definida

**Views**

Son las plantillas de html asociadas a los controllers, pueden contener codigo python con los ayudadores de web2py

**Modules**

Son librerias centralizadas que pueden ser importadas por cualquier aplicacion, es buena constumbre colocar aqui funciones que se repitan o que sea de uso comun

**Languages**

Archivos que contienen las traducciones para todas las frases a las que llamemos con la instruccion T(), al encontrar una llamada a esta instruccion la aplicacion busca en estos archivos la traduccion asignada al idioma del usuario

**Static**

Archivos estaticos como javascripts, iconos, fuentes, etc.