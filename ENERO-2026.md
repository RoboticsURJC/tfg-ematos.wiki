# Semana 2 (05/01/2026 - 11/01/2026)

Esta semana intentaré dejar a punto el LCD de la "cara" del robot.

:warning: Para poder usar el LCD hay que tener en cuenta que hay que alimentar con 3.3V, cosa muy imporantante porque sino se puede quemar.
 
Adjunto esquema de los pines de la raspberry para poder ver los pines que tiene.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b1bb4c0-9a74-4e8b-85d8-333277912360" width="50%">
</p>

<br>

Como necesito conectar pines como MISO o SCK he encontrado un esquema de pines detallado para aclararme mejor como conectar los cables de la LCD a la raspberry.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ebe30d0d-f0d0-4bc9-8d07-2927a62d0bac" width="70%">
</p>

<br>

La información la he encontrado en esta página: [conexiones](https://www.luisllamas.es/pinput-raspberry-pi/)

Gracias a estos esquemas he podido conectar el LCD aunque he tenido un fallo al conectar un pin del led. 

Para comprar que está bien

Hay que conetarlo al pin 3.3V


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/52ed0492-ca7f-4242-af4d-be61de0fa76a" width="70%">
</p>

<br>

Una vez conectado el led correctamente se ha encendido el display:


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/205c92d1-cb38-49cc-8229-81c1d38b636c" width="50%">
</p>

<br> 


Los pines que he utilizado son: 

``` bash

MOSI (SDI) = PIN 19
MISO (SDO) = PIN 21
CLK (SCK) = PIN 23
CS = PIN 24
VCC = 3.3V
GND = GND
DC = PIN 16
RESET = PIN 18
LED = PIN 1

```

He tenido que instalar libreria de **adafruit_ili9341** (he tenido que forzar la instalación porque sino me daba error y lo instalado con **--break-system-packages**) para poder utilizar el LCD con la raspberry.

Una he conseguido instalar las librerías, he probado a dibujar unos ojos, con diferentes estilos.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c614895a-2278-48bc-b314-0676de4743ba"  width="50%">
</p>

<br>


<p align="center">
  <img src="https://github.com/user-attachments/assets/143cdac3-a501-4ca2-8211-d8545640a956"  width="50%">
</p>

<br>


<p align="center">
  <img src="https://github.com/user-attachments/assets/a2ab575b-a6b3-414c-8bd4-ee0f7c66c083"  width="25%">
</p>

<br>



***

<br>

Además de los ojos también estoy con la interacción humano-robot y para ello me he instalado la librería de SpeechRecognition usando estas fuentes de información: [Speech Recognition using raspberry pi 4](https://www.theengineeringprojects.com/2022/05/speech-recognition-system-using-raspberry-pi-4.html) y [Problema con instalación SpeechRecognition](https://stackoverflow.com/questions/53425242/install-speechrecognition-in-raspberry-python)

``` bash

sudo pip3 install SpeechRecognition --break-system-packages

``` 

Haciendo una pequeña prueba, he conseguido grabar un audio corto y que lo trascriba:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7165f330-e523-42af-82ac-caecfd394463"   width="50%">
</p>

<br>


***

<br>

# Semana 3 (12/01/2026 - 18/01/2026)

Esta semana sigo trabajando en diferentes frentes.

He añadido el botón para encender la raspberry 

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/beea9e33-7666-4b6e-9db9-25c849724926"   width="60%">
</p>

<br>

Vídeo demostración:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/119b0594-16dd-475f-8572-5649e57f9f37"   width="60%">
</p>

<br>


***

<br>

# Semana 4 (18/01/2026 - 25/01/2026)

Esta semana he estado arreglando el uso del botón para encender, apagar y reinicar la raspberry.

He buscado como hacerlo y me he basado en la siguiente página para hacerlo: [boton](http://kio4.com/raspberry/3B_apagar_pulsador.htm)


``` python 
#!/usr/bin/python3
import RPi.GPIO as GPIO
import time
import os

BOTON = 17          # PIN 11
TIEMPO_REINICIO = 4   # segundos

GPIO.setmode(GPIO.BCM)
GPIO.setup(BOTON, GPIO.IN, pull_up_down=GPIO.PUD_UP)

try:
    while True:
        if GPIO.input(BOTON) == GPIO.LOW:
            t0 = time.time()

            # mientras esté pulsado
            while GPIO.input(BOTON) == GPIO.LOW:
                time.sleep(0.05)

            duracion = time.time() - t0

            if duracion >= TIEMPO_REINICIO:
                os.system("reboot")
            else:
                os.system("shutdown -h now")

        time.sleep(0.1)

except KeyboardInterrupt:
    GPIO.cleanup()
``` 

Este fichero lo he dejado en **/usr/local/bin** y luego he creado el servicio **power_button.service** en /etc/systemd/system/.

Para que se ejecute el script hay que cargar el servicio de la siguiente forma:

``` 
sudo systemctl daemon-reload
sudo systemctl enable power_button.service
sudo systemctl start power_button.service
``` 

Una vez que he el botón ha funcionado voy a añadir un led para poder comprobar de forma visual cómo van las cosas.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/00d79b5d-1c8b-48a3-ae1e-019fb98b55e4"   width="60%">
</p>

<br>


Ha funcionado el botón pero solo para una acción, o para **enceder** o para **apagar** pero las dos cosas a la vez no.

***

También he estado intentanto probar las ruedas para empezar con el montaje de la parte física del robot y he tenido que añadir los cables al motor:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/03a1bfaa-c152-4ce5-87b1-2d42ebda979a"   width="20%">
</p>

<br>

Además he temido que pedir un componente para poder conectarlo a la raspberry:


***

Por otro lado he cambiado la expresión facial del robot:

<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/5428c556-5a90-45fd-82c5-9c358d694e53"   width="50%">
</p>

<br>

***

# Semana 5 (26/01/2026 - 31/01/2026)

Esta semana me he llegado el controlador que pedí para poder usar las rueda del robot y poder conectarlo a la raspberry.

<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4e88cd1c-acb2-4d05-bffb-500124f0c159"   width="30%">
</p>

<br>

Además de ello también he estado probando **vosk** como stt (speech to text) y **piper** como tts (text to spech) para ver como funcionaba una posible interación humano robot.

He encontrado información en las siguientes páginas:

- [vosk models](https://alphacephei.com/vosk/models)

- [tts](https://pidiylab.com/text-to-speech-raspberry-pi-piper/)

- [git piper](https://github.com/rhasspy/piper)

- [piper voice](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_ES/carlfm/x_low)

<br>

Elegí distintos modelos de voz pero alguno no funcionaba del todo bien:

<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4e88cd1c-acb2-4d05-bffb-500124f0c159"   width="30%">
</p>
<br>



<p align="center">
  <video width="30%" controls>
    <source src="https://github.com/user-attachments/assets/a72aaa01-69cc-4ded-b652-66d7d3be7a91" type="video/mp4">
  </video>
</p>



https://github.com/user-attachments/assets/a72aaa01-69cc-4ded-b652-66d7d3be7a91

