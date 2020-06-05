# Punteros

`Se puede manipular la memoria.`

Normalmente se usa para tratar con el heap, pero se puede usar en la pila.
- Un puntero no almacena el valor directamente, solo lo señala. No acceder a la variable por nombre, acceder por el puntero.
- Un puntero en C es un tipo de datos especial: int *, double *, char *, <estructura> *, vacío * y muchos más.
- Cualquier variable de puntero ocupa la misma cantidad de espacio: un entero.
- Una variable de puntero se inicializa con un "valor incorrecto", una dirección aleatoria. Siempre inicializa tus punteros!
- Se puede asignar un puntero con el valor especial NULL. 
- Declarar una matriz usando una expresión como int vec; está asignando un bloque contiguo de memoria.
