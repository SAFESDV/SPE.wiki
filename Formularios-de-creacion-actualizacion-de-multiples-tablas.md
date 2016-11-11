A continuacion presentare un ejemplo de como hacer un formulario cuyos atributos pertenezcan a multiples tablas y procesar la respuesta.

En el ejemplo usamos la siguiente instruccion:
```python
profesor.update_record(**db.Profesor._filter_fields(form.vars))
```
Esta instruccion toma la tabla Profesor y los valores del formulario contestado y toma solo los campos del formulario cuyo nombre coincida con campos de la tabla profesor. Luego hacemos un update con ellos.

```python
@auth.requires(Usuario.checkUserPermission(construirAccion(request.application,request.controller)))
def modificar():
    fields = [
        'usbid',
        'nombre',
        'apellido',
        'correo',
        'tipo_documento',
        'numero_documento',
        'telefono',
        'direcUsuario',
        'sexo',
        'activo',
        'categoria',
        'dedicacion',
        'departamento',
        'sede'
    ]
    # Busco los datos a actualizar
    profesor = db.Profesor(request.args(0)) or redirect(URL('agregar'))
    usuario = db.UsuarioUSB(profesor.usuario)
    usuarioAuth = db.auth_user(usuario.auth_User)

    
    # Defino con que voy a rellenar los campos en caso de que se trate de una actualizacion
    db.UsuarioUSB.nombre.default = usuario.nombre
    db.UsuarioUSB.apellido.default = usuario.apellido
    db.UsuarioUSB.correo.default = usuario.correo
    db.UsuarioUSB.tipo_documento.default = usuario.tipo_documento
    db.UsuarioUSB.numero_documento.default = usuario.numero_documento
    db.UsuarioUSB.telefono.default = usuario.telefono
    db.UsuarioUSB.direcUsuario.default = usuario.direcUsuario
    db.UsuarioUSB.sexo.default = usuario.sexo
    db.UsuarioUSB.activo.default = usuario.activo

    db.Profesor.categoria.default = profesor.categoria
    db.Profesor.dedicacion.default = profesor.dedicacion
    db.Profesor.departamento.default = profesor.departamento
    db.Profesor.sede.default = profesor.sede

    # Creo el formulario definiendo primero las tablas de la cual debe basarse
    form = SQLFORM.factory(db.auth_user,db.UsuarioUSB, db.Profesor, fields=fields, submit_button='Actualizar', showid=False)

    if form.process().accepted:
        # Actualizo los datos de usuario
        usuario.update_record(**db.UsuarioUSB._filter_fields(form.vars))
        # Actualizo los datos exclusivos de profesor
        profesor.update_record(**db.Profesor._filter_fields(form.vars))
        session.flash = T('Perfil actualizado exitosamente!')
        redirect(URL('listar'))
    elif form.errors:
        response.flash = T('La forma tiene errores, por favor llenela correctamente.')
    else:
        response.flash = T('Por favor llene la forma.')

    return locals()
```

El mismo desarrolador de web2py hace esta advertencia: Esto solo funciona cuando las tablas no tienen elementos con nombres iguales.