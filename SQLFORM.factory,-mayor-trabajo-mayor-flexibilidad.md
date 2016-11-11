Se trata de un constructor de formularios como SQLFORM pero con menos poder. Ahora ¿Por que querriamos un constructor de un FORM con menos funcionalidades? Porque el SQLFORM funciona con un solo modelo, y unicamente con modelos, si quisieramos hacer un formulario con un buen CSS de manera facil y practica como con el SQLFORM sin tener que basarnos en algun modelo no podriamos, o si nuestro objeto esta compuesto por varias tablas en la base de datos podriamos querer construirlo de manera sencilla.

Nuestro SQLFORM.factory recibe los mismos argumentos que el SQLFORM pero muchos de ellos no funcionan ya que su funcionalidad esta asociada con los modelos y el SQLFORM.factory **trabaja sin base de datos**, es decir no puede hacer búsquedas como lo hace el SQLFORM por si solo.

Los atributos mas importantes del SQLFORM factory serian los modelos(tablas) de los que se basa (los cuales deben ir obligatoriamente de primero) y la variable fields y submit_button que se comportan de la misma manera que en SQLFORM

```python
form = SQLFORM.factory(
        Field('your_name', requires=IS_NOT_EMPTY()),
        Field('your_image', 'upload'))
```

[Documentacion Oficial](http://www.web2py.com/book/default/chapter/07#SQLFORM-factory)