= Montaje =

== Los servos ==

Como los servos que compré no giraban más de 90 grados (que es lo más frecuente), tuve que modificarlos. Salta este paso si los tuyos son especiales para rotación contínua.

* Quita los tornillos de la parte trasera
* Extrae la tapa delantera, donde asoma el eje del servo
* Mira fijamente durante un rato la posición de las ruedecitas, o mejor, hazle una foto. Si se te olvida estás perdido :-D
* Extrae la rueda grande que tiene un tope
* Lima el tope
* Coloca de nuevo todos los engranajes en su sitio (procura no tocar la grasa)

[[Imagen:IMG_4194.JPG|border|frameless|200px]][[Imagen:IMG_4197.JPG|border|frameless|200px]][[Imagen:IMG_4204.JPG|border|frameless|200px]]

* Saca el potenciómetro de la parte trasera
* Si te atreves, sustitúyelo por una resistencia fija. Si eres un cobarde (como yo) simplemente déjalo fuera para poderlo ajustar más tarde.
* Vuelve a ponerlo todo en su sitio
* Reza porque funcione :-)

[[Imagen:IMG_4200.JPG|border|frameless|200px]][[Imagen:IMG_4202.JPG|border|frameless|200px]][[Imagen:IMG_4203.JPG|border|frameless|200px]]

== El cuerpo ==

He visto muchos robots enanos, que parecen roedores y no creo que sirvan como ''animal de compañía''. El minidrón tendrá una presencia más importante, al menos del tamaño de un perrito. Cuanto más 'profesional' parezca la caja, mejor aspecto tendrá el robot. 

La caja es el chasis y al mismo tiempo la carrocería. Debe ser resistente para que no se doble cuando le pongas el ordenador encima y para aguantar los agujeros de los servos sin romperse o rajarse. 

La caja que elegí, el modelo ''Vessla'' de IKEA tiene un buen tamaño. Y además ya trae cuatro ruedas locas, de esas que se mueven en todas direcciones.

Sólo hay que hacer unos cuantos agujeros. Con un minitaladro se hacen un un minuto, pero ten cuidado con la velocidad porque fundirás el plástico y tendrás que repasar las rebabas con un cutter.

* Quita las dos ruedas de delante. En el caso de la caja ''Vessla'' la parte delantera es la que tu elijas (porque es simétrica).
* Pon los servos junto a la caja y marca a lápiz o rotulador la zona justa para cortar
* Corta el plástico con el disco de sierra del minitaladro, o con un cutter (¡cuidado con los dedos!)

[[Imagen:IMG_4212.JPG|border|frameless|250px]][[Imagen:IMG_4219.JPG|border|frameless|250px]][[Imagen:IMG_4207.JPG|border|frameless|250px]]

* Haz los agujeros necesarios para fijar el servo. No hay mucho margen, así que ve despacio.
* Fija el servo con los tornillos por fuera y las tuercas por dentro, para que no tropiecen con la rueda.

[[Imagen:IMG_4207.JPG|border|frameless|250px]][[Imagen:IMG_4224.JPG|border|frameless|250px]][[Imagen:IMG_4225.JPG|border|frameless|250px]]

