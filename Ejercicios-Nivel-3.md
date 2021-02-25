## Ejercicios con Matrices

42.-Crear una matriz de 3×3 con los números del 1 al 9. Mostrar por pantalla, tal como aparece en la matriz.

43.-Crear una matriz de 5 filas y n columnas (se pide al usuario). Rellenarlo con números aleatorios entre 0 y 10.

44.-Crear dos matrices de nxn y sumar sus valores, los resultados se deben almacenar en otra matriz. Los valores y la longitud, &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;serán insertados por el usuario. Mostrar las matrices originales y el resultado.

<pre>
   0 1 3     1 2 3     1 3 6
   4 4 4  +  5 5 5  =  9 9 9
   1 2 3     1 1 1     2 3 4
</pre>

45) Nos piden crear una matriz de 4×4 de números enteros que inicialmente esta vacía, nos piden hacer un menú con estas opciones:

* Rellenar TODA la matriz de números, debes pedírselo al usuario.
* Suma de una fila que se pedirá al usuario (controlar que elija una correcta)
* Suma de una columna que se pedirá al usuario (controlar que elija una correcta)
* Sumar la diagonal principal (ver ejemplo)
* Sumar la diagonal inversa (ver ejemplo)
* La media de todos los valores de la matriz

   IMPORTANTE: hasta que no se haga la primera opción, el resto de opciones no se deberán de ejecutar, simplemente mostrar un mensaje donde diga que debes rellenar la matriz.

  [VER GRAFICO](https://www.discoduroderoer.es/ejercicios-propuestos-y-resueltos-matrices-de-java/)

46.-Generar una matriz de 3×3 con números aleatorios sin repetirse.

47.-Dada la matriz anterior, realizar la suma de una columna o fila aleatoria
    (tanto la elección de la fila o columna, como de &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elegir si elegir una columna o fila)

48.-Nos piden que implementemos el software para una máquina expendedora de golosinas.
   Cada golosina tiene un nombre y &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;un precio para ahorrar tiempo, os paso los datos que tendrá a continuación (copiar y pegar):

<pre>
   -------COPIAR Y PEGAR ESTO-------

   String[][] nombresGolosinas = {
 
            {"KitKat", "Chicles de fresa", "Lacasitos", "Palotes"},
 
            {"Kinder Bueno", "Bolsa variada Haribo", "Chetoos", "Twix"},
 
            {"Kinder Bueno", "M&M'S", "Papa Delta", "Chicles de menta"},
 
            {"Lacasitos", "Crunch", "Milkybar", "KitKat"}};

   double[][] precio = {
 
              {1.1, 0.8, 1.5, 0.9},
 
              {1.8, 1, 1.2, 1},
 
              {1.8, 1.3, 1.2, 0.8},
 
              {1.5, 1.1, 1.1, 1.1}};


   -------COPIAR Y PEGAR ESTO-------
</pre>
también tendrán una cantidad inicial, que en principio será de 5.

Tendremos un pequeño menú con las siguientes opciones:

1.   Pedir golosina: pedirá la posición de la golosina que quiera. Esta máquina tiene golosinas en cada posición, 
                     identificados por su fila y columna, que será lo que introduzca el usuario al pedir una golosina, 
                    por ejemplo si el usuario teclea 20 significa que está pidiendo la golosina que está en la fila 2 columna 0. 
                    Cuando no haya más golosinas se le indicará al usuario. Solo puede pedir una golosina y supondremos que el usuario siempre tiene dinero al elegir. 
                     Recuerda de disminuir la cantidad la pedir.

2.  Mostrar golosinas: mostrara todas las golosinas disponibles. Mostrará el código que debe introducir el usuario, el nombre y el precio. La cantidad no se mostrará.

3.   Rellenar golosinas: esta es una función exclusiva de un técnico por lo que nos pedirá una contraseña, si el usuario escribe “MaquinaExpendedora2017” le pedirá la posición de la golosina y la cantidad.

4.   Apagar maquina: sale del programa, antes de salir mostrara las ventas totales durante la ejecución del programa.
  
     El programa debe ser modularizado, es decir, todas las funciones que veas que sean necesarias debes crearlas, así como todas aquellas acciones que veas que se repitan. Piensa que funciones pueden ser.

    Las funciones deben ser lo más genéricas posibles.

    No se deben utilizar POO para este ejercicio.

49.-Vamos a realizar el típico juego del 3 en raya, donde habrá dos jugadores que tengan que hacer el 3 en raya, los signos &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;serán el X y el O, cuando haya una posición vacía habrá un –

  1. El tablero de juego, será una matriz de 3×3 de char.

  2. El juego termina cuando uno de los jugadores hace 3 en raya o si no hay más posiciones que poner.

  3. El juego debe pedir las posiciones donde el jugador actual quiera poner su marca, esta debe ser validada y por supuesto que no haya una marca ya puesta.

    Realízalo de forma modular, como en el anterior, puedes reutilizar funciones o crear nuevas versiones de ellas.

50.-Crea dos arrays multidimensionales de 2×3 y rellenalos como quieras(números aleatorios, por teclado o definido al crear el &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array).

Haz un método que sume los arrays multidimensionales, es decir, la posición 0, 0 del array1 con la posición del array2 y así sucesivamente, este método no debe devolver nada, haciendo que deba pasarse el array multidimensional de suma como parámetro.
Muestra el contenido de cada array multidimensional.

51.-Queremos realizar una encuesta a 10 personas, en esta encuesta indicaremos el sexo (1=masculino, 2=femenino), si trabaja (1=si trabaja, 2= no trabaja) 
    y su sueldo (si tiene un trabajo, sino sera un cero) estará entre 600 y 2000 (valor entero).
    Los valores pueden ser generados aleatoriamente. Calcula y muestra lo siguiente:

  1. Porcentaje de hombres (tengan o no trabajo).
  2. Porcentaje de mujeres (tengan o no trabajo).
  3. Porcentaje de hombres que trabajan.
  4. Porcentaje de mujeres que trabajan.
  5. El sueldo promedio de las hombres que trabajan.
  6. EL sueldo promedio de las mujeres que trabajan.
  7. Usa todos los métodos que veas necesarios, piensa que es aquello que se repite o que puede ser mejor tenerlo por separado

52.-Sea M una matriz de enteros de “n” filas por “m” columnas, ambas positivas y menores que 10.
   Realice un programa en C# &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;que permita: 
   1.  Solicitar el ingreso de n y m, según las restricciones indicadas. 
   2.  Ingresar cada uno de los valores de la matriz. 
   3.  Mostrar, para cada fila, la suma de sus valores, y el menor valor almacenado. 
   4.  Mostrar, para cada columna, el promedio de sus valores y el mayor valor. 
   5.  El mayor valor almacenado en toda la Matriz, indicando en que fila y columna se encuentra

53.-Elabore un programa en C# que lea una matriz de m X n (m y n son valores positivos menores a 10) y la escriba poniendo &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;las columnas como renglones y los renglones como columnas.Por ejemplo:  Si  el  usuario  ingresó  como  valores  de  m=3  y  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n=5,  y  para  cada  celda  de  la  matriz  lo siguiente:

<pre>
  EJEMPLO DE MATRIZ:

    4 7 1 3 5 
    2 0 6 9 7 
    3 1 2 6 4 

  EJEMPLO DE MATRIZ TRANSPUESTA:

    4 2 3 
    7 0 1 
    1 6 2 
    3 9 6 
    5 7 4
</pre>

54.-Haga  un  programa  en  C#  que  calcule  la  suma  del  triángulo  inferior  más  el  triángulo superior de una matriz cuadrada de &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n X n (2 ≤ n ≤ 50), dejando el resultado en el triángulo inferior de otra matriz cuadrada de dimensión n X n. 
    La matriz &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;resultante tendrá 0 en la diagonal y en el triángulo superior

<pre>
EJEMPLO DE MATRIZ:

    5  7  8  9  10 
    1  6  4  5  6 
    2  3  9  2  3 
    4  5  6  4  1 
    7  8  9  3  10 

EJEMPLO DE MATRIZ RESULTANTE:

    0   0   0  0  0 
    8   0   0  0  0 
    10  7   0  0  0 
    13  10  8  0  0 
    17  14  12 11 0
</pre>

55.-Se tiene la siguiente información:
Nombres de 4 operarios.
Ingresos en concepto de sueldo, cobrado por cada operario, en los últimos 3 meses. Realizar un programa para:
  1. Realizar el ingreso de la información mencionada.
  2. Generar un vector que contenga el ingreso acumulado en sueldos en los últimos 3 meses para cada operario.
  3. Mostrar por pantalla el total pagado en sueldos a todos los operarios en los últimos 3 meses.
  4. Obtener el nombre del operario que tuvo el mayor ingreso acumulado

Esta es la impresión que debe de mostrar el sistema:

Ingrese el nombre el operario 1:Luisito
Ingrese el apellido del operario 1:Buendia
Ingrese sueldo 1:45
Ingrese sueldo 2:68
Ingrese sueldo 3:25

Ingrese el nombre el operario 2:Pamelita
Ingrese el apellido del operario 2:Martinez
Ingrese sueldo 1:56
Ingrese sueldo 2:78
Ingrese sueldo 3:35

Ingrese el nombre el operario 3:Claudia
Ingrese el apellido del operario 3:Monterrosa
Ingrese sueldo 1:150
Ingrese sueldo 2:125
Ingrese sueldo 3:175

Ingrese el nombre el operario 4:Gabriela
Ingrese el apellido del operario 4:Belen
Ingrese sueldo 1:150
Ingrese sueldo 2:185
Ingrese sueldo 3:200

<pre>
----Estadística de Sueldos----
Total de sueldos pagados por Operario
Luisito Buendia --- 138
Pamelita Martinez --- 169
Claudia Monterrosa --- 450
Gabriela Belen --- 535
El operario con mayor sueldo es Gabriela Belen  que tiene un sueldo de 535
</pre>

