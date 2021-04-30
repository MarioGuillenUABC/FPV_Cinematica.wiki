# Practica tiro horizontal
## Fórmulas:
Como el problema indica que el usuario introducirá los valores de la velocidad inicial y distancia estos son los que se tomaran como los valores conocidos del problema. Con esto se pueden hacer los despejes necesarios de las formulas conocidas de tiro horizontal para obtener el valor del tiempo y altura del proyectil al momento de llegar a la distancia definida.

Estas formulas se definieron el el programa de la siguiente forma:

![image](https://user-images.githubusercontent.com/81935360/116747233-6f35c600-a9b2-11eb-954e-0d6e877635f5.png)

Estos datos se imprimen en el momento en el que la bala llega al destino, de esta forma se pueden comparar los valores reales con los simulados.

## Implementación: 

Encontré dos formas en las cuales se podría simular la situación descrita por el problema.

### Implementación 1:

En este caso definimos vectores de velocidad, aceleración y posición. Estos se inicializaban de la siguiente forma:

![image](https://user-images.githubusercontent.com/81935360/116748750-b91fab80-a9b4-11eb-8a1b-14e1e7ee03f7.png)
![image](https://user-images.githubusercontent.com/81935360/116748776-c341aa00-a9b4-11eb-962d-463a05e1f1d4.png)

Posteriormente a lo largo del programa se actualizaban los valores de el vector velocidad y posición de forma correspondiente. Esto resultaba en un movimiento que actuaba de forma natural, no obstante los resultados obtenidos variaban mucho entre ejecuciones y podían llegar a alejarse de los valores reales considerablemente.

![image](https://user-images.githubusercontent.com/81935360/116749274-8c1fc880-a9b5-11eb-94b5-6735eb1b41a5.png)

### Implementación 2:

En esta segunda implementación utilizamos las formulas de posición instantánea para tiro horizontal de forma directa, se utiliza el mismo cronometro que se utiliza para desplegar el tiempo simulado final para proporcionar el valor de la variable tiempo dentro de las formulas. 

![image](https://user-images.githubusercontent.com/81935360/116749883-7363e280-a9b6-11eb-80cc-62143181d91d.png)

### Funciones extra:

Para el funcionamiento del juego general se utilizaron las siguientes funciones:

La función de Update se encarga de tomar los datos de los sliders, reiniciar el tiro y del booleano que se encarga del disparo. La funcion FixedUpdate() se encarga de llamar a la función firing cuando es necesario.

![image](https://user-images.githubusercontent.com/81935360/116752705-d3f51e80-a9ba-11eb-8dc9-9e6d2b760187.png)

Dentro de la función firing() se realizan las implementaciones mencionadas anteriormente:

![image](https://user-images.githubusercontent.com/81935360/116750565-80cd9c80-a9b7-11eb-8e24-3567a429d963.png)

La función Calcular() se encarga de desplegar los valores reales de el ejercicio y desplegar tanto estos como los valores obtenidos por la simulación:

![image](https://user-images.githubusercontent.com/81935360/116750317-1f0d3280-a9b7-11eb-9025-ecfdf5a9c276.png)

La función Restart() reinicia todos los valores iniciales para que se pueda realizar un nuevo tiro sin reiniciar el programa:

![image](https://user-images.githubusercontent.com/81935360/116750387-3ea45b00-a9b7-11eb-8cc0-31e1f62ec1fa.png)

## Imágenes del juego:

![image](https://user-images.githubusercontent.com/81935360/116752838-0272f980-a9bb-11eb-9576-9a7132379035.png)
![image](https://user-images.githubusercontent.com/81935360/116752898-1ae31400-a9bb-11eb-9d29-19547a2096cd.png)

## Notas:

La percepción de velocidad cuando no se tiene un punto de referencia en el fondo es un poco difícil de apreciar.
Los valores simulados aveces se alejan un poco de los valores reales. 
   
