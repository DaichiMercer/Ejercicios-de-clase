# Ejercicios de clase · Teorema maestro 5/10/2026

El teorema maestro clásico estudia recurrencias de la forma T(n) = aT(n/b) + f(n). La muestra de cada ejercicio permite identificar cuántas llamadas se ejecutan, cuánto disminuye el tamaño y qué trabajo queda fuera de la recursión. Se analiza el peor caso. En matrices, n es el lado y se supone potencia de dos para mostrar la partición. Los signos + y − de los fragmentos de matrices representan operaciones elemento a elemento.

## 1. Par de puntos más cercanos

**¿Aplica el teorema maestro?** Sí, para la versión que mantiene las mitades ordenadas por Y.

```python
izquierda, derecha, corte = dividir_por_x(puntos)
dist_izq, lista_izq = resolver(izquierda)
dist_der, lista_der = resolver(derecha)
delta = min(dist_izq, dist_der)
orden_y = fusionar_por_y(lista_izq, lista_der)
return revisar_franja(orden_y, corte, delta), orden_y
```

Se ordena por X una vez al principio. Cada llamada resuelve dos mitades. Fusionarlas por Y y recorrer la franja cuesta Θ(n): por la separación mínima dentro de cada mitad, basta comparar cada punto con hasta siete sucesores en la franja. Con tres puntos o menos se comparan todos los pares en tiempo constante.

T(n) = 2T(n/2) + Θ(n). Como a = 2, b = 2 y f(n) = Θ(n), aplica el caso 2. **Tiempo total Θ(n log n)**, incluido el ordenamiento inicial.

## 2. Búsqueda en árbol binario de búsqueda

**¿Aplica el teorema maestro?** Depende de la forma del árbol. La propiedad de orden permite elegir una rama, pero por sí sola no garantiza que esa rama contenga la mitad de los nodos.

```python
if nodo is None or nodo.valor == clave:
    return nodo
if clave < nodo.valor:
    return buscar(nodo.izquierdo, clave)
return buscar(nodo.derecho, clave)
```

En un árbol perfecto, cada hijo tiene (n−1)/2 nodos. Con el cambio de tamaño m = n+1, la recurrencia tiene a = 1, b = 2 y trabajo constante. Aplica el caso 2 y el peor tiempo es Θ(log n). En un árbol balanceado de altura Θ(log n) se obtiene la misma cota por altura, incluso si los hijos tienen tamaños distintos.

En un árbol arbitrario la complejidad de peor caso es **Θ(h+1)**, con h medido en aristas. Si el árbol es una cadena, T(n) = T(n−1) + Θ(1): el teorema no aplica y buscar cuesta **Θ(n)** en el peor caso. Si la clave está en la raíz cuesta Θ(1).

## 3. Búsqueda binaria

**¿Aplica el teorema maestro?** Sí. En un arreglo ya ordenado se visita una sola mitad por llamada.

```python
if inicio > fin:
    return -1
medio = (inicio + fin) // 2
if datos[medio] == clave:
    return medio
if clave < datos[medio]:
    return buscar(datos, inicio, medio - 1, clave)
return buscar(datos, medio + 1, fin, clave)
```

Los índices delimitan el intervalo sin copiar elementos. Calcular el punto medio y decidir qué mitad conserva la clave cuesta Θ(1).

T(n) = T(n/2) + Θ(1). Con a = 1 y b = 2, n^(log₂ 1) = 1. Aplica el caso 2. **Peor caso Θ(log n)**. Si la primera comparación acierta, el tiempo es Θ(1).

## 4. Multiplicación recursiva de matrices

**¿Aplica el teorema maestro?** Sí, para la multiplicación clásica por bloques de dos matrices cuadradas de orden n.

```python
C11 = mult(A11, B11) + mult(A12, B21)
C12 = mult(A11, B12) + mult(A12, B22)
C21 = mult(A21, B11) + mult(A22, B21)
C22 = mult(A21, B12) + mult(A22, B22)
```

Cada línea calcula dos productos recursivos y suma dos bloques de lado n/2. Hay ocho productos en total. Las cuatro sumas procesan Θ(n²) entradas en conjunto. Para n = 1 se multiplican dos escalares.

T(n) = 8T(n/2) + Θ(n²). Como n^(log₂ 8) = n³ y las sumas tienen orden inferior en un factor polinómico, aplica el caso 1. **Tiempo Θ(n³)**.

## 5. Multiplicación de matrices por Strassen

**¿Aplica el teorema maestro?** Sí. Strassen calcula los cuatro bloques del resultado con siete productos recursivos.

```python
P1 = mult(A11 + A22, B11 + B22)
P2 = mult(A21 + A22, B11)
P3 = mult(A11, B12 - B22)
P4 = mult(A22, B21 - B11)
P5 = mult(A11 + A12, B22)
P6 = mult(A21 - A11, B11 + B12)
P7 = mult(A12 - A22, B21 + B22)
C11, C12 = P1 + P4 - P5 + P7, P3 + P5
C21, C22 = P2 + P4, P1 - P2 + P3 + P6
```

Aquí mult representa otra llamada a Strassen. Cada producto opera sobre bloques de lado n/2. Preparar sus operandos y combinar los siete resultados requiere un numero constante de sumas y restas de bloques, con trabajo total Θ(n²).

T(n) = 7T(n/2) + Θ(n²). Como log₂ 7 ≈ 2.807 y supera a 2, aplica el caso 1. **Tiempo Θ(n^(log₂ 7))**, con exponente aproximado 2.807.

## 6. Números de Fibonacci

**¿Aplica el teorema maestro?** No para la versión recursiva ingenua. Sus llamadas disminuyen n en cantidades fijas y generan subproblemas de tamaños diferentes.

```python
if n < 2:
    return n
return fibonacci(n - 1) + fibonacci(n - 2)
```

La recurrencia de tiempo es T(n) = T(n−1) + T(n−2) + Θ(1). Para contar las llamadas, C(0) = C(1) = 1 y C(n) = 1 + C(n−1) + C(n−2). De ahí se obtiene C(n) = 2F(n+1)−1, donde F es la sucesión de Fibonacci.

Como F(n) crece en proporción a φⁿ, con φ = (1+√5)/2 ≈ 1.618, el tiempo es **Θ(φⁿ)** bajo el modelo de costo constante por operación.
