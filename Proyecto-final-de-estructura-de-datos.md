# Buenas noches compañeros , esta sección de la wiki será para definir el proyecto que realizaremos.

## Proyecto:Sistema computacional para el registro de citas en un consultorio medico
### Estructura: Colas estáticas


Arboles:
Se descartó el uso de los arboles, tanto binarios de busqueda como AVL, pues estos son muy eficaces para el manejo de muchos datos, incluso permiten encontrar un dato entre millones en tiempo logaritmico  n de base 2 , esto en el mejor de los caso, pero considerando que nosotros vamos a ingresar datos por su fecha de atencion, esto va a ocasionar que todo los datos se encuentren como un nodo hijo derecho por ser mayores,  con lo cual la eficacia de los arboles se pierde pues pasa a ser un tiempon n para buscar , agregar y eliminar datos.

Listas:
Teniendo en cuenta que el proyecto es un sistema que se encargue de agendar las citas de los pacientes, dando prioridad a los que llegaron primero, el recorrido de las listas siempre se hará en tiempo n para insertar un nuevo dato, haciendo esto que el uso de listas sea muy ineficaz para nuestro objetivo.


Pilas:
El uso de pilas tambien queda descartado, pues el principio FILO “First in, Last out” contradice el objetivo del proyecto, el cual es ir agendando a los pacientes con forme estos se registran, para solventar esto se pueden usar dos pilas, pero eso reduciría la eficacia del programa, por lo cual esta estructura queda totalmente descartada.

Colas:
Esta estructura es la que mas  se ha considerado utilizar  debido a su naturaleza FIFO “FIrst in- First out”, esto causa que el tiempo de ingreso, eliminacion y mostrar se haga en tiempo constante.

Hash
Permiten buscar datos en tiempo constante, pero son descartadas porque no permiten conservar el orden de las citas, que es lo que se busca para maximizar la eficiencia del programa.
Teniendo en cuenta que en cualquier consultorio, el horario laborable es fijo, se decidió que las colas fuesen estáticas, una para cada día de la semana afín de evitar que el tiempo de las citas sobre pase el horario de atención, siendo este de 10:00 - 20:00 todos los días, teniendo así un equivalente de 20 fichas por día si se toma como parámetro general un tiempo de 30 minutos por ficha.

Árbol B: se descarta está estructura , pues si funcionamiento es necesario para los programas que requieren de grandes espacios de almacenamiento para ejecutar el programa, además de que al ser memoria externa implica que hay un trade off de tamaño-velocidad , incrementando así los tiempos que el programa requeriría.