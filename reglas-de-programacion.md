### Reglas generales
* Se debe usar flake8 y al montar o modificar un archivo a github se debe ejeuctar el comando de evaluación de código y corregir los errores o sugererencias. https://flake8.pycqa.org/en/latest/

### Reglas para controladores 
* Todas las vistas creadas deben ser clases. 
* Todas las operaciones CRUD deben extender de su clase generica basada en vistas. Se adjunta información de estas.
![image](https://github.com/luisapolanco/UrbanKicks/assets/92482496/8421d546-c743-48fa-81fa-ccbcbb2fb21a)
* Toda dato que se reciba en una vista debe validarse como diferente de nulo o vacio y además cada acción que se realice estar envuelta en un try - catch para el manejo de cualquier excepción que pueda surgir durante la ejecución. 
* Al obtener un elemento de la base de datos se debe usar el método get_object_or_404.
* Al recibir formularios validarlos con el método .is_valid()
### Reglas para modelos
* Cada entidad debe ser una clase y se debe respetar el nombre definido en el diagrama de clases planteado.
* Los campos asociados a cada entidad deben detallar el tipo de dato y en el caso de los CharField delimitar la longitud de caracteres segun lo que cada campo requiera.
* Todos los modelos deben extender de models.Model
 
### Reglas para vistas
* Todas las vistas deben extender del base.html. 
* Todos los textos usados dentro de las etiquetas Html deben referenciar un texto almacenado en resources/lang/*.
* Toda etiqueta html usada debe ir envuelta dentro de una etiqueta < div>.
* El nombre de las clases asignadas que no son de bootstrap dentro de las etiquetas deben ser nombradas de acuerdo a la metodología BEM, la cual nos habla de describir el proposito que tiene la clase con la siguiente estructura
 class="block-name__element-name"
Link de referencia información BEM: https://platzi.com/tutoriales/2008-html-css/7858-bem-la-mejor-manera-de-nombrar-tus-clases-de-html/

* El código javaScript implementado debe ir al final del archivo html con las etiquetas <script> o en caso de ser muy extenso en un archivo separado .js el cual se conecte al .html, el .js debe tener el nombre de la acción que ejecuta y en caso de solo ser usado por una vista referenciar esta. 
* El código css debe ir en un archivo separado. Ninguna etiqueta html deberia tener la etiqueta <style>.

### Reglas para rutas
* Las rutas especificadas deben referenciar a una clase de views.py y usar el metodo .as_view().
* Los nombres asignados a cada ruta deben ser claros en la acción o clase que referencian.
* Cada app debe contener sus urls y el archivo urls.py raiz (urban_kicks/urls.py) debe referenciar a las urls de cada app. 
* Las rutas especializadas deben ir al inicio de la lista de urls y las mas generales al final. 