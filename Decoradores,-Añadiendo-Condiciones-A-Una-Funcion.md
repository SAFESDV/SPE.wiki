Una particularidad del python es que nos permite recibir funciones como argumentos de funciones, de manera que podemos tener una función la cual podemos modificar o filtrar por medio del otra función, tal es el rol del los decoradores. Los decoradores son funciones que reciben funciones, el uso más común de estos es aplicar algún filtro o condición a una función, aunque también se utilizan para definir propiedades. 

Un ejemplo común en una aplicación web web2py es:

    @auth.requires(auth.is_logged_in() and auth.has_membership(role='Tutor Industrial'))
    def Controller():
        <LogicaDelController>

En este caso estamos utilizando el decorador @auth.requires, definiendo que para poder acceder a esta funcion el usuario debe cumplir ciertas condiciones, esto se calcula si las expresiones que estan dentro del require son equivalentes a True