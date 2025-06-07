## Semana 1 (05/06/2025 - 11/06/2025)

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

<br>

#### Detección

Voy a probar a usar Blazeface para detectar carar, para ello, he tenido que instalar la librería de tensorflow lite(para que no sea tan pesada para la raspberry):
<br>

```bash
pip3 install tflite-runtime
``` 