* Para dar más resistencia a la fijación, añadí un par de chapas en forma de ''L'' que compré en [http://www.superrobotica.com/S360216.htm superinventos]. No son imprescindibles, pero las tenía por ahí.

[[Imagen:IMG_4215.JPG|border|frameless|250px]][[Imagen:IMG_4216.JPG|border|frameless|250px]]

== Ruedas ==

Parece lo más fácil, pero tiene su intríngulis. 

=== El Tamaño Importa ===

Unas ruedas grandes hacen que el robot vaya más rápido, pero necesitan servos o motores más potentes. Y también es más difícil controlar el movimiento en línea recta.

También hay que tener presente las dimensiones de los bajos del robot, no sea que roce en el suelo.

=== Dos? Tres? Cuatro? ===

Es posible montar un robot con dos ruedas frontales, motorizadas independientemente, y una tercera rueda loca (como las de los carros de hipermercado).

También se puede usar un eje con dos ruedas motrices, igual que un coche, y añadir una o dos más para la dirección. En este caso da un poco igual en qué eje pongas el motor. Hay coches con tracción trasera y dirección delantera, pero las carretillas elevadoras, por ejemplo, van justo al contrario. 

Me he decantado por la primera opción por sencillez. Sólo necesitas un servo (de rotación continua) en cada rueda motriz y una rueda loca.

[[Imagen:IMG_4220.JPG|border|frameless|200px]][[Imagen:IMG_4221.JPG|border|frameless|200px]]
[[Imagen:IMG_4227.JPG|border|frameless|200px]]

Con un par de tornillos pequeños le pegué el brazo del servo. Al final tuve que perforar un agujero en el eje de la rueda para poder meter el destornillador y fijarla al servo.

== El cerebro ==

El robot tiene que moverse y permitir el control remoto, lo que significa que hay que ponerle al menos una cámara. Y algún sistema para enviarle órdenes a distancia. 

Suena complicado, pero todo esto (y mucho más) lo podemos conseguir con sólo dos cosas: un Miniportátil y un Arduino.

=== Un Ardu-Qué? === 

Un Arduino es una pequeña placa electrónica que tiene dos grandes virtudes: es hardware libre y se puede programar por USB para que haga lo que nos de la gana. También toma la alimentación del cable USB, así que no necesita baterias adicionales. Con la alimentación que le manda el miniportátil por USB puede mover nuestros servos sin problemas.

Lo primero es [[minidron:El_software_de_control_remoto|programarlo]]. Una vez cargado el software se puede desenchufar si miedo a que se borre. 

Lo siguiente es el cableado. No es difícil, ¡pero no debes equivocarte! 

Para no cortar los cables del servo, puedes conseguir [http://www.dealextreme.com/details.dx/sku.11985~r.15067963 prolongadores de servo estándar], que son muy baratos. Conecta el enchufe del servo a un extremo de uno de estos prolongadores y corta el otro extremo, pelando los tres cables. ¡Los colores son muy importantes!.

Los cables de servo son muy finos y si los introduces en los conectorse del arduino se salen facilmente. Podrías buscar clavijas para estos conectores o desoldarlas de algún lector de CD viejo, pero a mí me ha funcionado bien usar un trocito de cable algo más grueso que encaja bien en los conectores y que sólo tengo que unir (enrollándolo) al cable del servo. 

* Une los cables '''ROJOS''' de ambos servos y enchúfalos en el conector '''POWER''' del Arduino, donde dice '''5V'''
* Une los cables '''NEGROS''' de ambos servos y enchúfalos en el conector '''POWER''' del Arduino, donde dice '''GND'''

[[Imagen:IMG_4228.JPG|border|frameless|200px]][[Imagen:IMG_4231.JPG|border|frameless|200px]]

* Conecta el cable '''BLANCO''' de un servo al conector '''DIGITAL''', donde dice ''1''
* Conecta el cable '''BLANCO''' del otro servo al conector '''DIGITAL''', donde dice ''7''

Yo he usado el 1 y el 7 en el programa, pero podrías usar cualquiera. Eso sí, mejor que estén algo separados para evitar que los cables se toquen durante las pruebas.

[[Imagen:IMG_4234.JPG|border|frameless|200px]][[Imagen:IMG_4233.JPG|border|frameless|200px]]

 RECUERDA:
 Cable Rojo -> +5V
 Cable Negro -> GND
 Cable Blanco -> Digital 2 y 7

=== El Miniportátil (o netbook) ===

Para sujetar el miniportatil debajo de la tapa, hay que perforar unos agujeros en la bandeja de frigorífico. Aprovecha para hacer también algunos agujeros por donde conectarle al menos un cable USB y el cargador, asi no tendrás que desmontar el ''cerebro'' cada vez que se descargue.

[[Imagen:IMG_4239.JPG|border|frameless|200px]][[Imagen:IMG_4253.JPG|border|frameless|200px]]

La bandeja que elegí tiene el tamaño justo para mi netbook, con un margen muy justo para los tornillos, así que le hice una funda a estos para no arañar el ordenador. Pensé en liarlos con cinta aislante, pero quedan más finos con estas fundas sacadas de un cable de antena. 

[[Imagen:IMG_4256.JPG|border|frameless|200px]][[Imagen:IMG_4258.JPG|border|frameless|200px]]

Usa la bandeja como guía para marcar los agujeros en la tapa del contenedor de Ikea. Cuidado con los rotuladores ¡son muy traicioneros!

[[Imagen:IMG_4241.JPG|border|frameless|200px]][[Imagen:IMG_4246.JPG|border|frameless|200px]]

También hay que cortar una ranura en la tapa para que asome la pantalla del ordenador. Así nuestro robot tendrá una cara que podremos controlar a distancia.

[[Imagen:IMG_4249.JPG|border|frameless|200px]]

Con unas palometas podremos poner y quitar la bandeja en un segundo (o dos). Observa que la pantalla asoma por la ranura de la tapa mientras que el teclado queda protegido de las manipulaciones ajenas. Si el netbook queda demasiado bajo, añade corcho blanco, esponja o cualquier relleno debajo. Debe resistir el calor sin fundirse o arder, porque el miniportátil se calienta bastante.

[[Imagen:IMG_4242.JPG|border|frameless|200px]][[Imagen:IMG_4248.JPG|border|frameless|200px]][[Imagen:IMG_4263.JPG|border|frameless|200px]][[Imagen:IMG_4247.JPG|border|frameless|200px]]
