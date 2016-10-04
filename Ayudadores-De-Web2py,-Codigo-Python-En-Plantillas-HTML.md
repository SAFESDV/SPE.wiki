web2py ofrece ayudadores para poder implementar codigo python dentro de archivos .html, de esta manera podemos aplicar ciclos, condicionales y acceder fácilmente a valores del variables.

Nota: Las instrucciones de ciclos y condicionales deben terminar con {{ pass }}

Ejemplos:

**Ciclo**  

    {{ for project in object_list }}
        <li>{{ project.name }}  : {{ project.type }} 
            <!-- Estos links nos llevan al url project_edit con project.id como argumento →
            <a href="{{=URL(a='App', c='Controller', f='editar',args=[project.id])}}">
                <button class='success'>Editar</button>
            </a>
            <a href="{{=URL(a='App', c='Controller', f='eliminar',args=[project.idì])}}">
                <button class='success'>Eliminar</button>
            </a>
        </li>
    {{ pass }}

**Condicional**

    {{ if message }}
            {{ message }}
    {{ pass }}