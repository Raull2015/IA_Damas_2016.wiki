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
Serán cinco datos de salida.
* Los primeros dos datos indican la posición de la ficha que movió.
* Los siguientes dos datos indican hacia donde se movió la ficha.
* El siguiente dato indica si la pieza que se movió comió o no alguna ficha del contrincante.



### Ejemplo:
(2,0), (3,2), 1  
Esto indicaría que la pieza que esta en la posición 2,0 se movió a la posición 3,2 y comió a la pieza del contrincante.

![](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/EjemploSalida.png)

