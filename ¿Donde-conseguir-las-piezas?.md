# Una caja mediana de plástico, que hará de chasis y carrocería

![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4213.JPG)

Puedes usar cualquier caja de plástico de guardar trastos, de esas que hay en las tiendas de todo a a un euro, o cualquier contenedor que sea fácil de cortar, pero resistente.

Después de mirar en varios sitios sin encontrar la caja perfecta, fui a Ikea (buscando unas ruedas en realidad) y me encontré con la caja [Vessla](http://www.ikea.com/us/en/search/?query=vessla) que existe en varios colores y además ya trae ruedecitas. También compré las ruedas ''Slugger'' aunque al final no las he usado.

Los puntos claves para elegir tu caja son:

* Que sea resistente, pero se deje perforar
* Que no tenga nada abajo que obstaculice las ruedas
* Que quepa el miniportatil

# Dos servos de rotación contínua 
![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4193.JPG)

Para mover las ruedas hay dos o tres opciones:

* Usar un sólo motor y un servo para la dirección
 Consigues que el robot se mueva en línea recta más fácilmente, al no tener que sincronizar las dos ruedas motrices, pero tienes que buscar un mecanismo para enlazar el motor y las dos ruedas.

* Usar dos motores y una rueda ''loca''
 Es un sistema muy popular para robots ''grandes'', pero un motor no se puede conectar directamente a un Arduino (y menos a un puerto USB). Así que mejor optamos por...

* Dos servos y una rueda ''loca''
 Los servos son precisos y fáciles de controlar directamente mediante una placa Arduino. Es muy facil encontrarlos en tiendas de modelismo, aunque los hay de distintos tamaños, potencias y voltajes. Lo más importante es que funcionen con el voltaje que proporciona la salida USB del miniportátil y que sean sólidos (por si los baches).

Un servo normal sólo se mueve hacia un lado y otro, así que tenemos que modificarlos o comprarlos para '''rotación contínua''' especialmente

# Dos ruedas 
![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4221.JPG)
Las ruedas se las debo a mi amigo Juan (¡gracias!), que me proporcionó un lote de piezas de juguetes donde había un poco de todo.

Si no quieres usar el ingenio puedes comprar ruedas con las fijaciones preparadas para montarlas en un servo. Pero es más divertido aprovechar cosas que tengas por casa. Juguetes viejos, o la tapadera del ColaCao, te pueden servir. Lo importante es que sea sólida, que tenga un punto central resistente donde poder fijar unos tornillos y por supuesto, que tengas dos iguales :-)

Estuve a punto de hacerlas yo mismo con los envases de DVDs o CDs vírgenes. Los que contienen diez discos tienen un tamaño muy bueno, y sólo hay que ponerle una goma elástica -a modo de neumático- para que no patinen.

Ten en cuenta que si las ruedas son muy grandes, al servo le costará maś moverla, pero el robot irá más deprisa.

Y si son demasiado pequeñas, es posible que el fondo de la caja tropiece con el suelo.

Si el material es poco adherente, para que no patine el minidron le puedes poner una goma elástica alrededor de la rueda, a modo de neumático.

# Un Arduino 
![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4233.JPG)
Un [Arduino](http://www.arduino.cc/) es una pequeña placa de circuitos de uso múltiple, caracterizada por tener un diseño libre. O sea, que cualquiera puede descargar los planos y montarla, o modificarla a su antojo.

Hay una gran comunidad de fans haciendo cosas muy interesantes, tiene un precio muy asequible y se programa directamente desde un PC utilizando un simple cable USB (como los de la impresora). 

El que yo uso es el ''Duemilanova'', que me ''prestó'' hace meses mi compañero y amigo José Antonio. 

Puedes encontrarlo (el Arduino, no a José Antonio) en:

* http://www.libelium.com/tienda/catalog/product_info.php?cPath=21&products_id=28
* http://www.bricogeek.com/shop/10-arduino-duemilanove-usb.html

Existen otros Arduinos más pequeños, pero no vienen con el conector USB y ya sabemos que soldar es peligroso (si lo hago yo) :-D

# Un Netbook o miniportátil 

¿Quién no tiene uno de estos?

Sobre todo en Andalucía, donde el gobierno ha distribuido [más de 100.000](http://www.elpais.com/articulo/andalucia/Educacion/repartira/100000/ordenadores/proximo/curso/elpepuespand/20100520elpand_14/Tes) entre los estudiantes.

Es un cerebro estupendo, fácil de programar (en lenguajes de alto nivel), con su propia batería y su propia webcam. 

Además la pantalla hará de ''cara'' del robot, para que parezca más amistoso.

# Una bandeja para frigorífico y una caja de bastoncillos para el oido 

![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4262.JPG)![](https://raw.githubusercontent.com/wiki/alfem/minidron/images/250px-IMG_4238.JPG)

Sí, has leido bien. Se trata de ahorrar y usar cosas normales y corrientes.

La caja de bastoncillos servirá para que la placa Arduino no se mueva mucho, y la puedes sustituir por cualquier cajita que tengas por casa.

La bandeja para frigorífico sujetará el miniportátil en alto, para que la pantalla salga por fuera de la tapa mientras el teclado está a salvo por dentro. Son muy fáciles de encontrar, pero puedes usar otra cosa parecida o hacer algún tipo de sujección con listones de madera.

# Cables y tornillos diversos 
