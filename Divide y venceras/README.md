# Ordenamiento por merge sort recursivo  5/10/26

Merge sort ordena una lista dividiéndola en dos mitades. Cada llamada recursiva devuelve su mitad ordenada. Después, la función fusiona ambas mitades para obtener una sola lista en orden.

## Muestra del algoritmo en Python

```python
def merge_sort(datos):
    if len(datos) <= 1:
        return datos

    medio = len(datos) // 2
    izquierda = merge_sort(datos[:medio])
    derecha = merge_sort(datos[medio:])
    return fusionar(izquierda, derecha)
```

**El caso base** es una lista vacía o de un solo elemento. Ya está ordenada, así que la llamada puede regresar inmediatamente. Esto detiene la división y permite que las llamadas anteriores empiecen a fusionar sus resultados.

## Ejemplo paso a paso

| Etapa | Qué ocurre con la lista |
|---|---|
| Dividir | `[8, 3, 6, 2]` se separa en `[8, 3]` y `[6, 2]`. |
| Ordenar la izquierda | `[8, 3]` se divide en `[8]` y `[3]`. Ambos llegan al caso base. Al fusionarlos se obtiene `[3, 8]`. |
| Ordenar la derecha | `[6, 2]` se divide en `[6]` y `[2]`. Al fusionarlos se obtiene `[2, 6]`. |
| Fusionar el resultado | Se combinan `[3, 8]` y `[2, 6]` para obtener `[2, 3, 6, 8]`. |

### ¿Cómo funciona la última fusión?

Se mantiene una posición en cada mitad. Como ambas ya están ordenadas, el menor elemento pendiente debe estar al frente de alguna de las dos. En cada comparacion se copia el menor y se avanza solo en la mitad de donde salió.

1. Se comparan **3 y 2**. Sale 2 de la derecha. El 3 sigue pendiente.
2. Se comparan **3 y 6**. Sale 3 de la izquierda.
3. Se comparan **8 y 6**. Sale 6 de la derecha.
4. La derecha se agotó. Se copia el 8 restante. El resultado es **[2, 3, 6, 8]**.

## Complejidad

Para n elementos hay aproximadamente log₂ n niveles de división, porque el tamaño se reduce a la mitad en cada llamada. En cada nivel, las fusiones recorren en conjunto los n elementos. Por tanto, el tiempo es **Θ(n log n)**. La versión que construye listas para fusionarlas utiliza **Θ(n) de espacio auxiliar máximo**.
