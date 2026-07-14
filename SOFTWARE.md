
## Raspberry Pi OS 

<br>

Raspberry Pi OS es un sistema operativo gratuito basado en Debian y optimizado para el hardware Raspberry Pi. Raspberry Pi OS es compatible con más de 35 000 paquetes Debian. Recomendamos Raspberry Pi OS para la mayoría de los casos de uso de Raspberry Pi.

<br>

![image](https://github.com/user-attachments/assets/af24dc16-ce37-4a3e-afe4-bd150af6db33)


Para realizar el proyecto voy a usar el sistema operativo Raspberry Pi OS. Y me he ayudado de la siguiente página para descargar la imagen 
([Sistema Operativo](https://www.raspberrypi.com/software/)).

Lo primero que he tenido que hacer es instalar la imagen de disco.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/4432d821-6894-4ac2-9897-e54295410627"
width="700">
</p>

Una vez instalada: 
- Elegimos qué modelo de dispositivo estamos utilizando.
- Seleccionamos sistema operativo que queremos instalar. En mi caso he instalado Raspberry Pi OS (64 bits).
- Elegimos dónde queremos instalar esta imagen. En mi caso lo he instalado el la tarjeta microSD que viene con la raspberry.



## Instalación módulo cámara

Para instalar la librería de la cámara he utilizo los siguientes comandos.

```bash
sudo apt update
sudo apt install python3-picamzero
```

Para capturar una imagen se puede utilizar:

```bash
rpicam-still -o ~/Desktop/image.jpg
```


Para capturar un vídeo se puede utilizar:

```bash
rpicam-vid -o ~/Desktop/video.mp4
```

<br>

## YOLOv8

![image](https://github.com/user-attachments/assets/4ed836fa-8628-433a-98b4-00aad4a6cacd)

YOLOv8 es la última iteración de la serie Ultralytics YOLO, diseñada para mejorar el rendimiento de la detección de objetos en tiempo real con funciones avanzadas.

Este modelo representa un avance significativo en el campo de la[ detección de](https://docs.ultralytics.com/tasks/detect/) objetos, ya que ofrece un notable equilibrio entre velocidad y precisión. En comparación con las iteraciones anteriores de los modelos YOLO , YOLOv8 destaca como la tecnología más avanzada, ya que ofrece una velocidad de inferencia impresionante sin comprometer la precisión de la detección.

Para su instalación he seguido la seguido la siguiente página: [yolo](https://yolov8.com/) 

Para instalar YOLO utilizamos el siguiente comando:

```bash
pip install ultarlytics

```

<br>

## Librería Picamera2

Para utilizar la cámara en mi código he tenido que instalar la librería picamera2.

Me he ayudado de la siguiente página: [picamera2](https://pypi.org/project/picamera2/)

He tenido que utilizar los siguientes comandos:

``` bash
sudo apt install -y python3-libcamera python3-kms++
sudo apt install -y python3-prctl libatlas-base-dev ffmpeg libopenjp2-7 python3-pip
pip3 install numpy --upgrade
pip3 install picamera2
``` 
<br>

## MTCNN 

![image](https://github.com/user-attachments/assets/fbc2be5c-760e-435b-a79d-cdfb6a7fc1c5)


MTCNN o Multi-Task Cascaded Convolutional Neural Networks es una red neuronal que detecta rostros y puntos de referencia faciales en imágenes. Fue publicada en 2016 por Zhang et al.

MTCNN es una de las herramientas de detección de rostros más populares y precisas de la actualidad. Consta de 3 redes neuronales conectadas en cascada.

Para poder usarlo, hay que descargar la librería facenet-pytorch:

```bash
pip install facenet-pytorch
```

<br>

## Make Sense ia 

<br>

<img src="https://github.com/user-attachments/assets/b769fe3f-3ea8-482e-9261-96f0ff0d5827" width="600">

<br>
<br>

Es una herramienta en línea gratuita para etiquetar fotos. Gracias al uso de un navegador, no requiere ninguna instalación complicada: solo visite el sitio web y estará listo. 

Es perfecto para pequeños proyectos de aprendizaje profundo de visión artificial, lo que hace que el proceso de preparación de un conjunto de datos sea mucho más fácil y rápido. Las etiquetas preparadas se pueden descargar en uno de los múltiples formatos compatibles. 

La aplicación se escribió en TypeScript y se basa en el dúo React/Redux.

Se puede encontrar esta página en el siguient link: [Make Sense ai](https://www.makesense.ai/)

La información sobre Make Sense ai se puede encontrar  [Informacion](https://github.com/SkalskiP/make-sense)


## OpenCV

<img src="https://github.com/user-attachments/assets/20ed61ab-b6a4-411f-b9de-f4151527d93b" width="600">

<br>

Es una [biblioteca](https://es.wikipedia.org/wiki/Biblioteca_(programaci%C3%B3n)) [libre](https://es.wikipedia.org/wiki/Software_libre) de [visión artificial](https://es.wikipedia.org/wiki/Visi%C3%B3n_artificial) originalmente desarrollada por [Intel](https://es.wikipedia.org/wiki/Intel_Corporation). OpenCV significa Open Computer Vision (Visión Computacional Abierta). Desde que apareció su primera versión alfa en el mes de enero de 1999, se ha utilizado en una gran cantidad de aplicaciones, y hasta 2020 se la sigue mencionando como la biblioteca más popular de visión artificial.[1](https://es.wikipedia.org/wiki/OpenCV#cite_note-1)​ Detección de movimiento, reconocimiento de objetos, reconstrucción 3D a partir de imágenes, son sólo algunos ejemplos de aplicaciones de OpenCV.

[(Fuente)](https://es.wikipedia.org/wiki/OpenCV)

<br>

## Pyside6
<br>
<img src="https://github.com/user-attachments/assets/da182b62-9edb-4d54-bb2a-7b12252d3305" width="600">

<br><br>

PySide es una biblioteca para Python que hace de binding para las herramientas de interfaz gráfica de usuario GUI de Qt.

Es una de las alternativas para programar GUI en Python, en vez de usar Tkinter el cual es usado por Python. Otras alternativas similares son PyGTK, PyQt y wxPython. Como Qt, PySide es software libre.

<br>

## Librerías instaladas

```bash
sudo apt nstall ffmpeg
sudo apt install opencv-contrib-python --break-system-packages
sudo apt install libportaudio2
pip install sounddevice --break-system-packages
pip3 install vosk --break-system-packages
pip3 install adafruit-blinka --break-system-packages
sudo pip3 install adafruit-circuitpython-rgb-display --break-system-packages
sudo apt-get install libttspico-utils
sudo apt install espeak-ng mbrola mbrola-es1
sudo apt install gunicorn
sudo apt-get install python3-pyqt5.qtsvg
sudo apt install python3-pyqt5.qtwebengine
pip install dateparser --break-system-packages
```


