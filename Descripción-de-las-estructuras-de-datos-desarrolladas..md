# Lista Enlazadas
Las listas enlazadas son estructuras de datos que permiten tener cierta flexibilidad en su manejo, pueden crecer o decrecer según se lo necesite. Estas listas básicamente se forman del enlace de nodos los cuales funcionan como contenedores para almacenar el valor y enlace al siguiente nodo.

Estructura de un nodo:

Valor: valor del dato a guardar. Enlace: apunta a la dirección en memoria del siguiente nodo.

Características:
* El último nodo de la lista no apunta a ninguno (null).
* Se accede a la lista mediante el primer nodo o también llamado cabeza (head) de la lista.
* No tiene acceso aleatorio es decir para acceder a un valor se debe recorrer toda la lista.

Operaciones utilizadas:
* add(valor):agrega el valor al final de la lista.
* delete (referencia): elimina el nodo con el valor que coincida con la referencia.
* getSize():obtine el tamaño de la lista
* setSize(int):modifica el tamaño de lista

# Matriz Dinamica
La matriz dinamica es una estructura con nodos enlazados en ocho direcciones, izquierda, derecha, arriba, abajo, y las cuatro diagonales. Esta recibe los valores x,y correspondientes al numero de filas y columnas deseadas por el usuario y finalmente es creada en tiempo de ejecucion.

Caracteristicas:
* Posee un puntero al nodo 0,0 denominado start.
* Los nodos que no se enlzaron a otros por estar en los bordes apunta a un nullpointer