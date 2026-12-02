# Programacion dinamica · Problema del cambio    5/11/26

El ejercicio pide entregar exactamente **6 pesos** con el menor número de monedas posible. Hay piezas ilimitadas de **1, 3 y 4 pesos**.

## Cómo se construye la tabla

Sea `minimo[D]` la menor cantidad de monedas para formar el monto `D`. El caso base es `minimo[0] = 0`. Para cada monto, probamos cada moneda que cabe como última pieza. Si elegimos una moneda de 3, por ejemplo, falta cubrir `D - 3` pesos. El costo de esa opción es `1 + minimo[D - 3]`.

Calculamos los montos de menor a mayor para que el resultado de cada resto ya esté disponible. En cada fila, las tres columnas centrales indican cuántas monedas se usarían en total con esa elección final. El guion indica que la moneda excede el monto.

| Monto | Última de 1 | Última de 3 | Última de 4 | Mínimo de monedas | Una combinación óptima |
|---:|---:|---:|---:|---:|---|
| 0 | — | — | — | 0 | Sin monedas |
| 1 | 1 | — | — | 1 | 1 |
| 2 | 2 | — | — | 2 | 1 + 1 |
| 3 | 3 | 1 | — | 1 | 3 |
| 4 | 2 | 2 | 1 | 1 | 4 |
| 5 | 2 | 3 | 2 | 2 | 4 + 1 |
| 6 | 3 | 2 | 3 | **2** | **3 + 3** |

## Muestra en Python

```python
def cambio_minimo(monto, monedas):
    minimo = [0] + [float("inf")] * monto
    ultima = [0] * (monto + 1)

    for D in range(1, monto + 1):
        for DM in monedas:
            if DM <= D and minimo[D - DM] + 1 < minimo[D]:
                minimo[D] = minimo[D - DM] + 1
                ultima[D] = DM

    return minimo, ultima
```

Con `cambio_minimo(6, [1, 3, 4])`, la primera lista da los mínimos de cada monto: `[0, 1, 2, 1, 1, 2, 2]`. La segunda guarda la última moneda elegida. En el monto 6 indica una moneda de 3. Al restarla llegamos al monto 3, donde indica otra de 3. El resto llega a cero y se recupera la entrega **3 + 3**.

## ¿Por qué es óptima la respuesta?

Toda combinación para un monto positivo termina con alguna moneda de 1, 3 o 4 pesos. Al quitar esa moneda queda un monto menor. Si se pudiera cubrir ese resto con menos monedas, también se podría mejorar la combinación completa. Por eso basta probar todas las últimas monedas que caben y conservar la opción que usa menos piezas.

Para los 6 pesos hay además una comprobación directa. Una sola moneda no alcanza el monto exacto porque ninguna vale 6. Dos sí bastan, pues **3 + 3 = 6**. Por lo tanto, **dos monedas es el mínimo posible**.
