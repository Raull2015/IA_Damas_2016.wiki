# Salidas

La salida de la RNA en cada turno será realizar el movimiento optimo, esto es:

 1. Apegándose a las reglas del juego.
 2. Tratando de comer la mayor cantidad de piezas del contrincante.
 3. Tratando de perder la menor cantidad de piezas posibles.
      
Para esto la RNA debe contemplar los posibles turnos futuros.

La información de la salida será representada por medio de coordenadas, que indicaran:

 * La posición original de la ficha que está moviendo
 * La posición final de la ficha que está moviendo

En caso la ficha se mueva más de una vez debido a que esta haya comido varias fichas del contrincante, la IA también debe proporcionar la información de los movimientos intermedios
