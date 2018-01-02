Implementación básica del patrón Modelo Vista Controlador (MVC) en PHP utilizando OOP. 
Código generado para el artículo en "[Ejemplo MVC en PHP](https://argencode.blogspot.com.ar/2018/01/ejemplo-mvc-en-php.html)" de [ArgenCODE](https://argencode.blogspot.com.ar/)

MVC es un patrón de diseño que implementa tres capas con el objetivo de separar la interfaz de usuario, las reglas de negocio y el acceso a los datos. Aquellos que no tienen conocimiento de este patrón les recomiendo que lean brevemente de que se trata MVC y la programación orientada a objetos.

En esta implementación PHP las vistas manejan todo lo relacionado con la interfaz del usuario (html, css, javascript), el modelo proporciona el acceso a los datos (para facilitar este ejemplo se simula la conexión a una Base de Datos) y el controlador administra toda la lógica del negocio y es el nexo entre el modelo y la vista.
Hay muchos frameworks que implementan MVC en PHP de forma muy efectiva y son muy populares.
Este ejemplo está orientado a aquellos que quieran hacer su propio framework o que quieran conocer el funcionamiento paso a paso.

En este ejemplos se muestra una pantalla de bienvenida con un formulario de login y luego se simula el ingreso al sistema.

![Demo1](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Demo1.png?raw=true)


![Demo2](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Demo2.png?raw=true)

Para conocer mejor el funcionamiento hay que tener en cuenta algunas cosas, este ejemplo se basa en el paradigma de objetos y está desarrollado con OOP, por lo tanto generaremos clases para todas las vistas, controladores y modelos que se utilicen.
Para ello hay 3 clases abstractas que son base para el funcionamiento y de las cuales heredan todas las utilizadas en la aplicación, estas son la clase Controlador, la clase Modelo y la clase Vista. En ellas se definen propiedades y métodos comunes que se utilizarán en las clases hijas.
De estas tres heredarán las demás, en este ejemplo hay un controlador (ControladorPrincipal.php), un modelo (ModeloPrincipal.php) y dos vistas (Bienvenida.php y Inicio.php).
Por otro lado hay que mencionar que en general se utiliza una estructura de directorios para organizar los archivos de forma clara muchos frameworks utilizan estrucutras similares, en nuestro caso los archivos se distribuyen de la siguiente manera:

![Directorios](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/carpetas.png?raw=true)


En el raíz se encuentra el archivo index.php que es el punto de entrada de la aplicación, todas las peticiones son direccionadas a este archivo, además está la carpeta app que contiene subcarpetas para ordenar los archivos de controladores, modelos, vistas y aquellos archivos que se incluyen en el código (clases base, archivo de constantes, etc).
También se encuentra la carpeta web donde se guardan en subcarpetas los archivos que son propios del fron end, como html, css, imágenes o javascript.

Comencemos ahora con el funcionamiento, como se mencionó anteriormente el punto de entrada de al aplicación es el archivo index.php, todas las peticiones son enviadas a este archivo, se envía por post el el nombre del controlador que se debe instanciar y el nombre del método que hay que se va a ejecutar.

Archivo index.php:

![Index.php](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/index.png?raw=true)

Comenzamos incluyendo el archivo de constantes, en este caso solo hay un par de prueba.
Luego se usa la función __autoload para cargar en el momento que se necesite los archivos de las clases, cuando querramos instanciar un objeto, si la clase correspondiente no está en memoria, __autoload incluirá el archivo donde está definida la clase y luego se continuará con la instancia del objeto. Lo recomendado es generar un archivo por cada clase, y que la clase tenga el mismo nombre del archivo, por ejemplo en el archivo Bienvenida.php solo se define la clase Bienvenida. De esta manera cada ejecución incluirá solo los archivos que necesite, optimizando el uso de los recursos del servidor.
Recordemos que __autoload solo cargará el archivo en el momento que se necestite, hasta este momento solo están definidas las ubicaciones donde se buscarán los archivos.

la ejecución comienza obteniendo las variables post "controlador" y "metodo" que nos dirán que acción debemos ejecutar, si estas variables están vacías se asume que es el primer ingreso y se cargan los valores por defecto "ControladorPrincipal" y "bienvenida".
Antes de ejecutar verificamos con la función is_callable que se pueda ejecutar, es decir que sea una clase y un método válidos.
Si todo va bien se hace la instancia del controlador y se ejecuta el método en las últimas dos líneas del archivo.
A partir de ahora continúa la ejecución de lo que tengamos definido en el método.

Imaginemos que es la primera vez que ingresamos al sitio, por lo tanto se instanciará un objeto de la clase **ControladorPrincipal** y se ejecutará el método **bienvenida**

Veamos ahora el método bienvenida, para ello analizaremos brevemente las clases **ControladorPrincipal** y **Controlador**.

![Controlador](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Controlador.png?raw=true)

![ControladorPrincipal](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/ControladorPrincipal.png?raw=true)

**ControladorPrincipal** hereda de la clase abstracta **Controlador**.

En la clase **Controlador** solo se definió una propiedad con su correspondiente getter y setter, solo a efectos de implementar la clase en el ejemplo, aquí deberíamos agregar todo lo que sea común a nuestros controladores.
**ControladorPrincipal** solo tiene dos métodos, **bienvenida** y **login**.
En **bienvenida** se realiza una instancia de la vista (en este caso la clase Bienvenida) y se muestra al usuario, no se utiliza el modelo porque se asume que en el primer ingreso no se recupera nada de la base de datos.
Para ello se carga el template html (que ubicará todos los elementos de nuestro sitio) y se ejecuta el método **mostrarHTML** que enviará al navegador el contenido del template mezclado con los datos propios de nuestra vista.
Veamos las clases Vista y Bienvenida para comprender mejor la ejecución:

![Vista](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Vista.png?raw=true)

En la clase vista se definen propiedades para guardar avisos o mensajes de error para mostra al usuario, los datos propios de la ejecución y el template html.
Lo principal es que se declara el método abstracto **mostrarHTML** obligando su implementación en todas las clases hijas.

![Bienvenida](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Bienvenida.png?raw=true)

En **Bienvenida** se implementa mostarHTML, vemos que genera un array llamado diccionario donde se cargarán todas las cosas que se mostrarán.
Luego se incluyen estos elementos en el template html con un foreach y se muestra al usuario.
Para incluir cada elemento en el template en su lugar se utilizan tags para reemplazar las cosas, por ejemplo el contenido del array diccionario en la ubicaión 'areaTrabajo' se ubicará en el templete html en el lugar que está {areadeTrabajo}.
De esta forma se van agregando los contenidos en la vista, logrando que no haya elementos html en el controlador ni en el modelo, todo dato a mostrar se guarda en una propiedad de la clase vista, y en este método mostrarHTML es cuando se combinan los elementos.
Es esencial mantener esta conducta para lograr un buen código, que separe los elementos y que quede lo más ordenado posible.



La pantalla de bienvenida muestra un formulario de login, en este ejemplo no hay conexión a base de datos por lo tanto se simulará la validación del usuario.
El formulario de login direcciona al archivo index.php y envía por post el controlador controladorPrincipal y el método login.
Nuevamente se el punto de ingreso es el archivo index.php, en este caso se ejecuta el método **login** del **ControladorPrincipal**.

En el método login se recuperan los valores enviados por el usuario para iniciar sesión.
Luego se instancia la vista, con un detalle adicional, se envía como parámetro la ubicación del un archivo javascript, esto es útil porque permite que cada vista tenga su propio javascrip con las validaciones o funciones que se necesiten en cada caso particular. Si hay funciones o cosas que deben tener todas las vistas se incluyen en la plantilla html, si hay funciones que solo se utilizan en una vista se incluyen acá, evitando cargar código innecesario.
A continuación se hace una instancia del modelo y se ejectua el método login enviando los datos ingreados por el usuario.
Con el resultado devuelto por el modelo se habilita o no el ingreso al sistema (en este caso solo aparece una leyenda).
Veamos las clases Modelo y ModeloPrincipal:

![Modelo](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/Modelo.png?raw=true)

En Modelo tenemos los datos propios para conectar a la Base de Datos (en este caso MySQL) y métodos para abrir y cerrar la conexión.

![ModeloPrincipal](https://github.com/ArgenCODE2/MVC-PHP/blob/master/Docs/ModeloPrincipal.png?raw=true)

ModeloPrincipal solo tiene el método login donde habría que abrir la conexión, realizar la consulta a través de un scrip SQL o un SP, evaluar los resultados y luego cerrar la conexión.
El resultado se la ejecución del método retorna al controlador donde se evalúan las reglas de negocio.
Por último en el controlador se cargan los valores devueltos por el modelo en la vista y se ejecuta mostrarHTML.
