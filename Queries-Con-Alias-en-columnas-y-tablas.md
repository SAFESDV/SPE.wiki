En mas de una ocasion vamos a requerir colocarle un alias a las tablas de nuestros queries, en nuestro caso de ejemplo tenemos un query en el cual un usuario tiene una referencia a otro, si intentamos colocar los nombres de las tablas originales, nuestro query retornara vacio ya que le estamos pidiendo a la base de datos que nos devuelva UN usuario que corresponda con la referencia y el usuario original, pero modificando un poco el query podemos encontrar una respuesta


empresa_auth = db.auth_user.with_alias('empresa_auth')

    rows = db((db.Tutor_Industrial.usuario == db.auth_user.id) &
              (db.Tutor_Industrial.Empresa == db.Empresa.id) & (db.Empresa.usuario == db.empresa_auth.id)).select()