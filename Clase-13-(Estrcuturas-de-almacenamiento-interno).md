Introducción:
- Los dispositivos de almacenamiento de la computadora son típicamente clasificado en memoria primaria o principal y almacenamiento secundario o periférico.
- El almacenamiento primario generalmente se refiere a Aleatorio Memoria de acceso.
- El almacenamiento secundario se refiere a dispositivos como discos duros, sdd, USB extraíbles ...

Disco duro:
- A menudo acortado como duro disco, disco duro o HDD.
- No volátil.
- Almacena datos rápidamente (platos rígidos giratorios) con superficies magnéticas.
- HDD es una unidad sellada que contiene un número de platos en una pila.
- Lectura / escritura electromagnética las cabezas se colocan arriba y debajo de cada plato.
- Las unidades de disco a menudo se refieren como almacenamiento de acceso directo dispositivos.
- Lo que significa que toma casi el mismo tiempo para acceder a cualquier grabar en un archivo.
- Contraste esto a una cinta...


Platos:
- El plato es un metal circular disco que está montado dentro de una unidad de disco duro.
- Varios platos son montado en un fijo motor de husillo para crear más superficies de almacenamiento.
- Los platos están formados por aluminio o  vidrio sustrato.
- Cubierto con una capa de óxido férrico o aleación de cobalto.

Pistas:
- Cada plato se divide en miles de círculos concéntricos.
- Estas pistas se parecen a estructura de anillos anuales de un árbol.
- Toda la información se almacena en pistas. 


Sectores:
-  Cada pista se divide en pequeños unidades llamadas sectores.
- Es la unidad básica de datos almacenamiento en un disco duro.
- Una sola pista puede tener miles de sectores y cada sector puede contener más de 512 bytes.
- Se necesitan algunos bytes adicionales para mantener estructuras de control y detección de errores y corrección.
- Los sectores se agrupan en grupos.
- Los espacios entre intersectores permiten detectar el inicio y fin de un sector.


Cabezas de lectura / escritura:
- Interfaz entre el campo magnético donde los datos son almacenados y electrónicos componentes en el disco duro.
- Convierte los bits en pulsos magnéticos cuando debe almacenarse en el plato.
- Realiza el proceso inverso para leer información del disco.


Método del cilindro:
-  Si el plato tiene 200 pistas en cada lado, el disco tiene 200 cilindros.
- Cada plato tiene dos lados.
- Si el disco tiene 11 platos, las superficies son enumerados de 0 a 19.

Método sectorial:
- Cada pista está dividida en sector, cada sector tiene un espacio de almacenamiento fijo.
- La dirección del registro es la dirección del sector. 


Sistemas de archivos:
-  Al igual que con cualquier otro recurso de la computadora, el sistema operativo proporciona un representación abstracta: archivos.
- Los archivos son unidades lógicas de información creadas por procesos.
- Un disco puede contener miles de ellos, cada uno uno independiente del otro.

Estructura de archivos / Registros de longitud fija:
-  Un archivo es una secuencia de longitud fija graba cada uno con algo interno estructura.
- La operación de lectura devuelve un completo operación de grabación y escritura sobrescribe o agrega un registro.
- Utilizado en mainframe / rango medio sistemas operativos 


Estructura de archivo / Árbol de registros:
- Un archivo consta de un árbol de registros, no necesariamente de la misma longitud, cada que contiene un campo clave.
- El árbol está ordenado por el campo clave para permitir búsqueda rápida de una clave particular.
- La operación básica no es la siguiente registro, pero un registro con una clave específica. 