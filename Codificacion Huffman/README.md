# Codificacion Huffman    27/10/26

**Nombre:** `Garcia Fernandez David`

Se codifican los 22 caracteres tal como aparecen escritos. El espacio entre palabras cuenta como un símbolo y aparece dos veces. La D mayúscula de David y la d minúscula tienen códigos distintos.

## Construcción del árbol

1. Se cuenta cuántas veces aparece cada símbolo y se crea una hoja con esa frecuencia.
2. Se toman los dos nodos de menor frecuencia y se unen en un nodo cuyo peso es la suma. Se repite hasta formar la raíz, que pesa 22.
3. Para resolver empates, las hojas se crean en orden de código Unicode y se elige primero el nodo creado antes. Al primer nodo extraído se le asigna la rama izquierda (0) y al segundo la derecha (1). El camino desde la raíz hasta cada hoja forma su código.

## Tabla de códigos

| Símbolo | Frecuencia | Código | Bits aportados |
|---|---:|---|---:|
| Espacio | 2 | `1100` | 8 |
| `D` | 1 | `0100` | 4 |
| `F` | 1 | `0101` | 4 |
| `G` | 1 | `0110` | 4 |
| `a` | 4 | `101` | 12 |
| `c` | 1 | `0111` | 4 |
| `d` | 2 | `1101` | 8 |
| `e` | 2 | `1110` | 8 |
| `i` | 2 | `1111` | 8 |
| `n` | 2 | `000` | 6 |
| `r` | 2 | `001` | 6 |
| `v` | 1 | `1000` | 4 |
| `z` | 1 | `1001` | 4 |
| **Total** | **22** | | **80** |

## Sustitución de los caracteres

Cada grupo de bits en esta tabla corresponde a un carácter. Los espacios visuales entre grupos solo ayudan a leerlos. Cada espacio del nombre sí se representa con su propio código binario.

| Parte del nombre | Códigos en orden |
|---|---|
| Garcia | `0110 101 001 0111 1111 101` |
| Espacio | `1100` |
| Fernandez | `0101 1110 001 000 101 000 1101 1110 1001` |
| Espacio | `1100` |
| David | `0100 101 1000 1111 1101` |

## Resultado

```text
01101010010111111110111000101111000100010100011011110100111000100101100011111101
```

La cadena ocupa **80 bits** de datos. Al recorrer el árbol con estos bits, emitir cada símbolo al llegar a su hoja y volver a la raíz, se recupera exactamente `Garcia Fernandez David`.
