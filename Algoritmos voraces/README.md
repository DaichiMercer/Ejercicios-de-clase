# Algoritmos voraces · Cambio en el cajero de un estacionamiento  14 o 20 de octubre 2026

## A. Cambio de 48 pesos con monedas de 1, 2, 5 y 10

**Estrategia en una frase.** Entrega siempre la moneda de mayor valor que quepa en el cambio pendiente.

| Moneda | Cantidad entregada | Cambio pendiente |
|---:|---:|---:|
| 10 pesos | 4 | 8 pesos |
| 5 pesos | 1 | 3 pesos |
| 2 pesos | 1 | 1 peso |
| 1 peso | 1 | 0 pesos |

El cajero entrega **7 monedas**: 10 + 10 + 10 + 10 + 5 + 2 + 1 = 48.

**¿Por qué es el minimo?** Para descartar seis monedas o menos, basta separar por cantidad de monedas de 10:

- Con cuatro monedas de 10 faltan 8 pesos. Ninguna pareja de monedas de 1, 2 o 5 suma 8, así que hacen falta al menos tres más.
- Con tres monedas de 10 faltan 18 pesos. Con las tres monedas restantes se pueden aportar como máximo 15.
- Con dos monedas de 10 o menos, el máximo que se alcanza con seis monedas es 10 + 10 + 5 + 5 + 5 + 5 = 40.

## B. Algoritmo general

Se recorren las denominaciones de mayor a menor. En cada paso se toma la máxima cantidad de esa moneda que cabe en el saldo. El cociente entero indica cuántas entregar y el residuo indica cuánto queda por cubrir. Las decisiones son definitivas: el algoritmo nunca retrocede para cambiar una moneda ya elegida.

```python
def cambio_voraz(cambio, monedas):
    entrega = []
    for D in sorted(monedas, reverse=True):
        cantidad, cambio = divmod(cambio, D)
        if cantidad:
            entrega.append((D, cantidad))
    return entrega, cambio
```

La muestra recibe un cambio entero no negativo y denominaciones enteras positivas con piezas ilimitadas. Devuelve los pares (denominación, cantidad) y el saldo pendiente. Con una moneda de valor 1 siempre puede completar el cambio.

## C. Cambio de 6 unidades con monedas de 1, 3 y 4

1. Elige 4 porque es la mayor moneda que cabe en 6. Quedan 2 unidades.
2. La moneda de 3 ya no cabe. Entrega dos monedas de 1 para completar el cambio.
3. La selección voraz es **4 + 1 + 1**, que usa **3 monedas**.

A mano se obtiene **3 + 3 = 6**, que usa **2 monedas**. Es el minimo porque ninguna moneda vale 6. Al tomar el 4, la decisión local impide llegar a la combinación de dos monedas de 3.
