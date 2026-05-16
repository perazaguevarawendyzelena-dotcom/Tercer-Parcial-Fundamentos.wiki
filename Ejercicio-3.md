temperaturas = []
En esta línea se creamos una lista vacía llamada temperaturas para guardar las lecturas ingresadas por el usuario

for i in range(5):
Aquí utilizamos un ciclo for con range(5) para solicitar exactamente cinco temperaturas

temp = int(input(f"Ingrese la temperatura #{i+1}: "))
Aqui el programa solicita al usuario una temperatura y la convierte a número entero usando int().

temperaturas.append(temp)
En esta parte se agregara cada temperatura ingresada a la lista utilizando el método .append()

for temperatura in temperaturas:
Aquí se recorre la lista de temperaturas para analizar cada valor almacenado

match temperatura:
En esta línea se utiliza la estructura match-case para evaluar diferentes casos según el valor de la temperatura

case 0:
    print("Alerta: Punto de Congelación")
Si la temperatura es igual a 0, el programa mostrara una alerta indicando el punto de congelación

case 100:
    print("Alerta: Punto de Ebullición")
Si la temperatura es igual a 100, el programa muestra una alerta indicando el punto de ebullición

case _:
El guion bajo aqui _ representa el caso por defecto dentro de match-case, es decir, cualquier valor diferente de 0 o 100

estado = "Estado: Estable" if 10 <= temperatura <= 30 else "Estado: Crítico"
Aquí utilizamos un operador ternario para determinar si la temperatura está en un rango estable entre 10 y 30 grados o si es crítica

print(estado)
Finalmente, aqui el programa imprime el estado correspondiente según la evaluación realizada

