Ejercicio 1:
etiqueta = input("Ingrese la etiqueta de rastreo(año, categoría, país)")
if not etiqueta:
    print("Error: entrada vacía")
    exit()

primer_guion = etiqueta.find("-")
segundo_guion = etiqueta.find("-", primer_guion + 1)
categoria = etiqueta[primer_guion + 1 : segundo_guion]
print(categoria)

siglas_finales = etiqueta.endswith("SV")
caso = "Ruta local" if siglas_finales else "Ruta internacional"
print(caso)

En este ejercicio se le pide al usuario que ingrese la etiqueta de rastreo(año, categoría, país), el if not se utiliza para evaluar si el usuario no ingresa ningún texto este muestre un error de entrada vacía y se salga automáticamente del programa.
Se utiliza find() para el primer y segundo guion que son puntos de referencia para encontrar la sección central, el +1 en segundo_guion se utiliza para decirle al programa que no busque el mismo guion.
Al igual en categoria, se le agrega un +1 a primer_guion para indicarle que inicie desde la primer letra después del guion y no desde el guion en si.