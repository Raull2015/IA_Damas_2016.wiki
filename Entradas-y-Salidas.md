# Datos de Entrada
Los datos de entrada serán: 
 
* Casilla vacía = -1  
* Casilla llena IA  pieza normal = 0  
* Casilla llena IA pieza Dama = 1  
* Casilla llena Jugador pieza normal = 2  
* Casilla llena Jugador pieza Dama = 3  

![Tablero](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/TableroEntrada.png) 

### Ejemplo:
Estas serían las entras de la RNA, en la red neuronal entrarían los datos de forma lineal, sabiendo que los primeros cuatro corresponden a la fila superior del tablero. 

Cada casilla esta representada por un par (casilla, bloqueo), siendo bloqueo un bit que indica si la ficha puede ser utilizada por la RNA o si es un espacio, si a este espacio puede mover alguna ficha 

La cantidad de entradas por entrenamiento es de 64 datos por vez.  
Los espacios que no se utilizaran serán obviados.  

![TableroDatos](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/TableroDatos.png)

Así sería su representación gráfica:  

![EjemploEntrada](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/EjemploEntrada.png)

# Datos de Salida:
Son 12 datos de salida.
Cada 3 bits de salida son interpretados como un numero binario
* Los primeros 6 datos indican la posición de la ficha que movió.
* Los siguientes 6 datos indican hacia donde se movió la ficha.

Los datos reales de salida están en el rango de [0,1]  

Rangos:

* [0.00 - 0.49] = 0
* [0.50 - 1.00] = 1

Cada 3 datos de salida, son interpretados como un numero binario entre [0,8]
 
### Ejemplo:
Datos reales de salida : (0.02,0.94,0.23) (0.25,0.12,0.17) , (0.14,0.78,0.98) (0.34,0.87,0.28) 
Datos normalizados a : (0,1,0) (0,0,0) , (0,1,1) (0,1,0)  
Datos de salida interpretados a :  (2,0), (3,2)  
Esto indicaría que la pieza que esta en la posición 2,0 se movió a la posición 3,2.

![](https://raw.githubusercontent.com/Raull2015/IA_Damas_2016/master/Imagenes/EjemploSalida.png)

