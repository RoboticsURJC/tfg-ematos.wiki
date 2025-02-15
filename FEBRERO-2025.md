***
## Semana 1 (3/02/24 - 9/02/2025)

### Etiquetado :label:
**¿Qué el etiquetado de imágenes?** 

El etiquetado de imágenes es el proceso de asociar etiquetas o marcas textuales a elementos específicos de una imagen (nombres de archivo, descripciones, etc.). Estas etiquetas se utilizan para describir y categorizar el contenido visual de la imagen, de modo que los sistemas de inteligencia artificial (IA) puedan comprenderla, analizarla y procesarla eficazmente. 

***Fuente:*** *[Etiquetado](https://es.innovatiana.com/post/image-tagging-in-ai)*

<br>

Voy a etiquetar imágenes para conseguir que el robot reconozca/identifique a la persona que tiene de frente.

Pasos que he seguido: 

<br>

<p align="center">
 <img src="https://github.com/user-attachments/assets/72761539-1d49-4269-8885-cc611f258779" width="400">
 <img src="https://github.com/user-attachments/assets/c71356d5-c490-46c3-8022-c1e8f4634c69" width="400">
</p>

<p align="center">
 <img src="https://github.com/user-attachments/assets/6ffda96b-f7e4-4f6f-a890-c8ce3f010e23" width="400">
 <img src="https://github.com/user-attachments/assets/af6de69a-4f93-4f9a-b37a-a74f1648c4f3" width="350">
</p>

Una vez que hemos entrado a la página y hemos cargado las imagenes, hay que ir seleccionando qué es lo que queremos etiquetar y añadir una etiqueta

<br>

<p align="center">
 <img src="https://github.com/user-attachments/assets/dcbd1be3-a1e0-470a-80ce-c9ba3c0c7ada" width="500">
</p>

Para esta prueba de etiquetado me he hecho multitud de fotos con diferentes luces y posición.

<br>

<p align="center">
 <img src="https://github.com/user-attachments/assets/1e0311ce-fc29-4445-9884-5bcc9d73162a" width="500">
</p>

Una vez que he añadido etiqueta a todas las imágenes he exportado las anotaciones.

<br>
 
<p align="center">
 <img src="https://github.com/user-attachments/assets/0eea7858-aadd-4777-81e2-7075cf2bfc98" width="500">
</p>

<br>

Si exportas Single CSV file, estamos exportando un csv que contiene la etiqueta de cada imagen con el tamaño del bounding box.

<br>
 
<p align="center">
 <img src="https://github.com/user-attachments/assets/54d85b53-79fd-45f5-927b-b98555c9b330" width="600">
</p>

Aquí puedes ver el fichero csv generado:
[labels_my-project-name_2025-02-08-11-56-05.csv](https://github.com/user-attachments/files/18718086/labels_my-project-name_2025-02-08-11-56-05.csv)


### Identificación :smile: 

<p align="center">
 <img src="https://github.com/user-attachments/assets/7dc3776e-1661-4856-b045-c2afd6bc7fb6" width="500">
</p>

<br>

Una vez que he etiquetado las imágenes, el siguiente paso es identificar a la persona.

Ya estuve el mes de Diciembre probando algoritmos de reconocimiento/identificación facial pero no me funcionaron del todo bien puesto que estaban hechos para dataset muy concretos. 

Por ello, he creado un cojunto de imagenes etiquetadas para proceder al entrenamiento de un modelo que sea capaz de reconocer/identificar una cara.

Aquí se encuentra las etiquetas de las imagenes en formato YOLO [YOLO format](https://github.com/RoboticsURJC/tfg-ematos/blob/main/test/labels_my-project-name_2025-02-08-12-12-02.zip).

Estos vídeos me han ayudado a enteder como funcionan los ficheros que se han descargado al etiquetar las imágenes. 

- [Ayuda 1 (YOLO 3)](https://www.youtube.com/watch?v=XT-kOEa99mM)

- [Ayuda 2 (YOLO 11)](https://www.youtube.com/watch?v=LivJ-lzM-bM)

<br>

## Semana 2 (10/02/24 - 16/02/2025)

El etiquetado que hice la semana pasada es útil para etiquetar nuevos objetos para identificación de YOLO pero no es lo más eficiente para reconocer caras.

Para evitar conflictos de paquetes/librerias que necesito usar voy a usar conda (entorno virtual).

Cómo instalar conda: [conda](https://www.hostinger.es/tutoriales/instalar-anaconda-python-en-ubuntu)

Para empezar con la identificación de persona estoy probando un código para ver cómo funciona  [kaggle](https://www.kaggle.com/code/yhuan95/face-recognition-with-facenet) pero me están surgiendo problemas con las librerias.

<br>

``` python  
from keras.models import load_model
``` 
``` bash
ModuleNotFoundError                       Traceback (most recent call last)
Cell In[54], [line 26](vscode-notebook-cell:?execution_count=54&line=26)
     [23](vscode-notebook-cell:?execution_count=54&line=23) print(tf.__version__)  # Verifica la versión de TensorFlow
     [25](vscode-notebook-cell:?execution_count=54&line=25) # Verifica si el modelo 'load_model' está disponible
---> [26](vscode-notebook-cell:?execution_count=54&line=26) from keras.models import load_model

ModuleNotFoundError: No module named 'keras'
``` 

<br>

Me sale que no encuentra el módulo 'keras' pero si que está instalado:

``` bash
(tfg) elisa@victus-16:~/uni/tfg-ematos/test/detection$ pip list | grep keras
keras                                3.8.0
 
```
 
<br>

También me ha dado fallo al importar el módulo mtcnn pero era porque no estaba utilizando el kernel que necesitaba.

Para hacer funcionar mi programa en el entorno virtual he tenido que instalar las siguientes librerias:

<br>

``` bash

pip install mtcnn ipykernel tensorflow pandas matplotlib scikit-learn

``` 

<br>


:warning: ***(Hay que asegurarse que el código está corriendo desde el nuevo entorno que he creado porque sino va a haber problemas y conflictos.)***

Probando el código el código antes mencionado he tenido que cambiar algunas cosillas para que funcionara.

En la función **extract_face**:
``` python 
def extract_face(filename, required_size=(160, 160)):
    # load image from file
    image = Image.open(filename)
    # convert to RGB, if needed
    image = image.convert('RGB')
    # convert to array
    pixels = np.asarray(image)
    # create the detector, using default weights
    detector = MTCNN()
    # detect faces in the image
    results = detector.detect_faces(pixels)
    # extract the bounding box from the first face
    x1, y1, width, height = results[0]['box']
    # deal with negative pixel index
    x1, y1 = abs(x1), abs(y1)
    x2, y2 = x1 + width, y1 + height
    # extract the face
    face = pixels[y1:y2, x1:x2]
    # resize pixels to the model size
    image = Image.fromarray(face)
    image = image.resize(required_size)
    face_array = np.asarray(image)
    return face_array
```  

<br>


he tenido que añadir una condición por sino encuentra cara en el fichero porque sino había error más adelante.

``` python 
if len(results) == 0:
        print(f"No faces detected in {filename}")
        return None  # No face found, return None
``` 

<br>


He tenido que instalar los paquetes de cudatoolkit y cudnn para poder usar la GPU y no tarde tanto en ejecutar el programa.

``` bash 
conda install cudatoolkit=11.2 cudnn=8.1.0
```

<br>


Pero me ha salido lo siguiente y no se han instalado.
```
Collecting package metadata (current_repodata.json): done
Solving environment: failed with initial frozen solve. Retrying with flexible solve.
Collecting package metadata (repodata.json): done
Solving environment: failed with initial frozen solve. Retrying with flexible solve.

PackagesNotFoundError: The following packages are not available from current channels:

  - cudnn=8.1.0
  - cudatoolkit=11.2

Current channels:

  - https://repo.anaconda.com/pkgs/main/linux-64
  - https://repo.anaconda.com/pkgs/main/noarch
  - https://repo.anaconda.com/pkgs/r/linux-64
  - https://repo.anaconda.com/pkgs/r/noarch

To search for alternate channels that may provide the conda package you're
looking for, navigate to

    https://anaconda.org

and use the search bar at the top of the page.
``` 

<br>


He tenido que instalar los paquetes de la siguinte forma:

``` bash 
 conda install -c conda-forge cudatoolkit=11.0 cudnn=8.0.5
```
Se ha instalado pero de todas formas sigue sin detectarme GPU.


:warning: **PARA PODER CARGAR EL MODELO DE KERAS SE NECESITA PYTHON 3.7**

[keras](https://github.com/D2KLab/FaceRec/tree/master/model).


<br>


**Finalmente, ultrasonic y keras me dan problemas de compatibilidad por lo que voy a realizar la identificación de personas mediantes YOLO únicamente, considerando que las personas que tiene que identificar es una clase de YOLO.**


## Semana 2 (10/02/24 - 16/02/2025)
