etiqueta = input("Ingrese la etiqueta de rastreo: ")

En esta parte el programa le pide al usuario que ingrese una etiqueta de rastreo usando la función input().

if etiqueta == "" or etiqueta is None:
    print("Error: etiqueta vacía")

Aquí se comprueba que la entrada no esté vacía para evitar errores en el procesamiento de los datos.
else:

    inicio = etiqueta.find("-") + 1

    fin = etiqueta.rfind("-")

En esta sección se localizan los guiones dentro de la cadena para detectar dónde inicia y termina la categoría.
   
    categoria = etiqueta[inicio:fin]

Se utiliza slicing para cortar únicamente la parte central del código, que corresponde a la categoría del paquete.
   
    print("Categoría:", categoria)

Después de extraer la categoría, el programa la imprime en pantalla para mostrar el resultado obtenido.
   
    ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"
En esta parte se utiliza un operador ternario para determinar si la ruta es local o internacional dependiendo de las siglas de lo que seria país

    print(ruta)
Para terminar, el programa muestra el tipo de ruta correspondiente según la validación realizada.