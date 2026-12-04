# Primer proyecto "Doblete intermitente" : esta hecho con el simulador de Arduino en Tinkercad.

Consiste en dos diodos led que se tienen que encender simultáneamente en un lapso de 1 segundo en un bucle , en este programa también usamos dos resistencias de 220 Ω para protegerlos , para el montaje necesitamos una placa protoboard y se ponen los componentes sobre ella , se conectan los cables primero se conecta GND (Con un cable negro a poder ser) el cable GND tiene que estar debajo de el segundo diodo LED y el resto de cables se ve como se colocan en la imagen de abajo. 

<img width="1074" height="468" alt="image" src="https://github.com/user-attachments/assets/2f4b3c29-e681-4580-a0c2-7f0e591bf402" />

En este ejercicio trabajamos estos scripts : Void Setup y Void Loop - Se usan para estructurar un programa , Void setup se usa para decirle a un programa lo que tiene que hacer al iniciarse para luego dar paso al loop , en este caso en el setup le damos corriente a los pines 12 y 13 (También se puede dar el imput para recibir datos ).En void loop se pone básicamente el programa para que se ejecute en bucle.
Delay - Delay se usa para que el programa espere antes de su siguiente acción.
Digital Write - Digital write se usa para dar ordenes a los pines y ponerlos en High o Low por ejemplo.


# Segundo proyecto "Pulsador" : esta hecho con el simulador de Arduino en Tinkercad.

Consiste en una estructura principal de un pulsador , que cuando se aprieta , apaga el LED , si no el LED esta encendido , en este programa también usamos resistencias de 220 Ω para proteger el montaje y los cables van conectados como se ve abajo en la foto pero como novedad se usa un cable para el pin de 5V para darle energía a el pulsador.

<img width="897" height="455" alt="image" src="https://github.com/user-attachments/assets/566012ad-1e4e-4c2d-9f3d-bdd76af50526" />
 
En este ejercicio trabajamos estos scripts : -  #Define para definir una variable , Int que se usa también para definir una variable de tipo entero, If es una estructura condicional que funciona algo así : Es un "SI" , (Ej) si este pulsador esta encendido apago la luz etc.


# Tercer proyecto " Potenciómetro. Monitor serie." : esta hecho en físico.

Esta practica consiste en usar un potenciómetro para ver en el portátil el valor que marca al girarlo , el potenciómetro es un dispositivo que se puede rotar para subir o bajar el valor que marca , marca valores decimales asique se usan pines analógicos para su lectura , los potenciómetros pueden ser útiles por ejemplo para controlar la intensidad de algo como por ejemplo el volumen que produce un altavoz o la intensidad de una pistola de masajes.

<img width="448" height="280" alt="image" src="https://github.com/user-attachments/assets/bcea4ab8-2eec-4083-8e88-e07652472faf" />

https://www.youtube.com/watch?v=u_LzLcUyPQk

En esta practica usamos los scripts - Float , es una variable que puede tener valores decimales - Serialbegin y Serialprintnl , se usan para mostrar valores en la pantalla del ordenador - AnalogRead , para leer valores en los pines Analógicos.


# Cuarto proyecto "Mapeado de datos del potenciómetro." : esta hecho en físico.

Esta practica es igual que la anterior en montaje y prácticamente en código , pero se usa el script del mapeado.

<img width="432" height="398" alt="image" src="https://github.com/user-attachments/assets/5f6f1579-06f1-4611-b40d-a2203a70a19a" />

https://www.youtube.com/watch?v=FqHJXZcOIXY

Aquí usamos solo el script de el mapeado que consiste : En que dos valores diferentes sean equivalentes quitando así los números decimales y estos se aproximan para dejar el numero redondeado sin decimales.


# Quinto proyecto "PWM" : esta hecho en físico.

En esta practica hay que usar un potenciómetro para controlar la intensidad de una luz LED, cuando aumentemos el valor del potenciómetro aumentara el brillo del diodo LED y si el valor disminuye el brillo se apagara lentamente hasta no iluminarse, este reto usa un diodo LED y un potenciometro también se usa una resistencia de 220 Ω varios cables etc .

