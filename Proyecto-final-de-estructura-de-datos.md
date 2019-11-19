# Proyecto: Sistema computacional para el registro de citas en un consultorio medico
## Estructura: Colas estáticas


Arboles binarios, AVL:
Se descartó el uso de los arboles, tanto binarios de búsqueda como AVL, pues estos son muy eficaces para el manejo de muchos datos, incluso permiten encontrar un dato entre millones en tiempo logarítmico  n de base 2 , esto en el mejor de los caso, pero considerando que nosotros vamos a ingresar datos por su fecha de atención, esto va a ocasionar que todo los datos se encuentren como un nodo hijo derecho por ser mayores,  con lo cual la eficacia de los arboles se pierde pues pasa a ser un tiempo n para buscar , agregar y eliminar datos.

Árbol B: 
Se descarta está estructura , pues solo es necesario para los programas que requieren de grandes espacios de almacenamiento para ejecutarse, mientras que nuestro programa no va a superar los 3 kilobytes haciendo un calculo de los octetos utilizados por nuestras estructuras obtenemos un resultado de 2448 octetos equivalentes a 2.39 kilobytes sabiendo que el espacio que el disco duro nos otorga es de 512 megabytes esto es un desperdicio de memoria, además de que al ser memoria externa implica que hay un trade off de tamaño-velocidad , incrementando así los tiempos que el programa requeriría.

Listas:
El uso de listas se descartó pues  el proyecto es un sistema que se encarga de agendar las citas de los pacientes, dando prioridad a los que llegaron primero, el recorrido de las listas siempre se hará en tiempo n para insertar un nuevo dato, haciendo esto que el uso de listas sea muy ineficaz para nuestro objetivo.


Pilas:
El uso de pilas también queda descartado, pues el principio FILO “First in, Last out” contradice el objetivo del proyecto, el cual es agendar a los pacientes con forme estos se registran, para solventar esto se pueden usar dos pilas, pero eso reduciría la eficacia del programa, por lo cual esta estructura queda totalmente descartada.

Colas:
Esta estructura es la que mas  se ha considerado utilizar  debido a su naturaleza FIFO “First in- First out”, esto causa que el tiempo de ingreso, eliminación se haga en tiempo constante.

Hash:
Permiten buscar datos en tiempo constante, pero son descartadas porque no permiten conservar el orden de las citas, que es lo que se busca para maximizar la eficiencia del programa.
Teniendo en cuenta que en cualquier consultorio, el horario laborable es fijo, se decidió que las colas fuesen estáticas, una para cada día de la semana afín de evitar que el tiempo de las citas sobre pase el horario de atención, siendo este de 10:00 - 20:00 todos los días, teniendo así un equivalente de 20 fichas por día si se toma como parámetro general un tiempo de 30 minutos por ficha.