# Proyecto final - Circuitos y electrónica
### Integrantes: Juan David Cárdenas Rincón, Ángel David Gómez Sánchez, Alfonso Andrés Faraco Gómez
## Introducción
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
* Al llegar al nivel 4 (Llenado muy alto), se va a activar un sistema de alarma sonora que avise al operario un posible desbordamiento de agua en el tanque, la cual se va a desactivar por medio de un interruptor de parada.
## Criterios de diseño
Para la elaboración de la solución, se tuvieron en cuenta los siguientes requerimientos:
> 1. El sistema debe indicar a un operario el nivel actual de llenado del tanque por medio de indicadores luminosos de diferentes colores; uno por cada nivel. La detección del nivel de agua dentro del tanque se puede realizar por medio de conductores eléctricos.
> 2. El sistema debe generar una alarma sonora en el momento en que el tanque está próximo a desbordarse por medio de un actuador (e.g., zumbador).
> 3. El sistema debe permitir al operario desactivar la alarma por medio de un interruptor de parada.
> 4. El sistema debe tener su propia fuente de alimentación portátil con regulador de voltaje (Zener).
> 5. Para la solución, el sistema debe emplear transistores, diodos (Leds, Zener) y elementos resistivos, no se permite el uso de circuitos integrados ni tarjetas con microcontroladores, ni dip switch.
## Explicación de conceptos:
### Diodo Zener 
* Implementado en la solución como regulador de voltaje. Conocido como un diodo de ruptura. Dispositivo semiconductor altamente dopado (Ofrece poca resistencia al movimiento de la carga eléctrica), el cual permite que la corriente fluya tanto en dirección directa como inversa (En caso que el voltaje es mayor a la tensión de Zener o tensión de ruptura. Una vez se alcanza la tensión de ruptura empieza a conducir corriente y funciona en modo de polarización inversa [1].
### Tensión Zener 
### Transistores npn: 
# Etapas de diseño de la solución
# Diagrama del circuito electrónico implementado
# Desarrollo e implementación del prototipo funcional
# Desarrollo teórico del circuito propuesto
# Validación por simulación
# Validación por experimentación
# Conclusiones
# Referencias
* [1] J. Bismarks. "Qué es un Diodo Zener? Aplicaciones y Funcionamiento". Electrónica Online. https://electronicaonline.net/componentes-electronicos/diodo/diodo-zener/.


