
### **`A partir de aca, clases virtuales por cuarentena.`**
### **`Se ordena segun tema, no por semana.`**

Repaso


### Sistema operativo 
- El software esta sobre el hardware 

### Funciones principales 
- Proporciona API para desarrolladores de recursos abstractos 
- Gestiona todos los recursos de la maquina
- Administracion e proceso
- Administracion de memoria
- Administracion de archivos y discos
- Administracion de I/O

La memoria RAM es un recurso valioso y debe manejarse con cuidado.
- La parte del sistema operativo que administra la memoria se llama
Administrador de memoria
- Ha habido diferentes esquemas o enfoques sobre cómo gestionar
memoria correctamente:
◆ Sin separación de la memoria física (sin abstracción).
◆ Espacios de direcciones.
◆ Memoria virtual.

### Gestión de memoria (sin abstracción)
Estrategia: Todo el programa en memoria.Solo un programa en memoria. 

Como hacer multiprogramacion?
- Hilos.
- Intercambio.
- Reubicación estática.

### Espacios de direcciones 
Estrategias: Cada programa obtiene una sección de la memoria asignado a sí mismo y nadie más. Base y límite de registros. En este enfoque, el programa completo tenía estar en la memoria

Como hacer multiprogramacion? Reubicacion estatica

### Memoria Virtual
Cada programa tiene su espacio de memoria que está separado en páginas de tamaño fijo. Cada página es un pequeño rango de memoria direcciones. Partes del programa en memoria
 
Como hacer multiprogramacion? 
Solo algunas páginas en memoria y varios programas en memoria con sus respectivos páginas.

### Nivel de programa
- Un programa en ejecución (proceso) tiene una estructura bien conocida por su memoria.
- Este diseño de memoria puede variar según el lenguaje de programación, pero es similar conceptualmente.

## Stack
-Se comporta en LIFO.
-Espacio de almacenamiento para todos variables automáticas para la nueva función llamada.
-Número de línea, función de la llamada 
-Argumentos o parámetros de la llamada función.

## Heap
-No se gestiona automáticamente
-El programador tiene que interactuar directamente
- Asignar memoria.
- Desasignar memoria / memoria libre.
- Cambiar el tamaño de la memoria

# Punteros

`Se puede manipular la memoria.`

Normalmente se usa para tratar con el heap, pero se puede usar en la pila.
- Un puntero no almacena el valor directamente, solo lo señala. No acceder a la variable por nombre, acceder por el puntero.
- Un puntero en C es un tipo de datos especial: int *, double *, char *, <estructura> *, vacío * y muchos más.
- Cualquier variable de puntero ocupa la misma cantidad de espacio: un entero.
- Una variable de puntero se inicializa con un "valor incorrecto", una dirección aleatoria. Siempre inicializa tus punteros!
- Se puede asignar un puntero con el valor especial NULL. 
- Declarar una matriz usando una expresión como int vec; está asignando un bloque contiguo de memoria.