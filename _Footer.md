//LOS ULTIMOS CAMBIOS REALIZADOS Y SUBIDOS EN LA MASTER, LOS HA SUBIDO YERAY PERO LO HEMOS HECHO ENTRE LOS DOS, LA WIKI TAMBIÉN.

CODIGO DEL PROGRAMA:

Mediante el menú implementado en el juego, el jugador puede elegir diferentes modos así como jugadores que quieran participar o volver para atrás para cambiar de modo o dificultad.

Este juego creado y programado en C, tiene diferentes ficheros y librerías para poder tener un programa ordenado en el cual se diferencien bien las diferentes funciones y no se encuentre todo programado en un mismo archivo.

Se han creado ficheros aparte desde los cuales se leen los laberintos, todo  esto para optimizar el código y delegar las funciones de los ficheros que hemos aprendido durante el curso.

-Mediante la librería menu1.h podemos encontrar las siguientes funciones:

void modomenu(int a)
void Menu(int a), esta última con el objetivo de corregir el problema del "goto".

La función modomenu deja que el jugador elija el nivel o el tipo de dificultad a la cual se quiera enfrentar. Fácil, intermedio, difícil, competición y extremo.

-Mediante la librería lab.h podemos encontrar las siguientes funciones:
void ModoFacil (int a, int b)
void ModoMedio (int a, int b)
void ModoDificil (int a, int b)
void ModoExtremo (int a, int b)
void RecorrerLab (a[][])

Mediante las 4 primeras funciones dependiendo lo elegido en el menú por el usuario, se imprimirá un diferente laberinto y por tanto con dificultades diferentes. La a y la b indican el tamaño de la matriz que irá aumentando según la dificultad desde una matriz 20x20 hasta una 100x100.

La ultima función implementada en las 4 primeras, permite imprimir un rango de visión limitado donde el jugador puede ver un máximo de 7 casillas en todas sus direcciones del jugador y el movimiento del mismo mediante las techas a(izquierda),w(arriba),s(abajo),d(derecha) las cuales dirigen al jugador a la salida.

-Mediante la librería ficheros.h podemos encontrar las siguientes funciones:

void historia (int a)

Mediante esta función el programa te cuenta la historia por la cual realizas este laberinto para tener una trama y que el juego se haga mas divertido. Esta librería ha sido implementada para no tener que escribir muchas líneas en el programa final, y que mediante un fichero lo haga todo.

De la misma manera se ha creado otra función finalhistoria la cual imprime un mensaje en pantalla de que has finalizado el juego.
Además de la adición de 3 funciones que:
1. _Función valoracionw_ le pide al usuario la experiencia de juego y la guarda en un documento de texto.
2. _Función guardarpartida_ pregunta al usuario si desea guardar la partida en el caso afirmativo, le manda a la función partidas(3) y como argumento tiene el valor obtenido al realizar la función modocompeticion, la cual nos devuelve el numero de movimientos realizados por el jugador.
3. _Función partidas_, le pregunta al usuario el alias que desea tomar, posteriormente la experiencia que ha tenido en el juego y crea un fichero de texto en el cual puedes añadir el alias del jugador, el numero de movimientos que ha realizado y la experiencia escrita anteriormente.

NOTA: Para guardar la partida se ha utilizado un vector de estructuras que contiene elementos tipo caracter (nombre, experiencia) y de tipo entero (numero de movimientos).


FUNCIONAMIENTO DEL PROGRAMA:

El programa consta de un juego programado en c, el cual tiene como objetivo final lograr escapar de ciertos laberintos. Hay varios tipos de laberintos, según el nivel de dificultad y según la interacción con el usuario. En el modo competición gana el que menor numero de movimientos haga, dichos movimientos quedan registrados en un fichero que se escribe, si así lo desean los jugadores. Tras la elección del modo y la finalización de laberinto con éxito, se imprimirá por pantalla un texto de despedida y se terminará el programa.