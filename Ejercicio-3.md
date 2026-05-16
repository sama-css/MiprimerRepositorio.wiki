lista_temperaturas = []
i = 0
while i < 5:
    temperaturas = int(input("Ingrese 5 temperaturas"))
    lista_temperaturas.append(temperaturas)
    i += 1
for temperatura in lista_temperaturas:
    match temperatura:
        case 0:
            print("Alerta: punto de congelación")
        case 100:
            print("Alerta: punto de ebullición")
        case _:
            print(
                "Estado: Estable"
                if temperatura >= 10 and temperatura <= 30
                else "Estado: Crítico"
            )

Se crea una lista vacía donde se guardaran las diferentes temperaturas, se entra a un bucle que no se romperá hasta que i sea igual o mayor a 5, en el bucle se le solicita al usuario ingresar 5 temperaturas y estas se agregan a la lista vacía que definimos anteriormente, se usa el match case para los casos solicitados y un operador ternario para el caso especial el cual nos dice que si la temperatura esta entre 10 y 30 grados esta en un estado estable aso contrario sería estado crítico.