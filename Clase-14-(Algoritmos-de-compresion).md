### Introducción:

La reducción de la tasa de bits implica codificar la información utilizando menos bits que la representación original.

### Tipos de compresión: 

 - Compresión sin pérdida. Reduce los bits al identificar y eliminar la redundancia estadística, no se pierde información.
 - Compresión con pérdida. Reduce bits identificando información innecesaria y eliminándola.
 - Codificación aritmética. Se utiliza en algoritmos sin pérdidas y con pérdidas.
 
Los símbolos que se ven con frecuencia se codifican con menos bits que los símbolos que se ven pocas veces. Codifica todo el mensaje en un solo número.

- Compresión con pérdida: La compresión con pérdida es una compresión en la que se pierde parte de la información de la secuencia del mensaje original. Esto significa que las secuencias originales no pueden regenerarse a partir de la secuencia comprimida. La compresión con pérdida es la clase de métodos de codificación de datos que utiliza aproximaciones inexactas para representar el contenido. La tecnología de compresión con pérdida bien diseñada a menudo reduce significativamente el tamaño de los archivos antes de que el usuario final note la degradación.

# Compresión sin perdidas
- Reduce bits al identificar y eliminar la redundancia estadística. 
- No se pierde información. Este algoritmo permite que los datos originales se reconstruyan perfectamente a partir de los datos comprimidos. - Ejemplos de algoritmos de compresión sin pérdida: Código Huffman. -LZ77. -LZ78. -LZW.

# Huffman Code  
## Estrategia 

- Se realiza un primer paso en los datos comprimidos para obtener las estadísticas de los símbolos. 
- Los símbolos se ordenan en una lista de acuerdo con su probabilidad. Los símbolos de esta lista ordenada son el nodo inicial para la construcción del árbol. Si la lista contiene solo un nodo, termine.
- Seleccione los dos nodos (L y R) de la lista con las probabilidades más pequeñas. 
- Se crea un nuevo nodo (F) y se construye un subárbol siendo F el padre de L y R los niños izquierdo y derecho respectivamente. El arco entre los nodos F y L se etiqueta como 0 y el arco entre los nodos F y R se etiqueta como uno. 
- F se agrega a la lista ordenada, con el valor de probabilidad igual a la suma de L y R.

## Descompresion 

- El descompresor lee el primer bit de los datos comprimidos, si es cero, se mueve hacia el hijo derecho, si es uno, se mueve hacia el hijo izquierdo. 
- El proceso se repite, se lee el siguiente bit de los datos comprimidos. y se mueve hacia el elemento secundario derecho si el bit de lectura es cero o hacia la izquierda si el bit leído es uno.
- Cuando el proceso alcanza una hoja en el árbol, el descompresor encuentra el código original y devuelve el valor del símbolo como datos sin comprimir. 
- El descompresor se coloca nuevamente en la raíz del árbol y se repite el mismo proceso.

# LZ77
## Estrategia

- El algoritmo básico es muy simple y ejecuta bucles con los siguientes pasos: 
1. Encuentre la coincidencia más larga de una cadena que comience en el cursor y esté completamente contenida en el búfer de búsqueda 
anticipada a una cadena que comience en el diccionario.                                                                                 
1. Salga un triple (p, n, c) donde: ● p = posición de la coincidencia más larga que comienza en el diccionario (en relación con el cursor). ● n = longitud de la coincidencia más larga. ● c = siguiente carácter en el búfer más allá del partido más largo.

## Descompresion 
- El decodificador lee cada triplete (p, n, c). Pueden ocurrir dos casos:
1. p es igual a cero ● c se escribe en el archivo de salida 1.p es diferente a cero 
2. La subcadena en la posición de inicio del búfer p (cuenta de derecha a izquierda) y la longitud N se copia en el archivo de salida. ● c se escribe en el archivo de salida.

# LZ78
## El algoritmo básico es muy simple y ejecuta los siguientes pasos: Si bien hay símbolos en la entrada: S = Nulo, Pos = 0X = siguiente símbolo de entrada, S = SX Mientras S existe en el diccionario Pos = Pos (S) X = siguiente entrada símbolo, S = SX Salida: (Pos, X) Guardar S en el diccionario

# LZW
El algoritmo básico es muy simple y realiza bucles ejecutando los siguientes pasos: De i = 0 a 255 Pos (i) <-SiS = nulo Mientras haya símbolos en la entrada: X = siguiente símbolo de entrada Si SX existe en el diccionario S <-SXX = siguiente entrada símbolo Escriba en la salida la posición de S en el diccionario. Agregue SX en el diccionario S <-X
