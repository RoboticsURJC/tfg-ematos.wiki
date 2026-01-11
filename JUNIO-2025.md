## Semana 1 (02/06/2025 - 08/06/2025)

Tras varios problemas de compatibilidad con versiones de python y buscando soluciones he decido probar a cambiar la versión de raspberry pi os que tenía instalado.

He instalado Raspberry Pi Os Legacy (bulleye) cuya última actualización es de el **6/05/2025** por lo que está bastante actualizado.

Esta versión ha sido la elegida porque viene con python 3.9 por defecto, siendo compatible con la google coral.

He tenido que instalarme algunas librerías para hacer funcionar el código

```bash
pip install opencv-python
``` 

Para instalar la google coral he seguido los siguientes comandos:

``` bash 
 echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | sudo tee /etc/apt/sources.list.d/coral-edgetpu.list

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

sudo apt-get update
sudo apt-get install libedgetpu1-std
sudo apt-get install python3-pycoral
```

Tras instalar el nuevo sistema, tengo que rehacer el código de la interfaz que ya tenía hecho debido a diversos motivos:

- No tengo compatibildad con PySide6 por lo que voy a usar PyQt5.
- Tengo que usar el módulo de la cámara en vez de la cámara del portátil.
- No puedo usar facer_recognition ya que necesito usar la google coral que utiliza tensores.


```bash
Traceback (most recent call last):
  File "/home/elisa/tfg-ematos/test/apis/tkinter-interface.py", line 1, in <module>
    import cv2
  File "/home/elisa/.local/lib/python3.9/site-packages/cv2/__init__.py", line 181, in <module>
    bootstrap()
  File "/home/elisa/.local/lib/python3.9/site-packages/cv2/__init__.py", line 153, in bootstrap
    native_module = importlib.import_module("cv2")
  File "/usr/lib/python3.9/importlib/__init__.py", line 127, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
ImportError: libcblas.so.3: cannot open shared object file: No such file or directory
```

He solucionado este error:

```bash
 sudo apt install libblas3 libatlas-base-dev libopenblas-base
```  

Me estoy ayudando de diferentes páginas para para entender y empezar a crear la interfaz:

- [Cámara en directo](https://www.tutorialspoint.com/creating-a-camera-application-using-pyqt5)


#### Detección

Voy a probar a usar Blazeface para detectar carar, para ello, he tenido que instalar la librería de tensorflow lite(para que no sea tan pesada para la raspberry):
<br>

```bash
pip3 install tflite-runtime
``` 

Para saber como manejar los tensores he encontrado esta página: [tensores](https://gist.github.com/ShawnHymel/a0dcef36e6724bdc3781b09555a51c67)

El modelo preentrenado para la detección de caras lo he encontrado en la siguiente página: [modelo](https://github.com/ibaiGorordo/BlazeFace-TFLite-Inference/tree/main/models)

Con esto puedo probar la detección de personas en la raspberry usando la google coral pero me ha dado el siguiente error al intentar lanzar el código

```bash
python3 blaze-face-test.py 

A module that was compiled using NumPy 1.x cannot be run in
NumPy 2.0.2 as it may crash. To support both 1.x and 2.x
versions of NumPy, modules must be compiled with NumPy 2.0.
Some module may need to rebuild instead e.g. with 'pybind11>=2.12'.

If you are a user of the module, the easiest solution will be to
downgrade to 'numpy<2' or try to upgrade the affected module.
We expect that some modules will need time to support NumPy 2.

Traceback (most recent call last):  File "/home/elisa/tfg-ematos/test/detection/blaze-face-test.py", line 4, in <module>
    from picamera2 import Picamera2, Preview
  File "/usr/lib/python3/dist-packages/picamera2/__init__.py", line 9, in <module>
    from .picamera2 import Picamera2, Preview
  File "/usr/lib/python3/dist-packages/picamera2/picamera2.py", line 23, in <module>
    from picamera2.encoders import Encoder, H264Encoder, MJPEGEncoder, Quality
  File "/usr/lib/python3/dist-packages/picamera2/encoders/__init__.py", line 3, in <module>
    from .jpeg_encoder import JpegEncoder
  File "/usr/lib/python3/dist-packages/picamera2/encoders/jpeg_encoder.py", line 3, in <module>
    import simplejpeg
  File "/usr/lib/python3/dist-packages/simplejpeg/__init__.py", line 1, in <module>
    from ._jpeg import encode_jpeg
Traceback (most recent call last):
  File "__init__.pxd", line 882, in numpy.import_array
AttributeError: _ARRAY_API not found

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/elisa/tfg-ematos/test/detection/blaze-face-test.py", line 4, in <module>
    from picamera2 import Picamera2, Preview
  File "/usr/lib/python3/dist-packages/picamera2/__init__.py", line 9, in <module>
    from .picamera2 import Picamera2, Preview
  File "/usr/lib/python3/dist-packages/picamera2/picamera2.py", line 23, in <module>
    from picamera2.encoders import Encoder, H264Encoder, MJPEGEncoder, Quality
  File "/usr/lib/python3/dist-packages/picamera2/encoders/__init__.py", line 3, in <module>
    from .jpeg_encoder import JpegEncoder
  File "/usr/lib/python3/dist-packages/picamera2/encoders/jpeg_encoder.py", line 3, in <module>
    import simplejpeg
  File "/usr/lib/python3/dist-packages/simplejpeg/__init__.py", line 1, in <module>
    from ._jpeg import encode_jpeg
  File "simplejpeg/_jpeg.pyx", line 17, in init simplejpeg._jpeg
  File "__init__.pxd", line 884, in numpy.import_array
ImportError: numpy.core.multiarray failed to import
```
y lo he solucionado:

``` bash 
pip3 install numpy==1.24.4 --force-reinstall
````

#### Reconocimiento

Para el reconocimiento de personas voy a utilizar mobilefacenet que utiliza embeddings faciales para luego compararlos. 

Me he ayudado del siguiente código: [mobilefacenet](https://www.kaggle.com/code/jasonhcwong/mobilefacenet)

[mobilefacenet tflite](https://github.com/MCarlomagno/FaceRecognitionAuth/blob/master/assets/mobilefacenet.tflite)

Casi tengo el programa de detección y reconocimiento facial, solo tengo que retocar el dataset de personas conocidas para comprobar si me está fallando el reconocimiento por eso.

En el código he añadido un try cath para comprobar que se está usando la google coral para ejecutar el código:

```bash
try:
    detector = tflite.Interpreter(
        model_path="face_detection_front.tflite",
        experimental_delegates=[tflite.load_delegate('libedgetpu.so.1')]
    )

    print(" \n-------- Edge TPU detected and working -------- \n")
except Exception as e:
    print("Error at charging Edge TPU:", e)
    detector = tflite.Interpreter(model_path="face_detection_front.tflite")
```


***

<br>

## Semana 2 (09/06/2025 - 15/06/2025)

[LFFD](https://github.com/YonghaoHe/LFFD-A-Light-and-Fast-Face-Detector-for-Edge-Devices)
