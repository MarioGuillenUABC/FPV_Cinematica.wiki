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

Posteriormente a lo largo del programa se actualizaban los valores de el vector velocidad y posición de forma correspondiente. 

![image](https://user-images.githubusercontent.com/81935360/116749274-8c1fc880-a9b5-11eb-94b5-6735eb1b41a5.png)
