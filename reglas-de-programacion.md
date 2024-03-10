### Reglas para controladores 
### Reglas para modelos
* Cada entidad debe ser una clase y se debe respetar el nombre definido en el diagrama de clases planteado.
* Los campos asociados a cada entidad deben detallar el tipo de dato y en el caso de los CharField delimitar la longitud de caracteres segun lo que cada campo requiera.
* Todos los modelos deben extender de models.Model
 
### Reglas para vistas
* Todas las vistas deben extender del base.html. 
* Todos los textos usados dentro de las etiquetas Html deben referenciar un texto almacenado en resources/lang/*.
* Toda etiqueta html usada debe ir envuelta dentro de una etiqueta <div>.
* El nombre de las clases asignadas que no son de bootstrap dentro de las etiquetas deben ser nombradas de acuerdo a la metodología BEM, la cual nos habla de describir el proposito que tiene la clase con la siguiente estructura
 class="block-name__element-name"
Link de referencia información BEM: https://platzi.com/tutoriales/2008-html-css/7858-bem-la-mejor-manera-de-nombrar-tus-clases-de-html/

* El código javaScript implementado debe ir al final del archivo html con las etiquetas <script> o en caso de ser muy extenso en un archivo separado .js el cual se conecte al .html, el .js debe tener el nombre de la acción que ejecuta y en caso de solo ser usado por una vista referenciar esta. 
* El código css debe ir en un archivo separado. Ninguna etiqueta html deberia tener la etiqueta <style>.

### Reglas para rutas
