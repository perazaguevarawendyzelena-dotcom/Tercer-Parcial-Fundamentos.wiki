for numero in range(1, 51):

En esta parte se utilizamos un ciclo for con range(1, 51) para recorrer los registros desde el 1 hasta el 50

if numero % 3 == 0:
    continue

Aquí utilizamos el operador % para verificar si el número es múltiplo de 3. Si se cumple la condición, continue salta ese registro

if numero == 42:
    print("Amenaza de seguridad detectada")
    break

En esta sección verificamos si el número es igual a 42. Si ocurre, el programa muestra un mensaje de alerta y utiliza break para detener completamente el proceso

print(f"Procesando registro ID: {numero}")

Para terminar, el programa imprime los registros válidos utilizando un f-string para mostrar el número correspondiente
