# Impresora aludelta (perfiles cuadrados de aluminio de 25,4) 

## Resumen

La idea de la estructura de la impresora fué reutilizar gran parte de materiales que ya tenía y armar una maquina de un buen tamaño de impresión, que se facilmente escalable y que la estructura no lleve partes "caras" o dificiles de conseguir. Por ejemplo en Argentina, los perfiles de aluminio cuadrado se consiguen facilmente y son relativamente economicos, mientras que los perfiles como los que usa la Kossel son mucho mas caros y a veces solo se consiguen en algunas medidas. 

La maquina está dibujada desde cero, pero utilicé como base para el calculo del tamaño de la estructura y el largo de los brazos los scad de la rostock mini, luego saqué ideas de la kossel.

## Construcción

En realidad cuando la armé no pensé que podría servirle a alguien para armar una maquina, dado que me pareció muy "custom" pero como me contactó un usuario (guxtabo) de RepRap Argentina con las ganas de armarse una, la idea es ir poniendo lo que vamos armando con él, para completar los procesos de mi construcción que fué un poco impulsiva y no está 100% documentada.

### Materiales (preliminar, a completar)
Los materiales se van a tomar para armar una máquina con un área de impresion de 250mm de diámetro y una altura variable a partir de 300mm. En mi caso yo tenía varillas lisas de un largo de 500mm ya cortadas, pero posiblemente lo ideal sea aprovechar un poco mejor los cortes de las lisas y los perfiles. 

-Perfil de aluminio cuadrado de 25,4
|
--------------> 9 tramos de 330mm
--------------> 3 tramos de 780mm (para varillas lisas de 500mm) a 1000mm (para varillas lisas de 830mm)

- 6 varillas lisas de 10mm x 500mm (Z max ~ 290mm) a 830mm (Z max ~ 550mm)
- 6 rodamientos lineales lm10uu
- 12 rotulas tipo traxxas para varilla de 4mm (tranquilamente podrían reemplazarse por rotulas impresas o con imanes)
- 4 motores Nema17 de 4kg de torque aprox
- 3 enstop mecánicos tipo reprapdiscount (http://www.reprapdiscount.com/mechanics/17-set-mechanical-endstops-3-pieces.html) tranquilamente se podría usar otro tipo si se cambia la pieza de soporte que no requiere desarmar nada.
- 6 varillas de 300mm para los brazos (yo use varillas de carbono de 6x4mm, que me permitio pegarle un pequeño pedazo de varilla de 4mm (o un tornillo cortado en mi caso) para unirlas con las rotulas y poder eventualmente ajustar un poco el largo ) pese a eso para ensamblarlas lo hice de a 1 con una guia para que todas queden iguales (MUY IMPORTANTE PARA SIMPLIFICAR CALIBRACION)
- Tornillos tipo mecha (de los que se usan para perfiles de durlock) aprox 100u los que tienen 20mm de largo aprox.
- Partes impresas 1GK APROX (ni bien imprima el proximo juego calculo el costo real)
- Cama (ya sea caliente o un vidrio en el caso de usarla solo para PLA) un hexágono de 25cm libres. (agregar el modelo que uso yo)
- Rulemanes 624 x 4 (3 para tensores de poleas y 1 para extrusor direct drive)
- Polea mk8 direct drive x1
- 1 mt teflon 4x2 para bowden
- 2 acoples tipo racord para 4mm (bowden)
- hotend argento o cualquiera con montaje tipo groove
- 1 ventilador 30x10 (hotend) 2 ventiladores 40 (x10 o x20) (fan de capa)
- Electronica reprap a elección (en mi caso mega+ramps+placa mosfet externa para cama caliente)
- firmware a elección (en mi caso Repetier, el procedimiento de calibración lo voy a agregar con ese firmware)
- Polea GT2 x3
- Correa GT2 (el doble de las varillas lisas + 150mm)
- 4 rulemanes 624

Tornillería milimetrica, cables y accesorios varios (si puedo lo voy agregando paso a paso)



