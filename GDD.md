# Fighter Traighter
Documento de diseño de videojuego

## Moruyankii Fighter
Autores | Correo
| ------------ | :-------------: |
Amparo Rubio Bellón | amprubio@ucm.es
Anass Carreau Allagui | anasca01@ucm.es
Andrés de la Cuesta López | ancues02@ucm.es
Daniel Cortijo Gamboa| dcortijo@ucm.es
Eloy Moreno Cortijo | eloymore@ucm.es
Pedro Pablo Cubells Talavera | pablocub@ucm.es
Pablo Rodríguez Bobada García Muñoz | prodra02@ucm.es
Raúl Blas Ruiz | raulblas@ucm.es
Sebastián Sánchez-Hombría | sebsan01@ucm.es
Sergio Alberto Luis Cano|  serluis@ucm.es

[Sitio web](https://moruyankiifighter.github.io/FighterTraighter/)

### Versión 1.0 - 30 de enero de 2020
### Versión 1.1 - 22 de febrero de 2020

## Resumen

<table>
 <thead>
  <th colspan="2">Resumen</th>
 </thead>
 <tbody>
  <tr>
   <td>Géneros</td>
   <td>Acción, Lucha</td>
  </tr>
  <tr>
   <td>Modos</td>
   <td>Singleplayer, Multiplayer local</td>
  </tr>
  <tr>
   <td>Público objetivo</td>
   <td>13 años en adelante</td>
  </tr>
  <tr>
   <td>Plataformas</td>
   <td>PC</td>
  </tr>
  <tr>
   <td>Escenarios</td>
   <td>Un par de fondos con animación</td>
  </tr>
  <tr>
   <td>Cantidades</td>
   <td>4 personajes</td>
  </tr>
 </tbody>
</table>

Hitos| Fechas de hitos
------------ | -------------
1º hito | 24 de febrero de 2020
2º hito | 30 de marzo de 2020
3º hito | x de mayo de 2020
Fecha de propuesta del concepto | 29-01-20
Fechas de pre-producción | 01-02-2020
fin de diseño | 05-02-2020
Fechas de producción: 20-02-20
Fecha de lanzamiento: x de mayo de 2020



# Descripción
## Juego de acción 2D de lucha. 

El jugador puede elegir uno de los dos modos disponibles: jugar solo contra la I.A., o enfrentarse a otra persona en un 1vs1 local.

En ambos casos, se toma control de un personaje, que puede hacer uso de una serie de golpes básicos y habilidades al enfrentarse en un combate contra su rival. El combate lo ganará aquel que consiga reducir la vida de su oponente a 0 antes.

Una vez seleccionados los personajes, comienza una primera fase de entrenamiento, donde ambos tendrán un breve periodo de tiempo en el cual deberán golpear a un saco colocado entre ellos con sus ataques básicos de la manera indicada en pantalla. Al final de esta fase, el saco otorga habilidades equipables a cada uno de los personajes en función de su actuación relativo al objetivo especificado.

Una vez terminada esta fase, se pasa al combate: ambos jugadores se enfrentan haciendo uso de sus ataques básicos y habilidades. Cuando uno consigue reducir la vida del otro a 0, gana la ronda y consigue un punto. En el modo contra otra persona, después de cada ronda hay una nueva fase de entrenamiento en la que pueden conseguir ambos más habilidades. El jugador que logre salir victorioso a un mejor de 3 rondas se considerará el ganador.
### Tabla de contenidos
1. [Aspectos generales](#aspectosgenerales)
   1. [Relato breve y parcial de una partida típica](#relatobreve)
2. [Menús y modos de juego](#menusymodos)
   1. [Menús](#menus)
   2. [Interfaz](#interfaz)
   3. [Modos](#modos)
3. [Opciones](#opciones)
   1. [Configuración](#configuracion)
   2. [Controles](#control)
4. [Jugabilidad](#jugabilidad)
   1. [Mecánica](#mecanica)
   2. [Dinámica](#dinamica)
   3. [Estética](#estetica)
5. [Contenido](#contenido)
   1. [Escenarios](#escenarios)
   2. [Música](#musica)
   3. [Historia](#historia)
   4. [Personajes](#personajes)
   5. [Habilidades](#habilidades) 


# Aspectos generales <a name="aspectosgenerales"></a>
Fighter Traighter se inspira en los juegos de lucha arcade, pero moderniza el concepto añadiendo más variedad con técnicas/habilidades que se obtienen en una fase previa a cada ronda de combate (la fase de entrenamiento), donde los jugadores golpean un saco de distintas maneras para añadir habilidades nuevas a su arsenal.

Cada habilidad posee un cooldown específico en función de su poder. El jugador no podrá hacer uso de una habilidad hasta que concluya su tiempo de refresco.

El jugador experimentará combates rápidos y dinámicos centrados en la victoria durante las fases de entrenamiento para conseguir mayor control sobre sus opciones en la fase de combate que le prosiga.************************************************************************************************

El modo arcade solo está disponible en el modo de un jugador, que debe aguantar el máximo número de rondas posibles una vez definidas sus habilidades. La IA se va volviendo más rápida (APM y tiempo de reacción) conforme avanzan las rondas.

Fighter Traighter es un juego destinado tanto al jugador casual, (ya que puede jugar una sola partida) como al jugador hardcore que desee aprender y dominar todas las habilidades y la manera de conseguirlas.

El juego tiene lugar en un mundo post-apocalíptico en el que un desastre ha dejado la superficie de la tierra desertificada. Sin ninguna organización, la gente se ha reunido en campamentos de bandidos, y su mayor entretenimiento son las peleas de gladiadores.

Los 4 personajes del juego son algunos de estos gladiadores: un robot construido para combatir, un superviviente humano buscándose la vida, un mutante capturado y un zombi fruto de experimentos militares.

La estética refleja esta ambientación mediante el uso de paletas amarillentas y metálicas para el mundo, y música basada en vitoreos y ánimos de los espectadores de los coliseos.
 
### Vista general
 
En la imagen se ve a los dos luchadores en el modo de 1v1, cada uno controlado por un jugador; sus habilidades y la vida restante de cada uno. Caja luchador dispone de dos habilidades para el combate, que consigue en una fase previa a este.
  
## Relato breve y parcial de una partida típica<a name="relatobreve"></a>

El jugador selecciona un modo: 2 jugadores o arcade. Después, selecciona el número de rondas y su personaje, y empieza la fase de entrenamiento.
En esta fase ambos jugadores golpean el saco durante un tiempo determinado. Los jugadores seleccionan de su inventario las que prefieran y se las equipan, pasando a la fase de pelea.

En la fase de pelea ambos personajes usan las habilidades obtenidas antes y sus movimientos básicos para atacarse, e intentan bloquear o esquivar los ataques del contrincante. Una vez uno haya reducido la salud de su oponente a 0, gana la ronda. Si el número de rondas, ganadas por el jugador que ha conseguido reducir la vida de su oponente a 0, es menor que el número de rondas seleccionadas en el menú de elección de personajes, ambos jugadores entrarán en la fase de entrenamiento en la que ganarán nuevas habilidades para la siguiente ronda. Quien  gane el número de rondas definidas antes de comenzar los combates, gana la partida. Una vez acabada la partida sale un menú final con el ganador de la partida y un botón que nos permite volver al menú principal.

Durante las fases de entrenamiento y combate los jugadores podrán acceder a un menú de pausa, a través del cual pueden ver sus movimientos, reanudar la partida o volver al menú de inicio.

# Menús y modos de juego<a name="menusymodos"></a>

## Menús<a name="menus"></a>

### Menú principal
El menú principal consta del título del juego, seguido de cuatro botones: entrar al  modo arcade, hacer un combate 1v1, ir al menú de opciones y salir de juego.

### Menú de opciones

Al pulsar en el botón de opciones, se abre el menú correspondiente en el que se pueden cambiar configuraciones relacionadas con el juego.

### Menú de pausa

Durante el juego, si se pulsa el botón de pausa se para la acción del juego y se abre un menú con un botón de reanudar, uno que abre un menú con los ataques del personaje y uno de salir que te devuelve al menú principal.

## Interfaz<a name="interfaz"></a>

En la fase de entrenamiento se muestra el objetivo de la ronda como un texto al principio, y se pone un temporizador en la parte superior. Al terminar, se pasa a un menú en el que hay una columna para cada jugador (a excepción del modo arcade, en el que hay sólo una). En cada columna se muestran las habilidades obtenidas por el entrenamiento, y debajo de éstas la habilidad extra. Tras esto, cada columna se transforma en un inventario formado por los iconos de las habilidades en casillas, en el cual se escogen dos habilidades a equipar.

En la fase de combate se ven a los dos luchadores, su vida restante en la parte superior con una barra y dos iconos por cada personaje que representan las habilidades que llevan equipadas (y si están en cooldown) en la parte inferior.

## Modos de juego<a name="modos"></a>

### Arcade: 
El jugador se enfrenta a luchadores de IA hasta que pierda. Los luchadores IA van volviéndose más difíciles a medida que se avanza. En la fase de entrenamiento de éste, el jugador pega él sólo al saco, obteniendo dos habilidades de nivel medio-alto. En este modo solo hay una fase de entrenamiento al principio.

### 1v1: 
Dos personas luchan una contra la otra en una partida al mejor de las rondas elegidas, con el personaje que haya escogido cada uno, pudiendo escoger ambos el mismo (variando sus colores). Entre cada combate y al principio hay una fase de entrenamiento en la que cada jugador consigue habilidades que puede usar desde ese momento.

# Opciones<a name="opciones"></a>

## Configuración<a name="configuracion"></a>
En el menú de opciones el jugador puede cambiar el volumen del juego así como ver y modificar los controles básicos y de las habilidades del juego, movimiento, golpes y pausar. Además, en este menú se puede cambiar la resolución de la ventana de juego, y cambiar el modo de pantalla completa a ventana.

## Controles <a name="control"></a>
El juego se puede controlar con teclado y mando, cada uno con sus controles por defecto:

Con mando; el movimiento, saltar y agacharse es con  el joystick izquierdo o con el D-Pad. La A es un puñetazo normal, la B es un puñetazo fuerte, la X una patada normal, y la Y una patada fuerte. Las habilidades obtenidas están asignadas a los bumpers, según el jugador las coloque. El rompeguardia es con el trigger derecho y el bloqueo con el izquierdo. Si se pulsa el botón start, se abre el menú de pausa, desde el que se puede continuar la partida, abandonarla o ver los ataques del personaje del jugador que ha pausado (tan sólo si está en el modo arcade). En el modo entrenamiento, con el D-pad o joystick izquierdo se puede navegar el inventario y con la A se coge y suelta una habilidad.

Con teclado el movimiento se hace con las flechas de dirección (saltar hacia arriba y agacharse hacia abajo), los ataques básicos con Q (puñetazo normal), W (puñetazo fuerte), E (patada normal) y R (patada fuerte), las habilidades en 2 y 3 (simulando los triggers), el rompeguardia en T y bloqueo en Espacio. El menú de pausa se abre con el botón de escape. En el modo entrenamiento se navega el inventario con las flechas y se seleccionan habilidades con los botones asignados a habilidades (2 y 3).

# Jugabilidad<a name="jugabilidad"></a>

## Mecánica<a name="mecanica"></a>

El jugador puede moverse de izquierda a derecha, saltar y agacharse si intenta moverse arriba o abajo respectivamente. Puede usar ataques (puñetazos y patadas) mediante los botones principales, que harán daño a su oponente al conectar contra él. También puede usar las habilidades que consiga en el entrenamiento con los respectivos botones (triggers). Además, tiene a su disposición un rompeguardia y un bloqueo.

## Dinámica<a name="dinamica"></a>

Al principio de cada ronda hay una fase de entrenamiento en la que ambos jugadores golpean un saco de una manera que se les especifica. Al finalizar, el jugador que haya entrenado mejor elige entre dos habilidades de poder aleatorio y el otro consigue una aleatoria. Además, ambos jugadores reciben una habilidad extra de poder dependiente del número de ronda: si están en la ronda 3, su poder será de poder 3. Los porcentajes se ven influenciados por qué personaje va perdiendo en número de rondas: el jugador que va perdiendo tiene mayor probabilidad de mejores habilidades. 

Las habilidades se consiguen de forma acumulativa entre rondas: los jugadores tienen en todo momento disponibles las habilidades que han aprendido durante el combate. Puede haber equipadas 2 habilidades a la vez. Una vez una habilidad ha sido usada tiene un cooldown dependiendo de qué habilidad se trate, durante el cual no puede ser usada.
El jugador puede bloquear los ataques del otro pulsando el botón respectivo, recibiendo solo una pequeña parte del daño. 

Sin embargo, si un jugador está bloqueando y el otro usa su rompeguardia, le rompe el bloqueo tras cargar el golpe y le deja abierto a ataques. Se crea una tríada entre los ataques, el bloqueo y el rompeguardia.
Si el jugador está saltando, los movimientos básicos ejecutados al pulsar los botones principales cambiarán a versiones aéreas. Si el jugador está agachado, su movimiento es más lento, y sus ataques son similares a los normales.
El jugador tiene una barra de puntos de vida, que al llegar a 0 otorgarán un punto al rival.
IA.

## Estética<a name="estetica"></a>

El juego está ambientado en un mundo post-apocalíptico, tras un evento que dejó el mundo desertificado. El método principal de entretenimiento es la pelea de gladiadores. El juego tiene lugar en un coliseo, y el jugador controla a uno de estos gladiadores.

Los habitantes de este mundo son diversos: desde humanos supervivientes a robots avanzados u oxidados, pasando por mutantes y animales extraños e incluso alienígenas.
Los colores y diseños reflejan el estado desértico y apocalíptico del mundo, con tonos amarillentos y oscuros en un estilo pixel art en referencia a los juegos de lucha de las maquinas arcade.

La música es electrónica, con un ritmo marcado como si se tratara de tambores que incitan al combate del coliseo.

# Contenido<a name="contenido"></a>

Un menú principal, con el nombre del juego en grandes letras, con un escenario de lucha de fondo y cuatro botones: Arcade, 1vs1, opciones y salir.

Se necesitan diseños para personajes, incluyendo los sprites de movimiento y golpeo para todos ellos.
Uno o dos fondos relacionados con la estética del videojuego.
Un HUD en el que se muestre las barras de vida y los puntos de rondas.

También se necesitan sprites para indicar que el jugador ha sido golpeado en forma de estrella y otros para cada habilidad. (Bolas de energía etc).

## Escenarios<a name="escenarios"></a>
Los escenarios son campos de lucha con diferentes criaturas de este mundo en las gradas en el fondo animando a los luchadores.
En la fase de entrenamiento los jugadores están en una sala distinta a la de combate. 

## Música<a name="musica"></a>
Hay un total de 4 canciones que se repiten en bucle dentro de sus áreas, es decir, una para la pantalla de menú y selección de opciones, otra para la pantalla de entrenamiento y otras dos diferentes para el modo de combate.
Necesitamos también sonidos de golpes diferentes para cuando los luchadores golpean. Por cada personaje tendremos: uno o dos grunts (sonidos de dolor), para cuando el personaje recibe daño, y uno o dos para cuando el personaje ataca. También habrá uno o dos para cuando se conecta un golpe.

## Historia<a name="historia"></a>
Después de un accidente apocalíptico, la mayoría del mundo está desierta y entre los supervivientes la actividad más atractiva y popular es la pelea de gladiadores, en la que dos contrincantes dispuestos a ser el mejor luchan hasta que uno se proclame vencedor. Sin embargo, siempre hay unos favoritos: los más fuertes, ágiles o perspicaces. Son estos capaces de llenar los estadios hasta arriba: Mk WH00P el robot, Aisha la mutante, Mockingbird el humano y el Sujeto F10R.

* Mk WH00P es un robot creado a partir de maquinaria destruida encontrada mientras se construía un coliseo. Fue programado para entretener a la gente a falta de luchadores de verdad, pero su popularidad y brutal eficacia aseguraron su puesto como un luchador más. 

* Aisha es una mutante perteneciente a una tribu donde adoran al fuego ya que sirve de defensa ante las amenazas del apocalipsis.

* Mockingbird es un humano nacido como hijo de carroñeros y mercaderes. Su falta de medios le ha convertido en alguien sagaz e ingenioso, que siempre tiene una solución para salirse con la suya. Compite en combates para poder conseguir fama y gloria que le aseguren una vida menos dura. 

* El sujeto F10R es el resultado de los desesperados experimentos de un científico para descubrir la clave de la vida eterna, F10R era un humano que se ha fusionado por completo con una planta. Es extremadamente agresiva si se la provoca, y prefiere estar en lugares húmedos y solitarios.

## Personajes<a name="personajes"></a>
### Mk WH00P
Tiene un playstyle lento pero poderoso, con golpes contundentes y de alto empuje. Tiene una vida alta.
* Puñetazo normal: Se agacha ligeramente y tras un muy corto tiempo da un gancho hacia arriba. Daño y empujes medio, con tiempo de recuperación medio.
* Puñetazo fuerte: Junta ambas manos en un puño, golpeando en horizontal. Daño alto, poco alcance, poco empuje hacia delante y ligeramente hacia el suelo pero con recuperación media.
* Patada normal: Roza una de sus extremidades inferiores contra el suelo provocando una lluvia de chispas hacia el oponente. Tiene recuperación media, alcance medio-largo y daño medio.
* Patada fuerte: Pisa el suelo con una fuerza descomunal, alcanzando incluso a los que están un poco alejados de él. Daño bestial, pero lento y con poco rango; sin embargo, si alguien está en el suelo a cierta distancia, recibirá un poquito de daño y empuje cuando se realice el pisotón. Si impacta a alguien directamente, el empuje es algo mayor.
* (Aire) Puñetazo normal: Mk hace girar su torso, golpeando dos veces (una por cada brazo). Ambos golpes tienen daño medio-bajo y velocidad alta, teniendo el último golpe empuje medio-bajo. Dura más de lo habitual.
* (Aire) Puñetazo fuerte: Mk junta ambas manos en un puño y golpea hacia abajo. Velocidad baja, con empuje hacia abajo en diagonal enorme y daño alto. Alto período de recuperación.
* (Aire) Patada normal: Mk da dos patadas hacia abajo en diagonal, con empuje medio-bajo, daño medio-bajo y velocidad media-baja. La primera impactará cerca del torso o cuello del oponente y la segunda está dirigida a las piernas.
* (Aire) Patada fuerte: Mk transforma sus extremidades en ruedas de oruga y ataca delante suya, teniendo empuje y alcance medios, daño medio-alto y velocidad baja. Dura más de lo habitual (dropkick).
* Rompeguardia: Mk alza ambos brazos en ángulo recto, y tras un delay, los cruza, aplastando la guardia del oponente.

### Aisha
Tiene un playstyle balanceado (ni muy rápido ni muy lento), con movimientos que brillan sobre todo en el aire. Tiene una vida media.

* Puñetazo normal: Golpea con su antorcha avivando un poco su llama. Poco daño, y medio rango pero alta velocidad.
* Puñetazo fuerte: Sopla ligeramente su antorcha abrasando a su oponente haciendo un daño bastante mayor a un rango considerable, con ligero empuje y mucho periodo de recuperación.
* Patada normal: Lanza una patada que empuja considerablemente al oponente horizontalmente, es de rango medio pero con poco daño.
* Patada fuerte: Hace un barrido con su cola, haciendo daño medio con alcance medio-alto, que envía a los oponentes al aire con su empuje.
* (Aire) Puñetazo normal: Aisha blande su antorcha en diagonal abajo. Daño, empuje, alcance y velocidad medios.
* (Aire) Puñetazo fuerte: Aisha sopla su antorcha hacia abajo, creando una combustión explosiva lenta pero con mucho daño y empuje. Además, da un impulso de altura a Aisha.
* (Aire) Patada normal: Aisha extiende su pata durante un período corto de tiempo, haciendo daño medio, empuje bajo con un alcance medio.
* (Aire) Patada fuerte: Aisha da una voltereta, golpeando con ambas piernas y su cola, haciendo daño medio-bajo por cada golpe con empuje mínimo (excepto su cola al final, que tiene empuje alto).
* Rompeguardia: Aisha sujeta la antorcha sobre su cabeza, y, tras un período de espera, golpea hacia abajo con ella, incinerando la guardia de su ponente.


### Mockingbird
Sus ataques son rápidos pero de poco daño, promoviendo un playstyle de hacer combos mezclándolos. Tiene una vida baja.
* Puñetazo normal: Mockingbird apuñala con un puñal de su capa. Daño mínimo, empuje medio-bajo pero extremadamente rápido.
* Puñetazo fuerte: Con una tubería golpea delante como si fuera un bate. Daño moderado, empuje medio y velocidad media.
* Patada normal: De debajo de la capa saca una pistola oxidada y hecha a mano y dispara rápidamente un proyectil que hace poco daño, sin empuje y que tiene poco alcance.
* Patada fuerte: Un taconazo a los tobillos que lanza a su oponente hacia arriba en diagonal, con un daño medio y velocidad media-baja.
* (Aire) Puñetazo normal: Saca la mano de su manta y hace un karate chop de duración media, daño medio y empuje bajo.
* (Aire) Puñetazo fuerte: Da tres puñaladas rápidas en diagonal hacia abajo con mínimo empuje (excepto la última, con empuje bajo-medio), cada una con daño bajo.
* (Aire) Patada normal: Da una patada en horizontal con una cuchilla oculta. Daño bajo, pero rápida y con un ligero empuje hacia arriba.
* (Aire) Patada fuerte: Saca de debajo de su capa petardos que explotan al instante, haciendo daño medio con empuje fuerte hacia abajo en diagonal pero con bastante periodo de recuperación.
* Rompeguardia: Con una palanca engancha los brazos de su oponente y tira, abriendo sus defensas. Tiene un rango ligeramente mayor que el resto de rompeguardias.



### Sujeto F10R
Es capaz de atacar desde muy lejos, evitando que sus oponentes se acerquen, tiene el rol de zoner. Tiene una vida media-baja.
* Puño normal: F10R adelanta la cabeza y muerde rápidamente. Poco daño, empuje y alcance, pero gran velocidad.
* Puño fuerte: F10R extiende una zarza desde su brazo, haciendo daño y moderado a una rango considerable, con poco empuje y un periodo de recuperación medio.
* Patada normal: F10R extiende grandes espinas nudosas de sus piernas, mientras se arraiga ligeramente para estabilizarse, con daño y empuje buenos, pero con poco rango y velocidad media.
* Patada fuerte: F10R extiende raíces al suelo, que salen a cierta distancia suya haciendo daño y empuje vertical elevado, pero siendo lento y a una distancia fija.
* (Aire) Puño normal: F10R expulsa esporas a su alrededor, haciendo daño en un área amplia. Daño bajo, rango medio, alcance de 360 grados con empuje considerable y velocidad media-rápida.
* (Aire) Puño fuerte: F10R crea una raíz que va en diagonal hacia abajo y hacia delante suya. Mucho alcance y daño medio, pero empuje mínimo y bastante tiempo de recuperación.
* (Aire) Patada normal: F10R extiende espinas debajo suya, haciendo poco daño y empuje a quien impacte. Tiene velocidad y duración media, un alcance muy pobre, pero también empuja hacia arriba a F10R, dándole más tiempo para reposicionarse en el aire.
* (Aire) Patada fuerte: F10R ata raíces en forma de nudo debajo suya, haciendo mucho daño a los que impacte. Larga duración, alcance medio-alto, daño medio-alto y recuperación media.
* Rompeguardia: Hace crecer una flor en sus manos, esta explota en mucho polen, rompiendo la guardia del oponente, largo alcance.

 
# Habilidades<a name="habilidades"></a>
### NIVEL 5:

* Megaton Grip: Da un golpe de poco rango que deja estático al jugador mientras lo ejecuta y si impacta aturde al objetivo. Tras un tiempo aturdido en el cual recibe daño, se produce una explosión que daña y empuja al enemigo muy lejos.
Estéticamente, serían varias explosiones de fuego verdes, que al conectar mantienen agarrado al oponente y tras el daño continuo, hay una llamarada verde con rayos que empuja lejos y daña. Daño alto, cooldown alto y rango bajo.

* (SIN IMPLEMENTAR) Counter: Adopta una postura defensiva y aparece una espada en vertical durante un momento en el cual si es golpeado devuelve un daño fijo. El golpe del counter es un tajo de la espada que impacta contra el suelo y levanta el suelo.

* Seismic Shock: Hace que tiemble el suelo, si ese primer golpe conecta con el oponente lo aturde y en el fondo se ven rocas volar hacia arriba. Después de un momento, caen rocas en la posición del adversario de uno en uno. Entre cada golpe da tiempo a bloquear el siguiente. Rango medio, alcance máximo y cooldown alto.

* (SIN IMPLEMENTAR) Bersaken Mode: El personaje comienza a canalizar un puñetazo durante un rato. Durante este tiempo el jugador puede aporrear botones para aumentar su potencia. El puñetazo es muy ancho y ocupa gran parte de la pantalla. El otro jugador puede golpearle pero no se acaba la canalización. El puñetazo no se puede bloquear pero sí saltar para esquivar.

### NIVEL 4:

* Explosive Willpower: Lanza unas ondas de choque de aire a ambos lados del jugador. Si impactan en el oponente le causan daño medio-bajo, con empuje altísimo que desplaza al oponente lejos del jugador. Daño medio, cooldown medio-alto, alcance medio.

* (SIN IMPLEMENTAR) Shell Power: Escudo que te defiende de el levantamiento y aturdimiento, tanto de cualquier daño que cause como efecto (aturdimiento, levantamiento, etc). 
Patadas voladoras: Cooldown de 8 seg. Es como el golpe con dash pero dos veces seguidas (permite combo de dar al botón xa hacer más daño en el segundo golpe, añadiendo daño por valor de golpe y medio extra).

* Nado Kick: Una patada giratoria con explosiones verdes, durante la cual el personaje levita ligeramente y tiene control absoluto de movimiento lateral. Si golpea al rival con la patada, le empuja mucho. Daño muy alto, cooldown alto, alcance muy alto.

* (SIN IMPLEMENTAR) Maniac: Una vez activa, el daño que haces aumenta con golpes consecutivos al adversario. El bonus se reinicia cuando te golpean o se acaba el efecto, lo que causa que la habilidad entre a enfriamiento.

* (SIN IMPLEMENTAR) Bubble Shield: Escudo que protege al jugador de x daño, rompiéndose una vez alcanza ese valor. Cooldown medio/alto.

* Flying Kicks: Lanza dos patadas voladoras, la primera al aire y la segunda al suelo, que provoca un temblor en una zona cercana al aterrizaje del jugador. Se puede elegir la dirección de éstas. Daño alto, alcance muy alto y cooldown alto.

### NIVEL 3:

* (SIN IMPLEMENTAR) Random Rage: Se ejecuta una habilidad random. Tiene un cooldown medio.

* (SIN IMPLEMENTAR) Doping: Aumenta la velocidad de movimiento del personaje durante un tiempo determinado. Esto incluye la velocidad de salto y de caída.

* Mina: Lanza una mina a una distancia medio-alta, que si impacta al jugador le provoca empuje, daño y noqueo bajos. Después se establece en el suelo como una mina de proximidad medio enterrada que emite una luz de detección. Si el enemigo se acerca a su rango, la mina explota, provocando un empuje medio hacia atrás del oponente y un daño medio-alto. Cooldown medio, alcance alto y daño medio-alto.

* HookShoot: Lanza gancho que si impacta con el rival lo atrae hacia él, pensado para hacer combo con golpes difíciles de dar por rango muy corto. Cooldown medio-alto, daño bajo, alcance alto.

* Hail Ball: Lanza un proyectil de hielo de velocidad lenta y bloqueable, que si impacta, congela al enemigo durante x segundos, impidiendo toda clase de acción por parte del oponente.

* (SIN IMPLEMENTAR) Wounded Soldier: Una vez activa, el daño que recibe el jugador se guarda. Una vez acabado, el jugador se cura un porcentaje de este daño.

* Toxic Syrup : Lanza una poción como proyectil, que deja una nube de veneno. Esta nube envenena al jugador enemigo y le baja la defensa temporalmente.

* (SIN IMPLEMENTAR) Knife dance: Lanza 3 sables al cielo a la vez. Tras esto, los sables van cayendo en intervalos de x segundos, cad uno más alejado del lugar de lanzamiento inicial.

* Knock Down: Da un placaje de aspecto verde que atraviesa la guardia del enemigo, le empuja hacia atrás y le hace algo de daño. Daño medio-alto, cooldown medio, alcance bajo.

### NIVEL 2:
* Acid Spit: Lanza una botella de líquido corrosivo verde que hace daño medio si golpea al oponente y cae en parábola. Donde impacta se rompe y genera un charco de ácido que hace daño mínimo e interrumpe a quien está dentro.

* Dash: Dashea hacia delante o detrás con cooldown alto. Permite alejarse o acercarse al oponente según la situación.

* Knockback: habilidad que al ser usada empuja al otro jugador lejos de ti para dar una especie de tregua. Es una explosión de color verde que abarca la delantera del jugador. Daño bajo, cooldown alto, alcance bajo.

* (SIN IMPLEMENTAR) Sand Attack: levanta arena y se la lanza al rival, bajándole la velocidad unos segundos.

* Vampiric Strike: Da un golpe de poco daño que recupera un porcentaje de la barra de vida al que lo ha usado, si conecta contra el oponente. Estéticamente, una garra roja con vórtice bermejo pequeño con pinchos hacia delante, y una luz roja tenue que aparece para indicar la curación. Daño medio-bajo, cooldown medio-alto y alcance pequeño.

* Laser Lineal: Raya de color rojo que cruza la pantalla horizontalmente, haciendo poco daño. Cooldown medio, alcance medio-alto y daño bajo.

### NIVEL 1:
* Shrug Off: Permite anular el daño de un ataque enemigo tras su activación. Aparece un icono encima de la cabeza del jugador que lo lanza con forma de persona indiferente.

* Reaching Strike: Aparece un puño gigante en dirección al oponente. Un puñetazo normal con un rango elevado, daño bajo y cooldown medio.

* More Power: Al activarse, potencia el daño del siguiente golpe por un multiplicador específico. Entra en cooldown al ser activado, no al realizar el ataque potenciado. Sale un icono encima del jugador con forma de humano exaltado. Tiene cooldown alto.

* Chicken Little: Lanza un pollo en diagonal descendente que persigue al oponente, que le empuja al impactar, haciendo un daño y sonido ridículos. Tiene cooldown medio-bajo, daño 1, y máximo alcance.

## Habilidades propuestas/descartadas
Una habilidad que sea una patada girando (el jugador queda levitando ligeramente en el aire y se puede mover, o se mueve en una dirección constantemente).
Habilidad de puño o patada nivel 1: Cuando se pulsa el botón asignado el jugador es desplazado en la dirección del oponente, a ras de suelo, lanzando un puñetazo o patada. Permite dar un golpe a una distancia mayor de lo normal o ser usada para reducir distancias.
Habilidad de lanzar una onda de energía hacia delante. 
Habilidad que hace que el personaje tenga super-armor (los golpes de su oponente no le cancelan los suyos). 
Habilidad que hace que el personaje sea inmune a los rompeguardias, stuneando a su oponente durante un rato. 
Habilidad que activa es combate rítmico: Si el jugador presiona el botón de ataque justo cuando conecta su ataque con el contrincante, es más potente y le permite atacar más rápido. Con cada golpe, el “ritmo” se vuelve más difícil de seguir (dejando menor margen de tiempo para encadenar acciones correctamente).

## Referencias
* Saga de Videojuegos Tekken
* Saga de Videojuegos Street Fighter
* Plants vs Zombies (f10r)  
* etc

