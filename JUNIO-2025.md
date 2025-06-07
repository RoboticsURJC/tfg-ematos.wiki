## Semana 1 (05/06/2025 - 11/06/2025)

Tras varios problemas de compatibilidad con versiones de python y buscando soluciones he decido probar a cambiar la version de raspberry pi os que tenía instalado.

He instalado Raspberry Pi Os Legacy (bulleye) cuya última actualización es de el **6/05/2025** porlo que está bastante actualizado.

He decidio instalar está versión porque viene con python 3.9 por defecto, siendo compatible con la google coral.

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

```bash
pip install opencv-python
```

Me estoy ayudando de diferentes páginas para para entender y empezar a crear la interfaz:

- [Cámara en directo](https://www.tutorialspoint.com/creating-a-camera-application-using-pyqt5)