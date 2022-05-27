FUNCIONALIDADES DEL TRABAJO.

Mediante el menú implementado en el juego, el jugador puede elegir diferentes modos asi como jugadores que quieran participar o volver para atras para cambiar de modo o dificultad como se puede ver en la imagen 1.

Este juego creado y programado en C, tiene diferentes ficheros y librerias para poder tener un programa ordenado en el cual se diferencien bien las diferentes funciones y no se encuentre todo programado en un mismo archivo.

-Mediante la libreria menu1.h podemos encontrar las siguentes funciones:
void Menu(int a)

Esta función deja que el jugador elija el nivel o el tipo de dificultad a la cual se quiera enfrentar.

-Mediante la libreria lab.h podemos encontrar las siguentes funciones:
void ModoFacil (int a, int b)
void ModoMedio (int a, int b)
void ModoDificil (int a, int b)
void ModoExtremo (int a, int b)
void RecorrerLab (a[][])

Mediante las 4 primeras funciones dependiendo lo elegido en el menu por el usuario, se imprimira un diferente laberinto y por tanto con dificultades diferentes. La a y la b indican el tamaño de la matriz que irá aumentando segun la dificultad desde una matriz 20x20 hasta una 100x

La ultima función implementada en las 4 primeras, permite imprimir un rango de vision limitado donde el jugador puede ver un maximo de 4 casillas en todas sus direcciones del jugador y el movimiento del mismo mediante las techas a,w,s,d las cuales dirigen al jugador a la salida.

-Mediante la libreria cronometro.h podemos encontrar las siguentes funciones:
void cronometro(int a)

En esta función no implementada en el programa final, se puede poner en el programa un cronometro para que el jugador tenga un tiempo limitado para hacer el laberinto y por tanto mas dificultad.

-Mediante la libreria ficheros.h podemos encontrar las siguientes funciones:

void historia (int a)

Mediante esta función el programa te cuenta la historia por la cual realizas este laberinto para tener una trama y que el juego se haga mas divertido. Esta libreria ha sido implementada para no tener que escribir muchas lineas en el programa final, y que mediante un fichero lo haga todo.



De los contenidos obligatorios del trabajo los vectores de estructura los hemos implementado en el modo competición de forma que te introduce en un vector estructura los distintos jugadores que participan en la partida. Los ficheros que explican la historia y su desenlace y las diferentes funciones nombradas anteriormente.
