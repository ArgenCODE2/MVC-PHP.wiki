Implementación básica del patrón Modelo Vista Controlador (MVC) en PHP utilizando OOP.

MVC es un patrón de diseño que implementa tres capas con el objetivo de separar la interfaz de usuario, las reglas de negocio y el acceso a los datos. Aquellos que no tienen conocimiento de este patrón les recomiendo que lean brevemente de que se trata MVC y la programación orientada a objetos.

En esta implementación PHP las vistas manejan todo lo relacionado con la interfaz del usuario (html, css, javascript), el modelo proporciona el acceso a los datos (para facilitar este ejemplo se simula la conexión a una Base de Datos) y el controlador administra toda la lógica del negocio y es el nexo entre el modelo y la vista.
Hay muchos frameworks que implementan MVC en PHP de forma muy efectiva y son muy populares.
Este ejemplo está orientado a aquellos que quieran hacer su propio framework o que quieran conocer el funcionamiento paso a paso.

Para conocer mejor el funcionamiento hay que tener en cuenta algunas cosas, este ejemplo se basa en el paradigma de objetos y está desarrollado con OOP, por lo tanto generaremos clases para todas las vistas, controladores y modelos que se utilicen.
Para ello hay 3 clases abstractas que son base para el funcionamiento y de las cuales heredan todas las utilizadas en la aplicación, estas son la clase Controlador, la clase Modelo y la clase Vista. En ellas se definen propiedades y métodos comunes que se utilizarán en las clases hijas.
De estas tres heredarán las demás, en este ejemplo hay un controlador (ControladorPrincipal.php), un modelo (ModeloPrincipal.php) y dos vistas (Bienvenida.php y Inicio.php).
Por otro lado hay que mencionar que en general se utiliza una estructura de directorios para organizar los archivos de forma clara muchos frameworks utilizan estrucutras similares, en nuestro caso los archivos se distribuyen de la siguiente manera:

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

En el raíz se encuentra el archivo index.php que es el punto de entrada de la aplicación, todas las peticiones son direccionadas a este archivo, además está la carpeta app que contiene subcarpetas para ordenar los archivos de controladores, modelos, vistas y aquellos archivos que se incluyen en el código (clases base, archivo de constantes, etc).
También se encuentra la carpeta web donde se guardan en subcarpetas los archivos que son propios del fron end, como html, css, imágenes o javascript.

Comencemos ahora con el funcionamiento, como se mencionó anteriormente el punto de entrada de al aplicación es el archivo index.php, todas las peticiones son enviadas a este archivo, se envía por post el el nombre del controlador que se debe instanciar y el nombre del método que hay que se va a ejecutar.

Archivo index.php:

Comenzamos incluyendo el archivo de constantes, en este caso solo hay un par de prueba.
Luego se usa la función __autoload para cargar en el momento que se necesite los archivos de las clases, cuando querramos instanciar un objeto, si la clase correspondiente no está en memoria, __autoload incluirá el archivo donde está definida la clase y luego se continuará con la instancia del objeto. Lo recomendado es generar un archivo por cada clase, y que la clase tenga el mismo nombre del archivo, por ejemplo en el archivo Bienvenida.php solo se define la clase Bienvenida. De esta manera cada ejecución incluirá solo los archivos que necesite, optimizando el uso de los recursos del servidor.
Recordemos que __autoload solo cargará el archivo en el momento que se necestite, hasta este momento solo están definidas las ubicaciones donde se buscarán los archivos.

la ejecución comienza obteniendo las variables post "controlador" y "metodo" que nos dirán que acción debemos ejecutar, si estas variables están vacías se asume que es el primer ingreso y se cargan los valores por defecto "ControladorPrincipal" y "bienvenida".
Antes de ejecutar verificamos con la función is_callable que se pueda ejecutar, es decir que sea una clase y un método válidos.
Si todo va bien se hace la instancia del controlador y se ejecuta el método en las últimas dos líneas del archivo.
A partir de ahora continúa la ejecución de lo que tengamos definido en el método.

Imaginemos que es la primera vez que ingresamos al sitio, por lo tanto se instanciará un objeto de la clase **ControladorPrincipal** y se ejecutará el método **bienvenida**

Veamos ahora el método bienvenida, para ello analizaremos brevemente las clases **ControladorPrincipal** y **Controlador**.
**ControladorPrincipal** hereda de la clase abstracta **Controlador**.
En la clase **Controlador** solo se definió una propiedad con su correspondiente getter y setter, solo a efectos de implementar la clase en el ejemplo, aquí deberíamos agregar todo lo que sea común a nuestros controladores.
**ControladorPrincipal** solo tiene dos métodos, **bienvenida** y **login**.
En **bienvenida** se realiza una instancia de la vista (en este caso la clase Bienvenida) y se muestra al usuario, no se utiliza el modelo porque se asume que en el primer ingreso no se recupera nada de la base de datos.
Para ello se carga el template html (que ubicará todos los elementos de nuestro sitio) y se ejecuta el método **mostrarHTML** que enviará al navegador el contenido del template mezclado con los datos propios de nuestra vista.
Veamos las clases Vista y Bienvenida para comprender mejor la ejecución:
En la clase vista se definen propiedades para guardar avisos o mensajes de error para mostra al usuario, los datos propios de la ejecución y el template html.
Lo importante es que se declara el método abstracto **mostrarHTML** obligando su implementación en todas las clases hijas.
En **Bienvenida** se implementa mostarHTML, vemos que genera un array llamado diccionario donde se cargarán todas las cosas que se mostrarán.
Luego se incluyen estos elementos en el template html y se muestra al usuario.
Para incluir cada elemento en el template en su lugar se utilizan tags para reemplazar las cosas, en este caso lo que esté entre llaves se reemplazará en la i