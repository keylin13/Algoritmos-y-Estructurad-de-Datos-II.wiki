### Heap o Stack?

> Heap uno lo administra (administra la memoria de forma manual)

Usar Heap si:
- Necesita asignar un gran bloque de memoria
- Necesita mantanerse indecifrable por largo tiempo
- Necesita crear una estructura que crezca dinamicamente

Usar stack si:
- Necesita solo variables pequeñas de tipos conocidos
- Usted necesita que las variables no crezcan dinamicamente.
- Necesita persistir una variable solo en el alcance que vaya a ser usado.

Esta decisión es mas facil a tiempo.

**Punteros**
Señalan una posicion de memoria
- Uno de las mayores caracteristicas de potencia de C, pero uno de los mas temidos.
- Con los punteros, los programadores pueden manipular la memoria.
- Un puntero trabaja muy diferente. No almacena un valor directamente, solo un punto lo hace.
- Un puntero almacena una referencia a otro valor. Almacena la direccion de memoria de un valor a la memoria.
 
> Es un señalador

- Cuando un puntero es declarado, la memoria es asignada por el.
- Cualquier variable del puntero toma la misma cantidad de espacio, un entero
- Especificar un tipo para un puntero, es dar una pista del tipo de datos que lo apuntan
- Un puntero normalmente es usado para tratar con variables en el heap, pero tambien puede ser usado en el stack.
- Para asignar un valor a un puntero, usted necesita usar  " & operador " (operador de referencia)
- Para conseguir el valor de un puntero se debe usar " * "