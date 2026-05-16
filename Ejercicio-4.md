for rango in range(1, 51):
    if rango == 42:
        break
    if rango % 3 == 0:
        continue
    else:
        print(f"Procesando registro ID: {rango}")

En este ejercicio se recorre un rango de números desde el 1 al 51(Ya que no toma en cuenta ese ultimo dato), si el rango es igual a 42 el recorrido se corta de una, pero el 42 también es múltiplo de 3; por lo que si esa condición fuese después del módulo de 3 que se utiliza para saber los múltiplos de 3, el programa ignoraría completamente el 42 y no entraría en el break, finalmente se utiliza una f-string para mostrar los datos. 