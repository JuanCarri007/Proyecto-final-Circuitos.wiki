# Proyecto final - Circuitos y electrónica
### Integrantes: Juan David Cárdenas Rincón, Ángel David Gómez Sánchez, Alfonso Andrés Faraco Gómez
# Introducción
## Contextualización del problema
La empresa Tanques Industriales S.A. quiere ofrecer a sus clientes tanques modernos con un sistema de indicadores del nivel de líquidos en el tanque y alarmas, dada la siguiente descripción: 
* El tanque debe tener 4 niveles de llenado de líquidos.
> 1. Llenado muy bajo.
> 2. Llenado correcto.
> 3. Llenado alto.
> 4. Llenado muy alto.
* Para el diseño se requieren unos indicadores que muestren el nivel del agua en el tanque:
> 1. Amarillo.
> 2. Verde.
> 3. Rojo.
* Al llegar al nivel 4 (Llenado muy alto), se va a activar un sistema de alarma sonora que avise al operario un posible desbordamiento de agua en el tanque, la cual se va a desactivar por medio de un interruptor de parada [1].
## Criterios de diseño
Para la elaboración de la solución, se tuvieron en cuenta los siguientes requerimientos [1]:
> 1. El sistema debe indicar a un operario el nivel actual de llenado del tanque por medio de indicadores luminosos de diferentes colores; uno por cada nivel. La detección del nivel de agua dentro del tanque se puede realizar por medio de conductores eléctricos.
> 2. El sistema debe generar una alarma sonora en el momento en que el tanque está próximo a desbordarse por medio de un actuador.
> 3. El sistema debe permitir al operario desactivar la alarma por medio de un interruptor de parada.
> 4. El sistema debe tener su propia fuente de alimentación portátil con regulador de voltaje (Zener).
> 5. Para la solución, el sistema debe emplear transistores, diodos (Leds, Zener) y elementos resistivos, no se permite el uso de circuitos integrados ni tarjetas con microcontroladores, ni dip switch.
## Referencias a usar en el diseño de la solución
Las referencias implementadas fueron las siguientes:
* 2sc945 Transitor Npn.
* Buzzer Activo 3V a 12v - Zumbador.
* Leds RGB.
* Diodo Zener de 1 watt.
* Resistencias con valores de: 
> * 20 ohmnios.
> * 200 ohmnios.
> * 220 ohmnios.
> * 400 ohmnios.
> * 800 ohmnios.
> * 1.6k ohmnios.
> * 39k ohmnios.

# Etapas de diseño de la solución
El diseño ingenieril planteado se implementó en base a que el funcionamiento de los indicadores del nivel del agua (LEDs) se enciendan mientras se encuentren en el nivel de agua específico, es decir, solo permanecerá encendido el indicador del nivel correspondiente.
Para la etapa de diseño, se llevó a cabo 3 procesos:
1. Implementación del diodo Zener: Su aplicación durante el proceso fue la de regulador de voltaje, el cual limita la corriente a través del diodo y elimina el exceso de voltaje cuando el diodo está conduciendo voltaje.
2. Planificación del led dado que llegue a un nivel en específico.
a. Dado que queremos que las luces de los leds de los niveles previos se apaguen cuando esté en el nivel actual, se realizó la implementación del transistor negador. Si el próximo no está encendido, el actual se va a encender, y si el próximo está encendido, el transistor redirige la corriente a tierra.
3. Planificación del diseño de la alarma, en este punto el transistor negador se compara con una señal que la apaga.
# Diagrama del circuito electrónico implementado
Durante la elaboración del prototipo simulado en la suite Proteus, durante el desarrollo del proyecto, para simular el paso de la corriente del agua en el tanque, lo que se llevó a cabo fue la implementación de interruptores que permitan simular en qué nivel del agua se encuentra el tanque, cabe resaltar que esto es algo que se realizó únicamente en la simulación y para facilitar la ejemplificación del paso del agua.

