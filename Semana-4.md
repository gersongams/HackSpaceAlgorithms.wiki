# Dividir y Conquistar

En la última parte vimos algunos algoritmos como QuickSort y MergeSort que aplicaban un paradigma llamado dividir y conquistar, ahora entraremos en detalle de como diseñar algoritmos usando esta metología para poder resolver problemas.

Vimos que algunos algoritmos como BubbleSort e InsertionSort tienen tiempos muy malos cuando la entrada de datos es muy grande, pero cuando usamos MergeSort y QuickSort pudimos reducir la complejidad, pero ¿De qué trata este paradigma?.

En el enfoque de dividir y conquistar , es dividir un problema en problemas más pequeños, luego los problemas más pequeños se resuelven de forma independiente, y finalmente las soluciones de problemas más pequeños se combinan en una solución para el gran problema.

En general, los algoritmos de división y conquista tienen tres partes:

* Dividir el problema en una serie de sub-problemas que son instancias más pequeñas del mismo problema.

* Conquistar los sub-problemas resolviéndolos recursivamente. Si son lo suficientemente pequeños, resuelva los sub-problemas como casos base.

* Combinar las soluciones a los sub-problemas en la solución para el problema original.

Pero este método no es del todo tan bueno como suena, ya que tiene algunas falencias ya que hace uso de llamadas recursivas lo que significa que hace uso de una mayor cantidad de memoria.

<p align="center"> 
<img src="https://ka-perseus-images.s3.amazonaws.com/98c02634ee7f970a6bfb0812cc1495bacb462282.png">
</p>

## Ejemplos del uso de Dividir y Conquistar

### 1. Encuentra un elemento pico

Dada una matriz de enteros. Encuentre un elemento pico en él. Un elemento es un pico si NO es más pequeño que sus vecinos. Para elementos extremos, debemos considerar solo un vecino.Por ejemplo, para la matriz de entrada {5, 10, 20, 15}, 20 es el único elemento pico. Para la matriz de entrada {10, 20, 15, 2, 23, 90, 67}, hay dos elementos de pico: 20 y 90. Tenga en cuenta que debemos devolver cualquier elemento de pico.

Los siguientes casos de esquina dan una mejor idea del problema. 
1. Si la matriz de entrada se ordena en orden estrictamente creciente, el último elemento siempre es un elemento de pico. Por ejemplo, 50 es el elemento pico en {10, 20, 30, 40, 50}. 
2. Si la matriz de entrada se clasifica en orden estrictamente decreciente, el primer elemento siempre es un elemento de pico. 100 es el elemento pico en {100, 80, 60, 50, 20}. 
3. Si todos los elementos de la matriz de entrada son iguales, cada elemento es un elemento de pico.

### Implementación

[codigo](https://ideone.com/VV41mR)

```c++
#include <iostream>
#include <vector>

using namespace std;
 
// Funcion que retorna el indice del elemento pico de manera recursiva
int encuentraPicoDivide(vector<int>& arr, int low, int high, int n)
{
    // Hallamos el elemento del medio
    int mid = low + (high - low)/2;  /* (low + high)/2 */

    // Compara el elemento del medio con sus vecinos (si es que existen)
    if ((mid == 0 || arr[mid-1] <= arr[mid]) && (mid == n-1 || arr[mid+1] <= arr[mid]))
        return mid;

    // Si el elemento del medio no es pico y su vecino izquierdo es mayor
    // que este entonces la mitad izquierda debe tener un elemento pico
    else if (mid > 0 && arr[mid-1] > arr[mid])
        return encuentraPicoDivide(arr, low, (mid -1), n);

    // Si el elemento del medio no es pico y su vecino derecho es mayor
    // que este entonces la mitad derecha debe tener un elemento pico
    else return encuentraPicoDivide(arr, (mid + 1), high, n);
}

// Funcion que encuentra el pico
int encuentraPico(vector<int>& arr, int n)
{
    return encuentraPicoDivide(arr, 0, n-1, n);
}
 
int main()
{
    vector<int> arr {1, 3, 20, 4, 1, 0};
    int n = arr.size();
    cout << "El indice del pico es: "<< encuentraPico(arr,n) << endl;
    return 0;
}
```

### 2. Hallar la cantidad de ceros en un array

Dada un vector de 1s y 0s que tiene todos los 1s primero seguidos por todos los 0s. Encuentra el número de 0. Cuenta el número de ceros en el vector dada.

Una solución simple es recorrer el vector. Tan pronto como encontremos un 0, volvemos n - index del primer 0. Aquí n es el número de elementos en el vector de entrada. La complejidad del tiempo de esta solución sería O(n) (`lento`).

Como el vecotr de entrada está ordenada, podemos usar la Búsqueda binaria para encontrar la primera aparición de 0. Una vez que tenemos el índice del primer elemento, podemos devolver el recuento como n - índice del primer cero.

### Implementación

[codigo](https://ideone.com/DEwFjC)

```c++
#include <iostream>
#include <vector>

using namespace std;
 
// Si 0 esta presente en el vector arr[] entonces retorna el indice
// de la primera ocurrencia de 0 en el arr[low..high] en caso contrario retorna -1
int encuentraPrimerCero(vector<int>& arr, int low, int high)
{
    if (high >= low)
    {
        // Check if mid element is first 0
        int mid = low + (high - low)/2;
        if (( mid == 0 || arr[mid-1] == 1) && arr[mid] == 0)
            return mid;
 
        if (arr[mid] == 1)  // If mid element is not 0
            return encuentraPrimerCero(arr, (mid + 1), high);
        else  // If mid element is 0, but not first 0
            return encuentraPrimerCero(arr, low, (mid -1));
    }
    return -1;
}

// Funcion que retorna la cantidad de ceros
int cuentaCeros(vector<int>& arr, int n)
{
    // Encuentra el indice del primer cero en el vector
    int primer = encuentraPrimerCero(arr, 0, n-1);
 
    // Si 0 no esta presente retorna 0
    if (primer == -1)
        return 0;
 
    return (n - primer);
}
 
int main()
{
    vector<int> arr {1, 1, 1, 0, 0, 0, 0, 0};
    int n = arr.size();
    cout << "La cantidad de ceros es: "<< cuentaCeros(arr,n) << endl;
    return 0;
}
```

