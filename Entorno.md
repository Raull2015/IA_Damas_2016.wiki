# Entorno

El entorno de una Red Neuronal Artificial es representado por los problemas que desea solucionar, en el juego de Damas su entorno está conformado por:  

* El tablero
* Las piezas propias
* Las piezas del oponente 
* Movimientos del oponente  

## Tipo de Entorno  

### -	Accesible:

Dada la naturaleza del juego, tanto el agente inteligente como el oponente tienen siempre un acceso total a la información de cada uno de los elementos del entorno, el tener esta información es completamente vital para el desarrollo del juego

### - Determinista:
Durante el juego, cada movimiento realizado tanto por el agente inteligente como por el oponente genera un cambio en la disposición de los elementos del entorno, cada cambio es considerado un estado, y a partir de cada estado, existe una cantidad limitada de posibles estados futuros, estados que se pueden predecir.  

### - No episódico: 
El agente tiene que pensar en las consecuencias futuras de sus acciones, no sólo en las consecuencias de la acción actual, sino también pensar si la jugada que va a hacer a continuación no le traerá consecuencias negativas para el agente, las cuales pueden ser: en el peor de los casos, perder la partida, que le maten más piezas de las que el agente mató, que pierda muchas piezas y que lleguen a hacerle Reina.  
  
### -	Discreto: 
Existe una cantidad finita de acciones distintas a realizar por el agente inteligente, pues existe una cantidad finita de piezas que el agente tiene permitido mover, cada movimiento es claramente discernible de todos los demás en el tablero.  

### -	Con enfrentamiento:
Porque es un juego de dos oponente el agente será uno y alguna   persona será el otro oponente
