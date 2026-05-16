from decimal import Decimal, InvalidOperation

total = Decimal("0")
while True:
    try:
        precio = Decimal(input("Ingresa el precio del producto"))
        if precio == Decimal("0"):
            break
        total += precio
    except ValueError:
        print("Advertencia: Dato invalido")
    except InvalidOperation:
        print("Advertencia: El valor proporcionado no es un dato válido")
print(f"Suma total de precios: ${total}")

En este ejercicio se utiliza la clase Decimal de módulo decimal, se entra a un bucle infinito hasta que el usuario ingrese 0, se utiliza ValueError e InalidOperation para mostrar un error si el usuario ingresa texto en lugar de un número. Finalmente se muestra todo el tota acumulado utilizando un f-string.
