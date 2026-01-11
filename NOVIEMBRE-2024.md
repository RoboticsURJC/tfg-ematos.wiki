***

## Semana 1 (1/11/24 - 3/11/24)

Tras decidir (por el momento) qué voy hacer, estoy viendo cómo modificar el modelo 3D del humanoide para que se ajuste a mis requerimientos.

- Como quiero añadir una cámara tengo que hacer un agujero para poder colocarla.
- También tengo que tener en cuenta el tamaño de la screen que voy a utilizar para ver si se necesita hacer el hueco más grande.
- Tengo que pensar cómo incorporar las ruedas al diseño.
- Cómo añadir el ultrasonidos en el tronco.
- Cómo añadir los sensores para percibir el sonido (uno en cada lado de la cabeza).

<br>


***

<br>

## Semana 2 (4/11/24 - 10/11/24)

He estado mirando cómo modificar el modelo 3D.

Creo que voy a utilizar blender para modificar el modelo en el que me voy a basar.

He buscado cómo modificar ficheros stl (ficheros para impresión 3D) y me he apoyado en esta página para poder modificar ficheros en blender 
[Importar ficheros stl](https://geekflare.com/es/best-stl-file-editors/)

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/7e3982f4-f194-461c-8dda-ed144d923018"
width="600">
</p>


<br>

***

<br>

## Semana 3 (11/11/24 - 17/11/24)

Como no me interesa el cuerpo entero del robot, me tengo que quedar con piezas en concreto y no todas.



<p align="center">
<img src="https://github.com/user-attachments/assets/51a1194f-b452-447c-b6af-a76f866c9658"
width="600">
</p>


De momento estas son las piezas que voy a reutilizar y modificar del body

<p align="center">
<img src="https://github.com/user-attachments/assets/7460db91-e291-41b6-940b-5fe5ca2b569d"
width="300">
</p>

Por otro lado he tenido que poner a punto la raspberry.

Para ello he tenido que instalar un sistema operativo (Raspberry Pi OS).

También he instalado una librería para poder utilizar la Pi Camera.

Para probar la cámara utilicé el siguiente comando:

``` bash
libcamera-hello --timeout 0
``` 

<br>


***

<br>

## Semana 4 (18/11/24 - 24/11/24)

Esta semana  me he centrado en buscar y probar algoritmos de detección de caras.

Para ello he recogido el Coral USB Acceletator ya que la raspberry no tiene toda la potencia que necesito para estos algortimos.

El trabajo está dividido en dos partes:

- Detectar caras.
- Reconocer las caras.

He empezado por la detección de caras, leyendo artículos y proyetos de detección de cara para saber cómo hacerlo.

He encontrado artículos sobre la detección de caras utilizando opencv  [open-cv](https://github.com/RoboticsURJC/tfg-ematos/blob/main/articles/Face_Detection_and_Recognition_Using_OpenCV.pdf). 

He utilizado el algoritmo que se describe en el artículo en una asignatura de la carrera pero no funciona del todo bien puesto que no detecta las caras en cualquier circustancia.

Por ello, voy a probar YOLO para detectar las caras.


<br>


***

<br>

## Semana 5 (25/11/24 - 30/11/24)

Me he intentado instalar YOLOv8 (que es la versión más reciente de YOLO), pero me ha dado un error:

<p align="center">
<img src="https://github.com/user-attachments/assets/fb360f90-7a70-4ae3-ba6c-8ec08c8a0efe"
width="500">
</p>


Por lo que he tenido que utilizar un entorno virtual para poder instalarlo

``` bash
python3 -m venv myenv
source myenv/bin/activate
```

Tras la creación del entorno virtual he instalado YOLO:

``` bash
pip install ultralytics
```
<br>

Una vez instalado YOLO he probado a entrenar un modelo siguiendo la siguiente guía (página oficial de YOLO): [train](https://blog.roboflow.com/how-to-train-yolov8-on-a-custom-dataset/#export-and-upload-weights) 

Al utilizar la cámara he tenido un problemilla puesto que la imagen se veía borrosa.

Esto era debido a que había probado esta herramienta blanco que venía en la caja y que gira la lente.

<p align="center">
<img src="https://github.com/user-attachments/assets/85254df1-fb5e-4f59-baf5-2e57cd7e5a4c"
width="200">
</p>

No me había dado cuenta de eso, y buscando el problema encontré que girando la lente enfocas o desenfocas la imagen.

Para poder utilizar la cámara he tenido que instalar la librería de picamera2.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/1a5af732-91e1-422b-aaf5-f94705cfd018"
width="500">
</p>

<br>


Al intentar ejecutar un programa básico importando la librería picamera2 me dio un error de module not found libcamera.

He tenido reunión con mi tutor y me ha dicho que pruebe otra vez a instalarme YOLO sin entorno virtual, pues me puede dar problemas a largo plazo.

Al probar a instalar el paquete ultralytics con:

```bash
sudo apt install python-xyz
``` 

Me da un error:

<p align="center">
<img src="https://github.com/user-attachments/assets/19f08d06-d4fc-41fa-b7de-622fcea7b159"
width="500">
</p>
