***
## Semana 1 (1/12/24)

Voy a intentar arreglar el error que me da al intentar instalar YOLO.

Como no me funciona instalar el paquete con pip ni con python install voy a intentar instalarlo desde la fuente.

```bash
git clone https://github.com/ultralytics/ultralytics
cd ultralytics
pip install -e ultralytics
``` 

<p align="center">
<img src="https://github.com/user-attachments/assets/fb6a64c0-5ddf-4a91-a888-279399174895" width="500">
</p>

Me sigue dando problemas, aunque lo intente descargar desde la fuente.

He encontrado esta página que dice que la solución es crear un entorno virtual: [https://github.com/orgs/ultralytics/discussions/5240](solución)


<br>


***

<br>

## Semana 2 (2/12/24 - 8/12/24)

Hablando con mi compañera Julia entendí que tenía que entrenar el modelo en mi pc y luego utilizarlo en las raspberry porque sino me iba a dar muchos problemas, como ya me están dando.

Instalando YOLO en mi portátil no he tenido ningún problema.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/65ae901b-c675-4b16-90a8-21c093666fa8" width="500">
</p>



<p align="center">
<img src="https://github.com/user-attachments/assets/1414a176-40d3-4ab6-ba5f-0c80d80a3d06" width="500">
</p>

Para empezar a utilizar YOLO he utilizado la siguiente página: [help yolo](https://yolov8.org/).

Lo que quiero conseguir entrenar un modelo para que detecte rostros.

He probado a realizar un código super sencillo para enteder bien cómo funciona el entrenamiento pero me da error al intentar cargar el modelo **yolov8.pt**


<p align="center">
<img src="https://github.com/user-attachments/assets/8df885c3-29c9-48c8-8b78-8d8da073339a" width="500">
</p>

He buscado alguna solución pero no he encontrado algo que me sirva, por lo que voy a intentar a usar yolo11n.pt que no me da problemas.

He seguido esta página para saber cómo utilizar el modelo: [yolo11](https://docs.ultralytics.com/models/yolo11/#what-are-the-key-improvements-in-ultralytics-yolo11-compared-to-previous-versions)

Este modelo preentrenado utiliza el dataset ([COCO](https://cocodataset.org/#explore)) que tiene 80 clases diferentes. 

Se puede consultar en link anterior.

Una vez que he podido cargar el modelo preentrenado (**yolo11n.pt**), he comprobado las predicciones que me devuelve el modelo.

![image](https://github.com/user-attachments/assets/471a6974-700c-4f4b-8d10-78f876e56e56)

Y la verdad es que reconoce muy bien a las personas, pero otros objetos no tan bien.

Partiendo de que reconoce persona, voy a sacar los rostros.

Para ello primero voy a pintar los bounding boxes para que se pueda comprobar visual dónde está detectando la persona.

Para ello me apoyo del resultado de la predicción que tiene los siguientes campos: 

![image](https://github.com/user-attachments/assets/f447586e-24ea-47c0-8cf6-948bbc2aa968)

Una vez he sacado los coordenadas de los objetos detectados puedo dibujar los bounding boxes.

![image](https://github.com/user-attachments/assets/94f0ca67-6154-4f19-a86b-d49cdab0c9c7)

Tras tener el modelo que detecta personas, lo voy afinar usando otro modelo de deep learning llamado MTCNN.

Me he ayudado de las siguientes páginas: [MTCNN](https://www.kaggle.com/code/timesler/guide-to-mtcnn-in-facenet-pytorch), [MTCNN info](https://cienciadedatos.net/documentos/py34-reconocimiento-facial-deeplearning-python) y [Facenet pytorch](https://github.com/timesler/facenet-pytorch).

Cuando he detectado los objetos que hay, quiero quedarme solo con el bounding box de la persona.
Después aplico MTCNN.

***(remapeo x1, y1, x2, y2 puesto que frame solo entiende de pixels y los valores anteriores son floats)***
```python
if cls == 0 and conf > 0.5:  # label 0 is person

        x1, y1, x2, y2 = map(int, box.xyxy[0]) 
        
        # get only the person bounding
        person_region = frame[y1:y2, x1:x2]

``` 

El resultado de combinar yolo y MTCNN es el siguiente:

<p align="center">
<img src="https://github.com/user-attachments/assets/329fae42-8c87-465d-bf59-1881180061d4" width="500">
</p>



<br>



***

<br>

## Semana 3 (9/12/24 - 15/12/24)

Esta semana voy a dedicarla a probar algoritmos de identificación facial.

Algunos de los algoritmos de reconocimiento que voy a probar para comparar el funcionamiento son:

- Face Recognition Using Eigen Faces. 
- Face Recognition Using Fisherfase.
- Face Recognition Using LBP.
- Face Recognition Using one shot learning.
- Face Recognition Using FaceNet.


He encontrado estos algoritmos en la siguientes páginas: [reconocimiento facial](https://ieeexplore.ieee.org/abstract/document/8974493) y [reconocimiento facial 2](https://codificandobits.com/blog/reconocimiento-facial-machine-learning/).

Según la información que he estado leyendo FaceNet es uno de los sistemas de reconocimiento facial más robustos que existe en la actualidad. De todas formas probaré diferentes modelos de reconocimiento facial.


### - Eigen Faces: 

([Código python](https://scikit-learn.org/stable/auto_examples/applications/plot_face_recognition.html))

Probando este algoritmo, me di cuenta que el dataset que utiliza tiene la siguiente forma:

![image](https://github.com/user-attachments/assets/a7ef70b7-0127-47c7-bca8-289fe7d918f8)


Por lo que he creado un dataset propio con imagenes de internet (haré uno con mi cara y mis familiares) para probar el modelo.

No me ha funcionado bien con mi propio dataset. Puede ser que haya fallado porque no hay suficientes datos para entrenar el modelo o que no haya creado adecuadamente el dataset.

Aquí se puede observar como el modelo "no da ni una".

![image](https://github.com/user-attachments/assets/bc6cf5de-bef4-45ee-a206-f30b6ddfc7b9)

He añadido más muestras a mi dataset y he creado un csv que contiene los datos del nombre de la persona.

Ha mejorado un poco la predicción pero sigue sin ser muy preciso.

![image](https://github.com/user-attachments/assets/73af4ccf-be53-486c-b6de-385f02a83024)




### - Fisherfase: 

[Código python](https://iq.opengenus.org/face-recognition-using-fisherfaces/)

[Código python ejemplo](https://github.com/bytefish/facerec)

No he podido probar el código puesto que me falla una librería que no puedo instalar.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/7eba43f9-cae7-4dfd-bfce-c4aea9fff9bf" width="500">
</p>  
 
<br>

Lo he intentado con pip y apt install pero no existe el paquete.


**Con pip install:**
``` bash
elisa@victus-16:~/uni/24-25/tfg-ematos$ pip install tinyfacerec
Defaulting to user installation because normal site-packages is not writeable
ERROR: Could not find a version that satisfies the requirement tinyfacerec (from versions: none)
ERROR: No matching distribution found for tinyfacerec
``` 

**Con apt install:**


``` bash
elisa@victus-16:~/uni/24-25/tfg-ematos$ sudo apt install tinyfacerec
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
E: Unable to locate package tinyfacerec
``` 

<br>

También he intentado utilizar el repositorio que contiene la fuente pero las últimas actualizaciones del repositorio ([facerec-code](https://github.com/bytefish/facerec)) son de hace 6 años. 

Preguntando a mi tutor Julio y me ha dicho que probablemente no me funcione porque las librerías están obsoletas.


***

<br>

## Semana 4 (16/12/24 - 22/12/24)

Esta semana continuo probando modelos de reconocimento facial.

### - FaceNet: 

[Código python](https://codificandobits.com/tutorial/reconocimiento-facial-machine-learning-python/)

Me sale un error al intentar cargar el modelo:

``` python3

from keras.models import load_model
facenet = load_model('facenet_keras.h5')

``` 

![image](https://github.com/user-attachments/assets/37af0aed-cd2b-45ed-a85f-91c22b23f112)


Puede ser que el error que me sale se deba a que tengo un "batiburrillo" con las librerías que tengo instaladas en mi pc.

Me ha dicho mi tutor que mejor me cree un entorno virtual para evitar conflitos entre librerías.

También me ha sugerido que me lea el tfg de uno de sus alumnos [TFG Javier Martinez](https://github.com/RoboticsURJC/tfg-jmartinez) que realizó un tfg enfocado en da detección de emociones para entender mejor los pasos para entrenar un modelo.



***

<br>

## Semana 5 (23/12/24 - 29/12/24)

Ya estamos de vacaciones de Navidad y empiezan los examenes finales por lo que podré avanzar poquito esta semana.