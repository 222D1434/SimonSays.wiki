UNIVERSIDAD EUROPEA DE MADRID
FACULTAD DE CIENCIAS
INGENIERIA DE SISTEMAS
PROYECTO DE INGENIERIA
PROPUESTA DE PROYECTO
Ramy Jamil Elias
Juan Andres Pondal Toledo
Madrid 30 de abril de 2023
INTRODUCCION
Simon Says Arduino es una versión moderna del clásico juego de memoria que todos
conocemos y amamos. En este proyecto, combinamos el poder de Arduino, una plataforma
de microcontrolador versátil, con el juego de Simon Says. Usando las capacidades de
Arduino, hemos creado un sistema fácil de usar que te permite interactuar con el juego
usando botones y LED. A medida que avanzas por los niveles, el juego presentará una
secuencia de luces de colores y los sonidos correspondientes. La tarea del usuario es imitar
y repetir la secuencia correctamente. Con cada
repetición exitosa, el juego se vuelve más desafiante, poniendo a prueba los límites de la
memoria.
Simon Says es un juego de memoria clásico que generalmente se juega con un grupo de
personas, pero también puede ser disfrutado por un solo jugador. El juego involucra una
secuencia de colores, sonidos o acciones que son presentadas por un líder (Simón) y deben
ser replicadas por los jugadores. Sin embargo, hay un problema: los jugadores solo deben
imitar la secuencia cuando el líder dice explícitamente "Simón dice". Si los jugadores siguen
un comando sin el prefacio, son eliminados del juego.
En la versión para un jugador, asumes el papel tanto de Simon como del jugador. El juego
comienza con una secuencia simple que consta de un color, sonido o acción. Observas y
memorizas la secuencia presentada por "Simon" y luego la replicas correctamente
presionando los botones correspondientes o realizando las acciones requeridas. A medida
que avanza el juego, las secuencias se vuelven más largas y complejas, disenado para
poner a prueba tu memoria y tu concentración. Cada replicación exitosa le otorga un punto y
le permite pasar al siguiente nivel. Sin embargo, un solo error finaliza el juego y se registra
su puntuación.
El objetivo del juego de un solo jugador Simon Says es lograr la puntuación más alta posible
repitiendo con precisión las secuencias cada vez mayores. Es un juego que ejercita la
memoria, concentración y habilidades de pensamiento rápido del usuario. Este proyecto
ofrece una excelente oportunidad para iniciarse en el mundo de la electrónica y la
programación. Al ensamblar el circuito, cablear los componentes y programar el Arduino,
obtenemos una valiosa experiencia práctica y aprendemos los fundamentos de la
integración de hardware y software creando una excelente práctica para ampliar nuestro
conocimientos.
PLANIFICACION DEL PROYECTO
Día 1: Investigación y Planificación
● Familiarízate con las reglas, la mecánica y el modo de juego de Simon Says.
● Investigar Arduino y sus capacidades para crear juegos interactivos.
● Planificar la estructura general y los componentes necesarios para el juego.
Día 2: Reunir materiales
● Hacer una lista de los componentes necesarios, como la placa Arduino, los LED, los
botones, las resistencias y los cables de puente.
● Compra o reúne los materiales necesarios.
Día 3: Configuracion del entorno Arduino
● Instalar Arduino IDE (Entorno de desarrollo integrado).
● Comprobar la conexion con el dispositivo fisico
Día 4: Diseño y Montaje de Circuitos
● Disenar el circuito para el juego.
● Ensamblaje del circuito en una placa de prueba, conectando LED y botones a la
placa Arduino.
Día 5: Escribir el Código - Funcionalidad Básica
● Comenzar la codificacion de la funcionalidad básica del juego.
● Definir variables y configuraciones de pines.
● Implementar la lógica para generar secuencias aleatorias y verificar la entrada del
jugador.
Día 6-10: Desarrollo de código - Mecánica del juego
● Expandir el código para manejar diferentes niveles y aumentar la dificultad.
● Incorporar temporización y retrasos para crear la visualización de la secuencia y las
indicaciones de entrada del usuario.
● Agregar efectos de sonido.
Día 11-15: Pruebas y depuración
● Probar la funcionalidad del juego en su placa Arduino.
● Depurar cualquier problema o error en el código.
● Ajustar el tiempo y la capacidad de respuesta del juego para garantizar una
experiencia de juego fluida.
Día 16-20: Interfaz de usuario y elementos visuales
● Mejorar la interfaz de usuario implementando comentarios visuales mediante LED.
● Diseñar e implementar atractivas secuencias LED para cada nivel.
● Ajustar los patrones de brillo y color para que coincidan con la estética deseada.
Día 21-25: Refinamiento y Optimización
● Optimizar el código para la eficiencia y el rendimiento.
● Revisar la mecánica del juego y la experiencia del usuario, haciendo los ajustes
necesarios.
● Realizar pruebas de juego para identificar y corregir cualquier error o falla restante.
Día 26-30: Documentación y Finalización
● Documentar el diagrama del circuito, los componentes utilizados y las conexiones de
cableado.
● Escribir una guía paso a paso clara y concisa para armar el juego.
● Preparar un archivo que explique el proyecto, su propósito y cómo usarlo.
PASOS A SEGUIR
Proceso de diseño, desarrollo e implementación de un juego Simon Says en Arduino.
Fase de diseño
● Definir el concepto general y los objetivos del juego.
● Determinar los componentes necesarios, como LED, botones, resistencias y
una placa Arduino.
● Crear un diagrama de circuito que ilustre las conexiones y el diseño de los
componentes.
● Diseñar la interfaz de usuario, incluida la ubicación de los botones y los LED
en el tablero de juego.
● Planifiquar la mecánica del juego, como la generación de secuencias
aleatorias, la verificación de la entrada del usuario y la progresión de nivel.
Fase de desarrollo
● Configurar el entorno Arduino instalando el IDE de Arduino y conectando la
placa Arduino a su computadora.
● Comienzar a codificar la funcionalidad del juego en el IDE de Arduino.
● Escribir código para controlar los LED y los botones, generar secuencias
aleatorias y verificar la entrada del jugador.
● Implementar la lógica para la progresión de nivel y la escala de dificultad.
● Probar y depurar el código sobre la marcha, comprobando que cada
componente y función actue correctamente.
Fase de implementación
● Ensamblar el circuito físico basado en el diagrama de circuito diseñado.
● Conectar los LED y los botones a los pines apropiados en la placa Arduino.
● Volver a verificar las conexiones de cableado para verificar su precisión y
ubicación adecuada.
● Cargar el código finalizado en la placa Arduino.
● Probar la funcionalidad del juego en el hardware físico, verificando que los
LED se enciendan y los botones registren la entrada correctamente.
● Iterar y depurar cualquier problema que surja durante las pruebas.
● Ajustar la mecánica del juego y el tiempo para una experiencia de usuario
óptima.
● Una vez que esté satisfecho con el rendimiento, asegurar los componentes y
el cableado en un gabinete o tablero de juego adecuado.
Pruebas de usuario y refinamiento
● Exponer a nuevos usuarios a probar el juego Simon Says.
● Recopilar comentarios sobre la jugabilidad, la usabilidad y cualquier error o
mejora que se pueda realizar.
● Analizar los comentarios y realice los ajustes necesarios en el código y el
diseño físico.
● Repetir los ciclos de prueba y refinamiento hasta que el juego cumpla con los
estándares de calidad y jugabilidad deseados.
.
NECESIDADES DEL USUARIO
Jugabilidad atractiva: los usuarios esperan que el juego sea desafiante y entretenido,
proporcionando una experiencia agradable que ponga a prueba su memoria y sus reflejos.
Instrucciones claras: los usuarios requieren instrucciones claras y concisas sobre cómo
jugar, incluidas las reglas, los objetivos y cualquier comando específico o acción de botón.
Interfaz de usuario intuitiva: el juego debe tener una interfaz fácil de usar que sea fácil de
entender y navegar. Se deben proporcionar etiquetas o indicadores claros para los botones,
LED y cualquier otro componente involucrado en el juego.
Niveles de dificultad variados: los usuarios aprecian una curva de dificultad progresiva en el
juego, donde las secuencias se vuelven más largas o más complejas a medida que
avanzan. El juego debe ofrecer un desafío que se pueda ajustar para adaptarse a diferentes
niveles de habilidad.
Seguimiento y progresión de la puntuación: los usuarios necesitan un sistema que realice
un seguimiento de su puntuación o progreso, lo que les permite ver su rendimiento y mejora
a lo largo del tiempo.
Confiabilidad y Estabilidad: Los usuarios esperan que el juego se ejecute de manera
confiable y sin interrupciones ni bloqueos. El juego debe ser estable, lo que garantiza un
rendimiento constante en varias sesiones.
Portabilidad: los usuarios pueden valorar la capacidad de transportar fácilmente el juego, ya
sea a través de un diseño compacto o la capacidad de funcionar con batería.
USER STORY
Como entusiasta de los juegos, quiero jugar un juego de Simon Says en una placa Arduino
para probar mi memoria y tener una experiencia de juego interactiva.
Criterios de aceptación:
● El juego debe presentar una secuencia de colores generados aleatoriamente
mediante LED.
● Debería poder imitar la secuencia presionando los botones correspondientes en la
placa Arduino.
● El juego debería verificar mi entrada y proporcionar comentarios sobre si coincide
con la secuencia generada.
● El nivel de dificultad debería aumentar a medida que reproduzco con éxito cada
secuencia.
● El juego debe realizar un seguimiento de mi puntaje y mostrarlo después de cada
ronda.
● Los LED deben iluminarse de manera visualmente atractiva, mejorando la
experiencia de juego.
● El juego debe tener una interfaz clara e intuitiva, que me permita entender fácilmente
las reglas y progresar a través de los niveles.
● El juego Arduino Simon Says debe ser confiable y receptivo, sin retrasos ni
imprecisiones en el juego.
Flujo de usuario
● Como usuario, enciendo la placa Arduino y ejecuto el juego Simon Says.
● El juego me da la bienvenida con un breve mensaje o animación, indicando que está
listo para jugar.
● Observo la secuencia de colores que muestran los LED, prestando mucha atención
a su orden y sincronización.
● Después de que termina la secuencia, la replico presionando los botones
correspondientes en el orden correcto.
● El juego verifica mi entrada y proporciona comentarios inmediatos. Si cometí un
error, me informa que la secuencia fue incorrecta.
● Si reproduzco con éxito la secuencia, el juego me recompensa con un punto y pasa
al siguiente nivel, aumentando la complejidad de la secuencia.
● Al final de cada ronda o cuando decido detenerme, el juego muestra mi puntaje final,
mostrando mi puntuacion.
● Si quiero volver a jugar, puedo reiniciar el juego presionando un botón designado.
REQUISITOS DE IMPLEMENTACION
Arduino Board: el componente principal del proyecto, como Arduino Uno o Arduino Nano,
para servir como el cerebro del juego.
LED (diodos emisores de luz): se requieren LED de diferentes colores para representar las
secuencias de Simon Says.
Botones: se necesitan botones momentáneos para que los jugadores ingresen sus
respuestas e imiten las secuencias de Simon Says.
Resistencias: necesitará resistencias para limitar la corriente que fluye a través de los LED y
protegerlos de daños. Los valores de la resistencia pueden variar según los LED específicos
utilizados y el voltaje de la fuente de alimentación.
Cables de puente: estos cables se utilizarán para conectar los componentes en una placa.
Cable USB: se requiere un cable USB para conectar la placa Arduino a su computadora
para programación y fuente de alimentación.
Computadora con Arduino IDE: necesitará una computadora para escribir, compilar y cargar
el código en la placa Arduino utilizando Arduino IDE (Entorno de desarrollo integrado).
Fuente de alimentación: según el diseño, es posible que necesite una fuente de
alimentación para proporcionar el voltaje y la corriente necesarios para la placa Arduino y
los LED. Puede ser una fuente de alimentación USB o una fuente de alimentación externa.