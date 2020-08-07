### Introducción:

La reducción de la tasa de bits implica codificar la información utilizando menos bits que la representación original.

### Tipos de compresión: 

 - Compresión sin pérdida. Reduce los bits al identificar y eliminar la redundancia estadística, no se pierde información.
 - Compresión con pérdida. Reduce bits identificando información innecesaria y eliminándola.
 - Codificación aritmética. Se utiliza en algoritmos sin pérdidas y con pérdidas.
 
Los símbolos que se ven con frecuencia se codifican con menos bits que los símbolos que se ven pocas veces. Codifica todo el mensaje en un solo número.

- Compresión con pérdida: La compresión con pérdida es una compresión en la que se pierde parte de la información de la secuencia del mensaje original. Esto significa que las secuencias originales no pueden regenerarse a partir de la secuencia comprimida. La compresión con pérdida es la clase de métodos de codificación de datos que utiliza aproximaciones inexactas para representar el contenido. La tecnología de compresión con pérdida bien diseñada a menudo reduce significativamente el tamaño de los archivos antes de que el usuario final note la degradación.

# compresión sin perdidas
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