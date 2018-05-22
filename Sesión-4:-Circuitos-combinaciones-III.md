* Cómo va el [Ranking en la academia Jedi](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki#academia-jedi-de-hardware)

* [Tutorial 12: Interruptores y pulsadores externos](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-12:-Interruptores-y-pulsadores-externos)

* [Tutorial 13: Periféricos: LEDs y Zumbadores](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-13:-Perif%C3%A9ricos:-Leds-externos-y-zumbadores)

* [Tutorial 14: Mezclando circuitos: Multiplexor](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-14:-Mezclando-circuitos:-Multiplexor)

  * Mutiplexor en Verilog, con assign. Ejemplo LEDs parpadeando a dos frecuencias. Selección mediante interruptor

```verilog
assign out = (sel==1) ? i1 : i0;
```

  * **Ejemplo**: Mismo circuito añadiendo puerta AND de habilitación, en Verilog. Todo en el mismo bloque código

```verilog
wire temp;

assign temp = (sel==1) ? i1 : i0;

assign out = temp & ena;

```

  * Multiplexor 2:1 usando bloques always

```verilog
reg out;

always @(*) begin

  case (sel)
    0 : out = i0;
    1 : out = i1;
    default: out = i0;
  endcase;

end
```

  * Multiplexor usando bloque Always y la instrucción if

```verilog
reg out;

always @(*) begin

  if (sel==0)
     out = i0;
  else
     out = i1;

end
```

  * **Ejercicio**: Añadir la puerta AND de habilitación

* [Tutorial 17: Puertas OR](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-17:-Puertas-l%C3%B3gicas:-OR)

  * Ejemplo de puerta OR en Verilog

* Resumen puertas lógicas en Verilog:
  * AND:  &
  * OR:   |
  * NOT:  ~

* Ejercicio: Apertura de una caja fuerte cuando la combinación es 101. Usar tres interruptores y un pulsador para apertura:
  * **Fase 1**: Hacer el circuito usando puertas lógicas
  * **Fase 2**: Hacer el circuito con un bloque verilog

* Modificar el ejercicio anterior para permitir que la caja fuerte se abra con 2 código: 101 y 111
  * **Fase 1**: Circuito con puertas lógicas
  * **Fase 2**: Circuito con bloque verilog

* [Tutorial 18: Bloques con parámetros](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-18:-Bloques-con-par%C3%A1metros)

  * Ejercicio: Órgano de 3 ó 4 notas

# Ejercicios

## Tutorial 11 (14 Bitpoints)

* **Ejercicio 1** (Total **3 Bitpoints**):  Hacer un circuito digital que deje el **servo** en una
posición. Al apretar **los dos pulsadores a la vez**, SW1 y SW2, el servo se debe mover a otra 
posición. Si no están apretados a la vez, volverá a la posición inicial

* **Ejercicio 2** (Total **3 Bitpoints**): Hacer un circuito digital para controlar un 
**limpiaparabrisas** de un coche. Inicialmente estará parado. Al apretar el pulsador SW1 se moverá de 
lado a lado a la frecuencia de **1Hz**. Al soltar el pulsador se parará

* **Ejercicio 3** (Total **5 Bitpoints**): Hacer un circuito digital para que la **cabeza de Franky**
gire automáticamente cada **2 segundos** de un lado hacia otro. Cuando esté mirando hacia 
uno de los lado, sus ojos deben emitir una **ráfaga de 10Hz**. Cuando está en la otra 
posición deben permanecer encendidos

* **Ejercicio 4** (**3 Bitpoints**). Ejercicio Libre. Premiar la creatividad

## Tutorial 12 (16 BitPoints)

* **Ejercicio 1** (Total **5 Bitpoints**): Utilizar un **interruptor** y **pulsador externos** para  controlar a **Franky**. Diseñar un circuito digital para que Franky mueva la cabeza a derecha o izquierda según el estado del interruptor. Al apretar el pulsador ambos ojos parpadearán con una frecuencia de **10Hz**. Con esto convertimos a Franky en un robot defensivo. Con sus ráfagas láser dispara a los enemigos, que le vienen por la derecha y la izquierda :-)

* **Ejercicio 2** (Total **3 Bitpoints**): Hacer un circuito digital con un **pulsador externo** para abrir y cerrar la **barrera**. Al apretarlo se abre, y al soltarlo se cierra. Añadir un **interruptor** externo para habilitar / deshabilitar el control manual de la barrera. Sólo funcionará el pulsador cuando el interruptor está a 1. Cuando esté a **0** la barrera estará **bloqueda**, y aunque se apriete el pulsador, NO se abrirá

* **Ejercicio 3** (Total **5 Bitpoints**): Hacer un circuito digital para controlar la apertura de una **caja fuerte**. Hay **tres interruptores externos** para introducir **la clave**. Hay un pulsador externo para abrir la caja. Sólo se abrirá si la clave introducida en los interruptores es la correcta. Esta clave será **101** (Interruptores primero y tercero a 1, y el segundo a cero). Cuando la clave es la correcta y se aprieta el pulsador, se moverá un servo que simula el cierre de la caja. Al soltar el pulsador el servo volverá a su posición inicial

* **Ejercicio 4** (**3 Bitpoints**). Ejercicio Libre. Premiar la creatividad

## Tutorial 13 (18 BitPoints)

* **Ejercicio 1** (Total **5 Bitpoints**): Utilizar un interruptor externo para mover el cuello
de Franky de un lado a otro. Al apretar un pulsador externo sus ojos parpadearán a 
10 Hz. Cada vez que los ojos estén encendidos se emitirá un tono de 1Khz (como los ojos
se encienden y a 10Hz, también lo hará el tono de 1Khz)

[![Click to see the youtube video](http://img.youtube.com/vi/5KnCXOceb58/0.jpg)](https://www.youtube.com/watch?v=5KnCXOceb58)

* **Ejercicio 2** (Total **5 Bitpoints**): Paso a Nivel. La barrera del paso a nivel permanecerá
4 segundos levantada y 4 segundas bajada. Cuando está bajada, sonará una sirena de
dos tonos (1 y 2Khz, en dos zumbadores) y habrá una sirena luminosa con 2 leds externos
conectados a los pines de 5v.  Cuando está levantada los LEDs estarán apagados y 
y la sirena en silencio

[![Click to see the youtube video](http://img.youtube.com/vi/A4x2eKi078c/0.jpg)](https://www.youtube.com/watch?v=A4x2eKi078c)

* **Ejercicio 3** (Total **5 Bitpoints**): Órgano de 3 notas y 3 zumbadores. Colocar 3 zumbadores
en paralelo, cada uno conectado a un pulsador externo. Las notas que se emitirán serán DO
(pulsador 1), RE (pulsador 2) y MI (Pulsador 3)


[![Click to see the youtube video](http://img.youtube.com/vi/-bWKSGTS_sQ/0.jpg)](https://www.youtube.com/watch?v=-bWKSGTS_sQ)

* **Ejercicio 4** (**3 Bitpoints**). Ejercicio Libre. Premiar la creatividad


