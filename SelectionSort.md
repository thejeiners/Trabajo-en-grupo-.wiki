El ordenamiento por selección (Selection Sort) tiene la siguiente complejidad temporal en notación Big O.
1. Mejor caso (Ω(n²))

Ocurre cuando el arreglo ya está ordenado.

Aún se realizan n(n-1)/2 comparaciones, ya que el algoritmo siempre busca el mínimo en cada iteración.

Eficiencia: Ω(n²) (cuadrática).


2. Caso promedio (Θ(n²))

Sucede cuando los elementos están en un orden aleatorio.

Se realizan n(n-1)/2 comparaciones y n intercambios (uno por iteración).

Eficiencia: Θ(n²) (cuadrática).


3. Peor caso (O(n²))

Se da cuando el arreglo está en orden inverso.

Igual que en el caso promedio, se realizan n(n-1)/2 comparaciones.

Eficiencia: O(n²) (cuadrática).


Complejidad espacial

O(1) (constante), porque el algoritmo solo usa unas pocas variables adicionales y ordena la lista en su lugar.

***


Conclusión

El Selection Sort es ineficiente para listas grandes debido a su complejidad O(n²) en todos los casos.

Ventajas: Hace menos intercambios que el Bubble Sort.

Desventajas: Sigue siendo más lento que algoritmos eficientes como QuickSort (O(n log n)) o MergeSort (O(n log n)).

Útil en listas pequeñas o cuando los intercambios son costosos, ya que realiza solo n intercambios en total.

