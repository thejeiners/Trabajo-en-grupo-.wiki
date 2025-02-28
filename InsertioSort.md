El ordenamiento por inserción tiene la siguiente eficiencia en términos de complejidad.

1. Mejor caso (Ω(n))

Ocurre cuando el arreglo ya está ordenado.

Solo se realizan n - 1 comparaciones y casi ninguna operación de intercambio.

Eficiencia: Ω(n) (lineal).


2. Caso promedio (Θ(n²))

Sucede cuando los elementos están en un orden aleatorio.

Cada elemento se compara e intercambia en promedio n/2 veces.

Eficiencia: Θ(n²) (cuadrática).


3. Peor caso (O(n²))

Ocurre cuando el arreglo está en orden inverso.

Cada elemento debe compararse e intercambiarse con todos los anteriores.

Eficiencia: O(n²) (cuadrática).


Comparación con otros algoritmos

Es más eficiente que burbuja en la mayoría de los casos.

Para listas pequeñas o casi ordenadas, es más rápido que QuickSort o MergeSort debido a su simplicidad y baja sobrecarga.


Complejidad espacial

O(1) (constante), porque solo usa unas pocas variables adicionales.


Conclusión

El ordenamiento por inserción es eficiente para listas pequeñas o casi ordenadas, pero para listas grandes es poco óptimo.