<img width="925" height="407" alt="image" src="https://github.com/user-attachments/assets/f2177929-98a9-46b6-9fd7-9363f10cb4ce" />

https://www.youtube.com/watch?v=ZORLppsyEgE

En esta practica no se usan scripts nuevos.


# Reto no guiado 1 : Esta hecho en fisico.

Esta practica es la fusión de todos los anteriores proyecto usando un poco de cada uno , consiste en controlar el brillo de 5 diodos LED haciendo que cuando uno se encienda totalmente al girar el potenciómetro el siguiente comience a iluminarse y en reversa , si se baja el valor del potenciómetro disminuirá el brillo hasta apagarse. Para este proyecto se usan 5 diodos una resistencia de 220 Ω el potenciómetro y bastantes cables y resistencias.

<img width="522" height="391" alt="image" src="https://github.com/user-attachments/assets/b9c55473-e0b4-43fd-9b99-2450f89389e4" />


<img width="4000" height="2250" alt="20261023_115924" src="https://github.com/user-attachments/assets/ab5c1f0a-ee23-4a5c-9cb3-fc404b4b9eaa" />

https://www.youtube.com/watch?v=Mg_up4jKXAc

En este proyecto no se usan scripts nuevos se usan todos los vistos hasta el momento.


 # Sexto proyecto Ultrasonidos : Esta hecho en físico.

En este proyecto vamos a usar un sensor de ultrasonidos : La función de el Ultrasonidos es detectar objetos en frente suya sea cual sea , logra esto al lanzar sonidos y medir cuanto tardan en volver y esto determina la distancia a la que esta este objeto . En esta practica se  debe conectar el ultrasonidos teniendo en cuenta el PIN ya que el ultrasonidos tiene cuatro , de alimentacion son el PIN VCC y el PIN GND , y los de información son el PIN ECHO y PIN Trigger , y el ultrasonidos una vez conectado correctamente tiene que detectar un objeto delante suya y si es así se encenderá un diodo LED y si se aleja se apagara , se usa también una resistencia de 220 Ω .

<img width="559" height="495" alt="image" src="https://github.com/user-attachments/assets/3dd29791-57a9-4db6-a26a-cc49cebb7bc2" />

<img width="4000" height="2250" alt="Foto Ultrasonidos" src="https://github.com/user-attachments/assets/26a8cc0e-be72-45f2-a3f2-1e0a20929423" />

(Video)

 En este programa se usan los scripts : Se usa por primera vez una librería , las librerías son códigos y funciones hechas previamente que se suman para funcionar como los comandos basicos.


 # Reto no guiado 2.

El reto consiste en hacer que dos diodos LED se enciendan simultáneamente cuando el sensor de Ultrasonidos detecte a un objeto que se acerque a el , pero los Diodos deben de empezar encendiéndose con una intensidad baja y subir la intensidad conforme el objeto se acerque , para esto usamos el mapeado y el circuito es similar al de la practica anterior pero con 2 diodos LED.

<img width="372" height="536" alt="image" src="https://github.com/user-attachments/assets/d83ae6d6-6f0b-4417-b4ff-a2aaaac16d5f" />

<img width="467" height="346" alt="image" src="https://github.com/user-attachments/assets/ef25ad06-a2c4-47ca-a683-8d4833d3ab47" />

<img width="4000" height="2250" alt="20261202_133204" src="https://github.com/user-attachments/assets/5c9b0153-b31b-4dea-9612-214e9c496a04" />

(Video)

Este programa no usa nada nuevo , al ser un reto guiado usa los conocimientos adquiridos anteriormente.


 # Reto no guiado 3.

.

.

Este programa no usa nada nuevo , al ser un reto guiado usa los conocimientos adquiridos anteriormente.


# Reto no guiado 4.


# Reto no guiado 4.

 
# Reto no guiado 4.
