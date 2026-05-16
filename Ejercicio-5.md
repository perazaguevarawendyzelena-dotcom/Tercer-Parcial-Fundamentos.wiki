nombre_completo = input("Ingrese su nombre y apellido: ")

En esta parte el programa solicitamos al usuario que ingrese su nombre completo utilizando la función input()

lista_nombres = nombre_completo.split()

Aquí utilizamos el método .split() para dividir el nombre completo en una lista separada por palabras

lista_invertida = lista_nombres[::-1]

En esta sección utilizamos slicing con paso negativo [::-1] para invertir el orden de la lista y mostrar primero el apellido

for palabra in lista_invertida:

Este primer ciclo for recorre cada palabra de la lista invertida

for letra in palabra:

En este segundo for recorre letra por letra cada palabra de la lista

print(letra, end=".")

Aqui imprimimos cada letra seguida de un punto para crear el formato solicitado.

print()

Para terminar, print() se utiliza para realizar un salto de línea y separar visualmente el apellido del nombre
