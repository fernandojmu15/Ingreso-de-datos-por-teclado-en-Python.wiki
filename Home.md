**_Tarea_**
**_Nombre_**: Fernando Muñoz
**_Ciclo_**: 1
**_Fecha_**: 18/11/2022
**_Realice una investigación sobre: ¿Cómo ingresar datos por teclado en python?_**
Cuando trabajamos con la consola o el terminal, es muy común solicitar al usuario la introducción de información a través del teclado. En este post de 🐍 Desayunando con Python vamos a ver cómo realizar la entrada de datos por consola, tanto en Python 3.x como en Python 2.x.
Para pedir al usuario que introduzca algún dato a través del teclado, usaremos el método input(),ten en cuenta que la entrada es convertida SIEMPRE a un objeto de tipo str UTF-8. Por tanto, si lo que necesitamos es cualquier otro tipo, por ejemplo, un int, habrá que hacer la conversión correspondiente.
Sin embargo, en Python 2 las cosas eran un poco diferentes.
El método raw_input() es el equivalente al método input() de Python 3: Lee una línea de la entrada estándar y la devuelve como un objeto str, esta vez en ASCII.
Por el contrario, el método input() espera una expresión Python válida. ¿Esto que quiere decir? Pues que le puedes pasar un número pero también una expresión del tipo 2 + 3 * 5. input() se encarga de evaluar la entrada y procesarla correctamente. 

