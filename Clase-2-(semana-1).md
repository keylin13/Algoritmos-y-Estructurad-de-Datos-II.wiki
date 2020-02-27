### Esquemas de Gestión de Memoria

- No existe una separación física de memoria.
- Se generaría caos, ejemplo escribir un programa mientras otro se esta ejecutando.


![draw2](https://user-images.githubusercontent.com/25918422/75116403-a7fb4200-562d-11ea-8eaf-f0a7e8f91399.png)

- Driver: programa de bajo nivel que se encarga de gestionar algún dispositivo (Interconecta). Ej. Tarjeta 

**¿Como hacer multiprogramacion?**
Reubicación estática. Asignar un espacio de memoria fijo a los programas. 

- Si dentro del espacio se piden brincar a otro espacio, consume recursos y tendría problemas.
> Con el tiempo se crearon otros esquemas para administrar memoria. 

**Espacios de direcciones**
Cada programa consigue una sección de memoria asignada a si mismo y a nadie mas.
- Base y registros limites
- Relocación dinámica
- Intercambio para multiprogramacion

**En sistema operativo se cargan programas**
- Se puede hacer compactación
- A cada programa se le puede asignar espacio para crecer en la memoria
- Cuando se junta la pila, y los datos, y ya no hay mas espacio, hay que pedirle al sistema operativo.

> Como puede programas 2GB en una computadora con solo 512MB de RAM?
 Un programa inactivo guarda en estado (Datos) en disco duro y carga otro programa.

- Memoria virtual: Se configura para el doble de memoria principal.
- Cada programa tiene su espacio de memoria del mismo tamaño , el tamaño lo determina el sistema operativo.
- El programa hace operaciones de memoria trasparentes. 

**MMU**
Se encarga del mapeo entre las cargas.

Proceso de intercambio
- Si baja jerarquía, el costo de almacenamiento es mas barato.
- MMU hace direcciones de memoria por
- Tabla de paginas de MMU
 
**Gestión de memoria. Nivel de programa**
- Como es la memoria de la estructura de un programa? Heap o Stack
- Un programa en ejecucion tiene una buena estructura de memoria



> Estructura de memoria de un programa

**Stack**
- Se comporta en forma de LIFO (Last in, First out)
- Compuesta por stack frames, cada frame es una funcion de llamada
- Cuando una funcion es llmada, un nuevo marco de pila se inserta.
- Cuando una funcion retorna a un marco de pila, es removida.
- Cada pila contiene elementos: 
      -Espacio de almacenamiento para todas las variables automaticas en cada funcion.
      -Numero de linea de la funcion llamada
      -Argumento o parametros de la funcion llamada
- Stack es transparente para el programador
- Cuando un marco de pila es destruido desde la pila, todos los almacenamientos son liberados 
- Ahora bien, se conoce el limite del tamaño de una variable.
- El alcance de una variable, puede ayudar a entender como la pila trabaja.

**Heap**
- Sección del diseño de un proceso
- Esto no es una gestion automática, usted tiene que ser cuidadoso cuando trabaja con esto.
- El programador tiene que interactuar directamente con el heap
- Asignar memoria, desasignar memoria, liberar memoria y redimensionar memoria.

Como hablar con el heap?
- Usar funciones:
    -Malloc: Reasignacion sin inicializar la memoria
    -Calloc: Aqui si inicializa la memoria
    -Realloc: reubicar
    -Free: liberar
- Si se evita usar Heap
   -No permitir que el programar interactue con el.
 



