# Datos de Entrada
Los datos de entrada serán: 
 
* Casilla vacía = -1  
* Casilla llena IA  pieza normal = 0  
* Casilla llena IA pieza Dama = 1  
* Casilla llena Jugador pieza normal = 2  
* Casilla llena Jugador pieza Dama = 3  

Ya que los datos siempre van a estar dentro del rango de [-1,3], no hace falta normalizarlos. 

![Tablero](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/TableroEntrada.png) 

La cantidad de entradas por entrenamiento es de 32 datos por vez.  
Los espacios que no se utilizaran serán obviados.  


### Ejemplo:
Estas serían las entras de la RNA, en la red neuronal entrarían los datos de forma lineal, sabiendo que los primeros cuatro corresponden a la fila superior del tablero.

![TableroDatos](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/TableroDatos.png)

Así sería su representación gráfica:  

![EjemploEntrada](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/EjemploEntrada.png)

# Datos de Salida:
Serán cuatro datos de salida.
* Los primeros dos datos indican la posición de la ficha que movió.
* Los siguientes dos datos indican hacia donde se movió la ficha.

Los datos reales de salida están en el rango de [0,1]  
Cada dato luego es normalizado al rango [0,8]

Rangos:

* [0.000 - 0.124] = 0
* [0.125 - 0.249] = 1
* [0.250 - 0.374] = 2
* [0.375 - 0.499] = 3
* [0.500 - 0.624] = 4
* [0.625 - 0.749] = 5
* [0.750 - 0.874] = 6
* [0.875 - 1.000] = 7
 
### Ejemplo:
Datos reales de salida : (0.360, 0.120) , (0.480,0.370)  
Datos de salida normalizados : (2,0), (3,2)  
Esto indicaría que la pieza que esta en la posición 2,0 se movió a la posición 3,2.

![](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/EjemploSalida.png)

