nombres = input("Escriba su nombre completo(nombre y apellido)")
lista_nombre = nombres.split()
invertir_orden = lista_nombre[::-1]
for nombre in invertir_orden:
    for letras in nombre:
        print(letras, end=".")
    print()

Se pide al usuario que ingrese su nombre completo, ese nombre se convierte en una lista palabra por palabra con el split(), se invierte el orden con el slicing negativo[::-1].
Se utiliza un for para recorrer desde el apellido hasta el nombre y se anida otro for para recorrer cada letra de cada palabra, se hace un print con el parámetro end="." para dar un salto de linea, el segundo print vacío dentro del primer for esta identado lo cual hace que se ejecute cada vez que recorre una letra haciendo un salto de línea respectivo. 