# Semana 1 (09/02/2026 - 15/02/2026)
La semana pasada estuve trabajando en el primer capítulo de la memoria de TFG, y no pude dedicarle mucho tiempo al código.

También estuve buscando formas de que el robot escuchurá y hablará de forma más fluida pero para piper hay muy pocos modelos de voz dispobles ya hechos.

Por otro lado, he buscado la hoja de espeficaciones del controlador L298N para entender cómo conectar las cosas y he encontrada la siguiente página con suficiente información. [Controlador Motor L298N](https://www.handsontec.com/dataspecs/L298N%20Motor%20Driver.pdf)


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a267e546-b880-45e6-8467-493566c823d0" width="50%">
</p>

<br>

Los pines de las raspberry que llevo utilizados hasta el momento son:

- [x] Pin 3.3V (1) -> Pantalla led
- [x] Pin 5V (2) -> Botón apagado 
- [ ] Pin GPIO2 (3) 
- [ ] Pin 5V (4)  
- [x] Pin GPIO3 (5) -> Botón apagado
- [ ] Pin GND (6)
- [ ] Pin GPIO4 (7)
- [ ] Pin GPIO14 (8)  
- [x] Pin GND (9) -> Botón apagado
- [ ] Pin GPIO15 (10) 
- [ ] Pin GPIO17 (11) 
- [ ] Pin GPIO18 (12) 
- [x] Pin GPIO13 (13) -> Botón apagado
- [ ] Pin GND (14)
- [ ] Pin GPIO22 (15) 
- [x] Pin GPIO23 (16) -> Pantalla led (DC)
- [ ] Pin 3.3V (17)
- [x] Pin GPIO24 (18) -> Pantalla led (Reset) 
- [x] Pin GPIO10 (19) -> Pantalla led (MOSI)
- [ ] Pin GND (20) 
- [x] Pin GPIO9 (21) -> Pantalla led (MISO)
- [ ] Pin GPIO25 (22)  
- [x] Pin GPIO11 (23) -> Pantalla led (CLK)
- [x] Pin GPIO8 (24) -> Pantalla led (CS) 
- [ ] Pin GND (25) 
- [ ] Pin GPIO27 (26) 
- [ ] Pin DNC (27) 
- [ ] Pin DNC (28) 
- [ ] Pin GPIO5 (29)
- [ ] Pin GND (30) 
- [x] Pin GPIO6 (31) Rueda 2
- [ ] Pin GPIO12 (32) 
- [x] Pin GPIO13 (33) -> Rueda 2
- [ ] Pin GND (34) 
- [x] Pin GPIO19 (35) -> Led de encendido
- [x] Pin GPIO16 (36) -> Led de encendido
- [ ] Pin GPIO26 (37)
- [x] Pin GPIO20 (38) -> Rueda 1
- [x] Pin GPIO39 (39) -> Botón apagado
- [x] Pin GPIO21 (40) -> Rueda 1

<br>

Para alimentar el controlador necesito 12 voltios por lo que he usado un cargador antiguo que tenía por casa.

Para poder conectar el cargador al controlador he tendido que pelar el cable.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/daac15d7-b970-4149-bb45-7c9276f5d405" width="30%">
</p>

<br>

Así es como se va el controlador conectado a la rueda:


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/92e04406-c0cf-4ecf-bc9e-b7fe677bc1f7" width="70%">
</p>

<br>

Como el motor no se ha encendido, tengo que usar el multímetro para ver si se está conectado mal algun cable.

Mientras arreglo eso, voy a empezar con el desarrollo de los juegos.

Como estoy trabajando con la raspberry voy a usar la librería [pygame](https://www.pygame.org/news) de python para programar los juegos ya que no es muy pesado.

Para instalarlo:

``` bash 
sudo apt install python3-pygame
``` 


***
# Semana 2 (16/02/2026 - 22/02/2026)

Ya me ha llegado la pila para el multímetro, por lo que ya puedo comprobar la polaridad de los cables.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/45acf9a0-12a2-4786-86e0-357e44ef9de1" width="60%">
</p>

Al hacer las mediciones, me di cuenta de que estaba poniendo los cables al revés, el gnd en el vcc y vicersa.


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b8181be3-e3b1-45bf-acdd-feeba3d2fac5" width="60%">
</p>

Si el voltaje es positivo, el cable que es medido por la pata roja es VCC, en mi caso estaba usando el contrario.  

Una vez he arreglado las conexiones, se ha encendido el led del controlador:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/926d74d5-98fb-4ba0-8370-a181a0aa42ff" width="60%">
</p>

Rueda en funcionamiento:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d1ee5ca-a232-4ec9-8df0-b36940e2a9c3" width="60%">
</p>

<br>

Para los juegos he encotrado un ejemplo para generar un juego de memoria en el siguiente repo: [juego memoria](https://github.com/parzibyte/memoria-python)

Este es el ejemplo que dan:


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5b684df-128f-4e05-a68f-814c2f4e7bac" width="50%">
</p>

Lo he cambiado un poco la interaz para hacerlo más interactivo:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc1764dc-ca27-4a11-af22-307d5e8ae286" width="50%">
</p>

<br>

Añadiendo alguna mejora:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ff7e87e2-f29f-42f0-8cf2-9c0244a88fa5" width="50%">
</p>

<br>

***
# Semana 3 (23/02/2026 - 28/02/2026)


El modo de interacción offline va un poco lento en la primera intervención por lo que voy a probar con otro modelo de TTS a ver si va más rápido.

Para ello he tenido que instalar:

``` bash
sudo apt install libttspico-utils -y

``` 

Para hacer una prueba de que funciona:

``` bash
pico2wave es-ES -w=prueba.wav "Hola, esto es una prueba en Raspberry Pi" && aplay prueba.wav
``` 

He encontrado esta informacion aquí: [picotts](https://forums.raspberrypi.com/viewtopic.php?t=220494)

<br>

Funcionamiento:

<br>

https://github.com/user-attachments/assets/5b91ca0d-b5dd-4d78-96a0-18676a7917a4

<br>

Una vez que me ha funcionado picotts con bastante soltura, voy a empezar con una conversación un poco más fluida. Para ello voy a usar la biblioteca **speech_recognition** que funciona de forma online.

Como es algo más pesado, el cerebro de la operación va a ser mi portátil **(servidor)** y la raspberry **(cliente)** va a hacer peticiones para las respuestas.






