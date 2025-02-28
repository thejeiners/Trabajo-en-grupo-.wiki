1. #Ordenamiento por método burbuja

Un ordenamiento burbuja se considera frecuentemente como el método de ordenamiento más ineficiente ya que debe intercambiar ítems antes de que se conozca su ubicación final. Estas operaciones de intercambio “desperdiciadas” son muy costosas. Sin embargo, debido a que el ordenamiento burbuja hace pasadas por toda la parte no ordenada de la lista, tiene la capacidad de hacer algo que la mayoría de los algoritmos de ordenamiento no pueden. En particular, si durante una pasada no hubo intercambios, entonces sabemos que la lista ya debe estar ordenada. Un ordenamiento burbuja se puede modificar para detenerse anticipadamente si encuentra que la lista ya ha sido ordenada. Esto significa que para las listas que requieran sólo unas pocas pasadas, un ordenamiento burbuja puede tener la ventaja de reconocer que la lista ya está ordenada y se detendrá. Esta modificación se conoce como ordenamiento de burbuja corto.

1. Mejor caso (Ω(n))

Ocurre cuando el arreglo ya está ordenado.

Solo se realizan n - 1 comparaciones, sin intercambios.

Eficiencia: Ω(n) (lineal).


2. Caso promedio (Θ(n²))

Ocurre cuando los elementos están en un orden aleatorio.

Se realizan n(n-1)/2 comparaciones y aproximadamente la misma cantidad de intercambios.

Eficiencia: Θ(n²) (cuadrática).


3. Peor caso (O(n²))

Sucede cuando el arreglo está en orden inverso.

Cada elemento se compara con todos los anteriores e intercambia posiciones en cada iteración.

Eficiencia: O(n²) (cuadrática).


Complejidad espacial

O(1) (constante), ya que solo usa unas pocas variables adicionales.




***












