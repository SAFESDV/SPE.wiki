Otra herramienta que nos ofrece web2py ya de paquete es el SQLFORM.grid, esta funcionalidad nos puede construir una tabla en la que cual se renderizacion los resultados de un query de manera ordenada y paginada. Ademas de esto trae muchas funcionalidades por defecto que podemos activar, modificar o desactivar a nuestra preferencia.


Ejemplo:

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

    verPerfil=lambda row: A('Ver Perfil', _href=URL(c='Empresa', f='verPerfilTutor',args=[row.Tutor_Industrial.id]))

    comfirmarTutor = lambda row: A('Comfirmar', _href=URL(c='Empresa', f='comfirmarTutor',args=[row.Tutor_Industrial.id])) if row.Tutor_Industrial.comfirmado_Por_Empresa == 0 else None


    #Let's specify a default sort order on date_of_birth column in grid
    default_sort_order=[db.UsuarioExterno.nombre]


    links = [verPerfil,comfirmarTutor]

    #Creating the grid object
    form = SQLFORM.grid(query=tutores, fields=fields, headers=headers, orderby=default_sort_order,
                create=False, deletable=False, editable=False, maxtextlength=64, paginate=25,details=False,
                links=links,csv=False,user_signature=False,field_id=db.Tutor_Industrial.id)

    response.view = 'Empresa/Consultar_Tutores.html'
    return locals()