# Desarrollo teórico del circuito propuesto
## Explicación de conceptos:
### Diodo Zener 
* Implementado en la solución como regulador de voltaje. Conocido como un diodo de ruptura. Dispositivo semiconductor altamente dopado (Ofrece poca resistencia al movimiento de la carga eléctrica), el cual permite que la corriente fluya tanto en dirección directa como inversa (En caso que el voltaje es mayor a la tensión de Zener o tensión de ruptura. Una vez se alcanza la tensión de ruptura empieza a conducir corriente y funciona en modo de polarización inversa [2].
### Tensión Zener 
Aplicando la polarización inversa, cuando la tensión se acerca a la tensión Zener, el campo eléctrico de agotamiento se hace fuerte para sacar los electrones de su banda de valencia. Al aplicar un aumento en la ruptura de tensión se produce un rápido incremento en la corriente eléctrica. [3]
### Transistores npn: 
* El transistor es un tipo de dispositivo electrónico semiconductor que opera sobre un flujo de corriente, modifica una señal de salida en respuesta a una entrada, entre sus usos más comunes se encuentra el amplificador, conmutador, oscilador o rectificador de señal. [4]
* Es compuesto por 3 elementos: base, colector y emisor. La base es la que media entre el emisor (Por donde entra la corriente) y el colector (Por donde sale la corriente).
* El transistor de unión bipolar (BJT) NPN está compuesto por tres regiones semi-conductoras, es decir, 3 pines de conexión. Tiene la función de ser un interruptor eléctrico o un amplificador. En este transistor, el flujo de corriente va desde el terminal emisor al terminal colector, formado con 2 capas de material tipo P (Posee átomos de impurezas que permiten la formación de hueco). Y tipo N ( posee átomos de impurezas que permiten la aparición de electrones). [5]
* La función del transistor es la de automatizar el paso de corriente y alimentación de los leds, ya que, mientras no se le proporciona un voltaje a la terminal de la base, su función es bloquear el flujo de corriente. Si se le proporciona un voltaje permite el flujo de corriente, por lo que las luces se encienden [6].
* Para la implementación del diseño, al aplicar agua, mientras esta llegue a cada nivel en específico, funciona como un sensor que da una señal de voltaje y permite que fluya la corriente por el transistor.
* Al terminal de la base hay que aplicarle por lo menos 0.7 voltios para que el transistor permita el flujo de corriente.
* A diferencia del transistor tipo PNP, La corriente que va entrando al transistor se acumula, es decir, si del colector de entran 20 miliamperios y de la base le entran 5 miliamperios, la corriente en el emisor va a ser de 25 miliamperios [6].
* Para entender el funcionamiento de un transistor NPN, se puede hacer una analogía con el paso de corriente de agua en una tubería, donde el flujo del agua es controlado por una compuerta giratoria, y entre más se abra la compuerta, más agua va a fluir. Además, se necesita una cierta cantidad de agua para forzar la apertura de la compuerta, cuanta más agua fluya en la tubería, más se abre la compuerta y permita que más agua fluya en la tubería principal.
### Transistor negador:
* Como se ha evidenciado en el uso de compuertas lógicas, las compuertas not se encargan de invertir una señal de salida, comportamiento que se explica a continuación:
<div align="center">

![image](https://user-images.githubusercontent.com/71296301/199623133-82f583e3-620a-4f0f-ab5c-63d52ceee5fb.png)

</div>

* Dado el diseño ingenieril realizado para el circuito, se llevó a cabo la implementación de un transistor negador. Así como las compuertas lógicas, la salida del transistor es la negación de la señal que entra al dispositivo.
* Durante la etapa de diseño de la solución, el transistor negador se implementó como un método de verificación que asegura que, la luz indicadora de cada nivel de agua solo se va a encender si se encuentra en dicho nivel, es decir, no habrá otra luz encendida a excepción del led indicador del nivel del agua en ese periodo de tiempo.

<div align="center">

![Transistor not](https://user-images.githubusercontent.com/71296301/199625150-49ecd8a2-caeb-4b9a-873e-9d8c1a0ce3b1.SVG)

</div>

### Electrolitos
Cualquier sustancia que contiene en su composición iones libres, capaz de conducir la electricidad. Esto quiere decir que, para que una disolución sea conductora de electricidad es necesario la presencia de iones. Aquellas sustancias que en disolución se disocian formando iones conducen electricidad y se denominan electrolitos [7].

Los iones formados por las disoluciones poseen una capacidad para moverse y transportar electricidad. La conductividad eléctrica de un electrolito es la capacidad que tiene este para transmitir corriente eléctrica. Cabe mencionar que, para el diseño ingenieril de la solución, y generar conductividad en el agua usada en el proyecto, se mezcló agua con sal.



<div align="center">

## Diagrama circuito completo

![Final proyect pdsprj](https://user-images.githubusercontent.com/71296301/199895394-debebf50-c890-49f0-a03e-e4c927a5db90.SVG)

</div>

<div align="center">

## Diagrama representación del Zener

![Zener](https://user-images.githubusercontent.com/71296301/199375123-b824f784-8ae2-4372-8ccc-a8a168f3f139.SVG)
</div>

La aplicación dada en el proyecto para el diodo Zener fue la de regulador de voltaje, su conexión se realizó de forma paralela a la carga para que tenga un sesgo inverso y, una vez supere la tensión de ruptura, la tensión a través de la carga se vuelve constante. La fuente de alimentación que entra tiene 10 voltios, mediante pasa por el diodo Zener el voltaje de salida pasa a ser de 5 voltios.

<div align="center">

## Diagrama representación del nivel del agua

![Corriente](https://user-images.githubusercontent.com/71296301/199380250-2382829e-a55a-4e04-b8ac-769603f3e527.SVG)
</div>

Como se mencionó anteriormente, para representar el flujo del nivel del agua en la suite Proteus, se procedió a implementar interruptores que representen si el nivel del agua llegó a ese nivel, para esto se implementó el uso de un transistor NPN que envíe una señal a un transistor negador, que se explicará a continuación.

<div align="center">

## Diagrama representación de indicador del nivel del agua

![Indicador](https://user-images.githubusercontent.com/71296301/199381337-3d6c95f8-aeb6-4b79-9c26-67367187c42a.SVG)

</div>

Para esta parte del circuito, lo que se implementó fue el uso de un transistor negador, esto con el fin de que, además de recibir una señal positiva de parte del indicador de paso de corriente del agua, recibirá una señal proveniente del siguiente indicador de nivel del agua, la cual se explica con la siguiente imagen:

<div align="center">

![Indicador2](https://user-images.githubusercontent.com/71296301/199382455-1021ed88-c190-4f82-ad81-90c471a0dca1.SVG)

</div>

Como se muestra en la figura, del interruptor que se encuentra previo a la resistencia R3 sale una señal dirigida a un transistor negador, el cual permite controlar que solo se encienda el led del nivel en el que se encuentra la corriente si el nivel del agua no ha llegado al siguiente nivel, lo que permite que solo se encienda el led indicador de cada nivel de agua. 

_**La implementación realizada previamente se llevó a cabo para los 3 indicadores del nivel del agua.**_

<div align="center">

## Diagrama representación de alarma sonora

</div>

Durante el nivel de llenado de líquidos muy alto, los requerimientos solicitan la implementación de una alarma sonora una vez esta llegue al nivel de desbordamiento del tanque, la siguiente imagen es una representación del circuito implementado para la alarma sonora.

<div align="center">

![Alarma sonora](https://user-images.githubusercontent.com/71296301/199385076-f18ffe0c-ec74-4eaf-93b9-3cd317476d52.SVG)

</div>

# Desarrollo teórico del circuito propuesto
## Explicación de conceptos:
### Diodo Zener 
* Implementado en la solución como regulador de voltaje. Conocido como un diodo de ruptura. Dispositivo semiconductor altamente dopado (Ofrece poca resistencia al movimiento de la carga eléctrica), el cual permite que la corriente fluya tanto en dirección directa como inversa (En caso que el voltaje es mayor a la tensión de Zener o tensión de ruptura. Una vez se alcanza la tensión de ruptura empieza a conducir corriente y funciona en modo de polarización inversa [2].
### Tensión Zener 
Aplicando la polarización inversa, cuando la tensión se acerca a la tensión Zener, el campo eléctrico de agotamiento se hace fuerte para sacar los electrones de su banda de valencia. Al aplicar un aumento en la ruptura de tensión se produce un rápido incremento en la corriente eléctrica. [3]
### Transistores npn: 
* El transistor es un tipo de dispositivo electrónico semiconductor que opera sobre un flujo de corriente, modifica una señal de salida en respuesta a una entrada, entre sus usos más comunes se encuentra el amplificador, conmutador, oscilador o rectificador de señal. [4]
* Es compuesto por 3 elementos: base, colector y emisor. La base es la que media entre el emisor (Por donde entra la corriente) y el colector (Por donde sale la corriente).
* El transistor de unión bipolar (BJT) NPN está compuesto por tres regiones semi-conductoras, es decir, 3 pines de conexión. Tiene la función de ser un interruptor eléctrico o un amplificador. En este transistor, el flujo de corriente va desde el terminal emisor al terminal colector, formado con 2 capas de material tipo P (Posee átomos de impurezas que permiten la formación de hueco). Y tipo N ( posee átomos de impurezas que permiten la aparición de electrones). [5]
* La función del transistor es la de automatizar el paso de corriente y alimentación de los leds, ya que, mientras no se le proporciona un voltaje a la terminal de la base, su función es bloquear el flujo de corriente. Si se le proporciona un voltaje permite el flujo de corriente, por lo que las luces se encienden [6].
* Para la implementación del diseño, al aplicar agua, mientras esta llegue a cada nivel en específico, funciona como un sensor que da una señal de voltaje y permite que fluya la corriente por el transistor.
* Al terminal de la base hay que aplicarle por lo menos 0.7 voltios para que el transistor permita el flujo de corriente.
* A diferencia del transistor tipo PNP, La corriente que va entrando al transistor se acumula, es decir, si del colector de entran 20 miliamperios y de la base le entran 5 miliamperios, la corriente en el emisor va a ser de 25 miliamperios [6].
* Para entender el funcionamiento de un transistor NPN, se puede hacer una analogía con el paso de corriente de agua en una tubería, donde el flujo del agua es controlado por una compuerta giratoria, y entre más se abra la compuerta, más agua va a fluir. Además, se necesita una cierta cantidad de agua para forzar la apertura de la compuerta, cuanta más agua fluya en la tubería, más se abre la compuerta y permita que más agua fluya en la tubería principal.
### Transistor negador:
* Como se ha evidenciado en el uso de compuertas lógicas, las compuertas not se encargan de invertir una señal de salida, comportamiento que se explica a continuación:
<div align="center">

![image](https://user-images.githubusercontent.com/71296301/199623133-82f583e3-620a-4f0f-ab5c-63d52ceee5fb.png)

</div>

* Dado el diseño ingenieril realizado para el circuito, se llevó a cabo la implementación de un transistor negador. Así como las compuertas lógicas, la salida del transistor es la negación de la señal que entra al dispositivo.
* Durante la etapa de diseño de la solución, el transistor negador se implementó como un método de verificación que asegura que, la luz indicadora de cada nivel de agua solo se va a encender si se encuentra en dicho nivel, es decir, no habrá otra luz encendida a excepción del led indicador del nivel del agua en ese periodo de tiempo.

<div align="center">

![Transistor not](https://user-images.githubusercontent.com/71296301/199625150-49ecd8a2-caeb-4b9a-873e-9d8c1a0ce3b1.SVG)

</div>

### Electrolitos
Cualquier sustancia que contiene en su composición iones libres, capaz de conducir la electricidad. Esto quiere decir que, para que una disolución sea conductora de electricidad es necesario la presencia de iones. Aquellas sustancias que en disolución se disocian formando iones conducen electricidad y se denominan electrolitos [7].

Los iones formados por las disoluciones poseen una capacidad para moverse y transportar electricidad. La conductividad eléctrica de un electrolito es la capacidad que tiene este para transmitir corriente eléctrica. Cabe mencionar que, para el diseño ingenieril de la solución, y generar conductividad en el agua usada en el proyecto, se mezcló agua con sal.

# Validación por simulación

<div align="center">

## Simulación primer etapa (Tanque totalmente vacío)

![image](https://user-images.githubusercontent.com/71296301/199895590-b56fc694-5c36-448d-bd91-42379cc0d9d8.png)

</div>

Para la validación por simulación del circuito funcional, la primer etapa considerada es cuando el tanque se encuentra totalmente vacío, en esta etapa, ningún led indicador del nivel del agua debe estar encendido.

<div align="center">

## Simulación segunda etapa (Llenado muy bajo)

![image](https://user-images.githubusercontent.com/71296301/199895659-c447b754-415a-4f6b-89e3-2e18edc5c733.png)

</div>

Para la validación por simulación del circuito funcional, la segunda etapa considerada es cuando el tanque se encuentra en un nivel de llenado de agua muy bajo, en esta etapa, solo el led indicador del nivel 1 debe encenderse (Color azul). Cabe mencionar que, para la representación del nivel del agua, solo en la simulación, se utiliza interruptores que simulen el nivel del agua.

<div align="center">

## Simulación tercer etapa (Llenado correcto)

![image](https://user-images.githubusercontent.com/71296301/199895698-cd30f9c4-dced-404a-bac7-de33e9d0320c.png)

</div>

Para la validación por simulación del circuito funcional, la tercera etapa considerada es cuando el tanque se encuentra en un nivel de llenado de agua correcto, en esta etapa, solo el led indicador del nivel 2 debe encenderse (Color amarillo). 

<div align="center">

## Simulación cuarta etapa (Llenado alto)

![image](https://user-images.githubusercontent.com/71296301/199895732-f3cc93f7-ba89-4108-a34a-ca5e8c805886.png)

</div>

Para la validación por simulación del circuito funcional, la cuarta etapa considerada es cuando el tanque se encuentra en un nivel de llenado de agua alto, en esta etapa, solo el led indicador del nivel 3 debe encenderse (Color rojo). 

<div align="center">

## Simulación quinta etapa (Llenado muy alto)

![image](https://user-images.githubusercontent.com/71296301/199895765-9ecda0f4-a97e-4fa3-ac00-3f91a3a55065.png)

</div>

Para la validación por simulación del circuito funcional, la quinta etapa considerada es cuando el tanque se encuentra en un nivel de desbordamiento de agua, en esta etapa, en el circuito experimental se debe activar una alarma una vez llegue a este nivel, por cuestiones de poder evidenciar los resultados en la simulación, se usó un led blanco en representación de la alarma sonora, cabe resaltar que esta solo puede desactivarse por el operario.

<div align="center">

## Evidencia de alarma desactivada por el operario

![image](https://user-images.githubusercontent.com/71296301/199895818-ae10371e-0f4f-4435-83a6-8832967c69bd.png)

</div>

La siguiente imagen representa lo que ocurre cuando el operario desactiva la alarma sonora, en el caso de la simulación, el led blanco deja de estar encendido una vez entra una señal al transistor negador encargado de controlar las señales que recibe la alarma. Como se puede evidenciar, todos los interruptores están permitiendo el flujo de la corriente.
# Validación por experimentación
<div align="center">

## Validación experimental primera etapa (Llenado muy bajo)

![WhatsApp Image 2022-11-03 at 11 41 58 PM](https://user-images.githubusercontent.com/71296301/199890682-a0b055bd-fb67-4808-991e-3d4aafe39cf6.jpeg)

</div>

<div align="center">

## Validación experimental segunda etapa (Llenado correcto)

![WhatsApp Image 2022-11-03 at 11 42 13 PM](https://user-images.githubusercontent.com/71296301/199890720-88663fcf-cd87-4787-9602-675b3940ec84.jpeg)

</div>

<div align="center">

## Validación experimental tercer etapa (Llenado alto)

![WhatsApp Image 2022-11-03 at 11 42 30 PM](https://user-images.githubusercontent.com/71296301/199890775-b4672ca7-e124-4834-8a54-e6b8b4d85378.jpeg)

</div>

<div align="center">

## Validación experimental cuarta etapa (Llenado muy alto)

</div>

Dado que, cuando el circuito alcanza el nivel de desbordamiento, los requerimientos piden que se encienda una alarma sonora, dado que no puede ejemplificarse en la wiki, se subió un vídeo evidenciado las diferentes etapas de llenado de tanque de agua.
## Video de la validación por experimentación
Implementación física del circuito:
https://youtu.be/9O3UogE7N7I
# Retos
* Uno de los retos presentados a lo largo del planteamiento de la solución fue el proceso de reconocimiento del nivel de agua en el vaso; para esto, se llevó a cabo la implementación de agua con electrolitos para permitir conductividad, para facilitar el reconocimiento del nivel del agua en el circuito.
* Caída de la fuente a lo largo del circuito: Debido a que hay muchos elementos que quedan cerrados en el sistema, se presentaba una caída de corriente que hacía que el buzzer no sonara.
# Conclusiones
Durante el proceso de diseño de la solución del proyecto final de Circuitos y Electrónica, se llegó a las siguientes conclusiones:
* La implementación de transistores es muy útil hoy en día ya que poseen usos muy variados, como se pudo evidenciar en el proceso del proyecto final, ya que trabajó como interruptor que permitía el flujo de corriente en los indicadores.
* Así mismo, se pudo demostrar la eficiencia del uso de transistores durante el proceso de paso y bloqueo de corriente y alimentación.
* Por otra parte, se demostró que es posible realizar una correcta implementación de transistores tipo NPN para la elaboración de circuitos eléctricos que funcionen como conmutadores.
* Por último, se evidenció que es posible realizar con éxito la simulación y experimentación de un indicador del nivel de líquidos en tanques.
# Referencias
* [1] J.M.A López King, "Proyecto final - Circuitos y electrónica".
* [2] J. Bismarks. (2022, 9 abril). "Qué es un Diodo Zener? Aplicaciones y Funcionamiento". Electrónica Online. https://electronicaonline.net/componentes-electronicos/diodo/diodo-zener/.
* [3] R. khan. (2015, 16 diciembre). "Zener Diode: Basic Operation and Applications". Digi-key Electronics. https://www.digikey.in/en/maker/blogs/zener-diode-basic-operation-and-applications
* [4] (2017, 20 de noviembre). "El Transistor NPN – estructura y aplicaciones". Hetpro. https://hetpro-store.com/TUTORIALES/transistor-npn/.
* [5] (2021, 5 de agosto). "Transistor". Concepto.de. https://concepto.de/transistor/.
* [6] Mentalidad De Ingeniería. (27 de marzo de 2021). Transistor Explicado - Cómo Funcionan los Transistores. [Video en línea]. Disponible: https://www.youtube.com/watch?v=zh7PeHAZRLY
* [7] "Laboratorio en Química 4.0 [PRÁCTICAS QUÍMICA 6]". Página de inicio | Universidad de Granada. https://www.ugr.es/~laboratoriodequimica/practicas_II/6_6_practica.htm.
