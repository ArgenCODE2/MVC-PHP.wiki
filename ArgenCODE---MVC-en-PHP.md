Implementación básica del patrón Modelo Vista Controlador (MVC) en PHP utilizando OOP.

MVC es un patrón de diseño que implementa tres capas con el objetivo de separar la interfaz de usuario, las reglas de negocio y el acceso a los datos. Aquellos que no tienen conocimiento de este patrón les recomiendo que lean brevemente de que se trata MVC y la programación orientada a objetos.

En esta implementación PHP las vistas manejan todo lo relacionado con la interfaz del usuario (html, css, javascript), el modelo proporciona el acceso a los datos (para facilitar este ejemplo se simula la conexión a una Base de Datos) y el controlador administra toda la lógica del negocio y es el nexo entre el modelo y la vista.
Hay muchos frameworks que implementan MVC en PHP de forma muy efectiva y son muy populares.
Este ejemplo está orientado a aquellos que quieran hacer su propio framework o que quieran conocer el funcionamiento paso a paso.

Para conocer mejor el funcionamiento hay que tener en cuenta algunas cosas, este ejemplo se basa en el paradigma de objetos y está desarrollado con OOP, por lo tanto generaremos clases para todas las vistas, controladores y modelos que se utilicen.
Para ello hay 3 clases abstractas que son base para el funcionamiento y de las cuales heredan todas las utilizadas en la aplicación, estas son la clase Controlador, la clase Modelo y la clase Vista. En ellas se definen propiedades y métodos comunes que se utilizarán en las clases hijas.
De estas tres heredarán las demás, en este ejemplo hay un controlador (ControladorPrincipal.php), un modelo (ModeloPrincipal.php) y dos vistas (Bienvenida.php y Inicio.php).
Por otro lado hay que mencionar que en general se utiliza una estructura de directorios similar, en nuestro caso los archivos se distribuyen de la siguiente manera:

---app<br>
-----controladores<br>
-----inc<br>
-----modelos<br>
-----vistas<br>
---web<br>
-----css<br>
-----img<br>
-----js<br>
---index.php<br>

