Puede ocurrir que queremos enviar un argumento de un controlador a otro para ahorrar accesos a la base de datos o que la logica del siguiente controlador dependa de un valor enviado desde una vista. Para hacer esto podemos hacerlo con la instruccion URL, sin embargo se pueden hacer de 2 maneras distintas.

**Como Args**
```python
URL(c='Pasantia',f='verDetallePasantia', args=[variable])
```
En este caso el argumento aparecera en la URL solo como su valor. 

Ej: 
```python
/funcion/2
```

Para Obtener el valor del argumento debemos hacer uso de request.args[i], siendo i el numero de argumento que se busca, comenzando por 0

Si no se dio el argumento pero el controller lo pide dara error OutOfIndex

**Como Dict**
```python
URL(c='Pasantia',f='verDetallePasantia', vars=dict(varNombre=variable))
```
En este caso el argumento aparecera en la URL con su nombre y valor

Ej: 
```python 
/funcion/?varNombre=variable
```

Para Obtener el valor del argumento debemos hacer uso de request.vars.varNombre, si el argumento no fue pasado entonces la expresion request.vars.varNombre se evalua como None