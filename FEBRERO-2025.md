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


## Semana 3 (17/02/24 - 23/02/2025)
Entrenamiento del modelo YOLO con el dataset que he generado con imagenes de mi hermano y mías.

```bash 
 (tfg) elisa@victus-16:~/uni/tfg-ematos/test/dataset_faces_yolo$ python3 train.py 
New https://pypi.org/project/ultralytics/8.3.77 available 😃 Update with 'pip install -U ultralytics'
Ultralytics 8.3.74 🚀 Python-3.9.21 torch-2.2.2+cu121 CUDA:0 (NVIDIA GeForce RTX 3050 Ti Laptop GPU, 3902MiB)
engine/trainer: task=detect, mode=train, model=yolo11n.pt, data=../dataset_faces_yolo/data.yaml, epochs=10, time=None, patience=100, batch=16, imgsz=640, save=True, save_period=-1, cache=False, device=None, workers=8, project=None, name=train, exist_ok=False, pretrained=True, optimizer=auto, verbose=True, seed=0, deterministic=True, single_cls=False, rect=False, cos_lr=False, close_mosaic=10, resume=False, amp=True, fraction=1.0, profile=False, freeze=None, multi_scale=False, overlap_mask=True, mask_ratio=4, dropout=0.0, val=True, split=val, save_json=False, save_hybrid=False, conf=None, iou=0.7, max_det=300, half=False, dnn=False, plots=True, source=None, vid_stride=1, stream_buffer=False, visualize=False, augment=False, agnostic_nms=False, classes=None, retina_masks=False, embed=None, show=False, save_frames=False, save_txt=False, save_conf=False, save_crop=False, show_labels=True, show_conf=True, show_boxes=True, line_width=None, format=torchscript, keras=False, optimize=False, int8=False, dynamic=False, simplify=True, opset=None, workspace=None, nms=False, lr0=0.01, lrf=0.01, momentum=0.937, weight_decay=0.0005, warmup_epochs=3.0, warmup_momentum=0.8, warmup_bias_lr=0.1, box=7.5, cls=0.5, dfl=1.5, pose=12.0, kobj=1.0, nbs=64, hsv_h=0.015, hsv_s=0.7, hsv_v=0.4, degrees=0.0, translate=0.1, scale=0.5, shear=0.0, perspective=0.0, flipud=0.0, fliplr=0.5, bgr=0.0, mosaic=1.0, mixup=0.0, copy_paste=0.0, copy_paste_mode=flip, auto_augment=randaugment, erasing=0.4, crop_fraction=1.0, cfg=None, tracker=botsort.yaml, save_dir=runs/detect/train
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
E0000 00:00:1739994437.134462   17441 cuda_dnn.cc:8310] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
E0000 00:00:1739994437.147464   17441 cuda_blas.cc:1418] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
Overriding model.yaml nc=80 with nc=2

                   from  n    params  module                                       arguments                     
  0                  -1  1       464  ultralytics.nn.modules.conv.Conv             [3, 16, 3, 2]                 
  1                  -1  1      4672  ultralytics.nn.modules.conv.Conv             [16, 32, 3, 2]                
  2                  -1  1      6640  ultralytics.nn.modules.block.C3k2            [32, 64, 1, False, 0.25]      
  3                  -1  1     36992  ultralytics.nn.modules.conv.Conv             [64, 64, 3, 2]                
  4                  -1  1     26080  ultralytics.nn.modules.block.C3k2            [64, 128, 1, False, 0.25]     
  5                  -1  1    147712  ultralytics.nn.modules.conv.Conv             [128, 128, 3, 2]              
  6                  -1  1     87040  ultralytics.nn.modules.block.C3k2            [128, 128, 1, True]           
  7                  -1  1    295424  ultralytics.nn.modules.conv.Conv             [128, 256, 3, 2]              
  8                  -1  1    346112  ultralytics.nn.modules.block.C3k2            [256, 256, 1, True]           
  9                  -1  1    164608  ultralytics.nn.modules.block.SPPF            [256, 256, 5]                 
 10                  -1  1    249728  ultralytics.nn.modules.block.C2PSA           [256, 256, 1]                 
 11                  -1  1         0  torch.nn.modules.upsampling.Upsample         [None, 2, 'nearest']          
 12             [-1, 6]  1         0  ultralytics.nn.modules.conv.Concat           [1]                           
 13                  -1  1    111296  ultralytics.nn.modules.block.C3k2            [384, 128, 1, False]          
 14                  -1  1         0  torch.nn.modules.upsampling.Upsample         [None, 2, 'nearest']          
 15             [-1, 4]  1         0  ultralytics.nn.modules.conv.Concat           [1]                           
 16                  -1  1     32096  ultralytics.nn.modules.block.C3k2            [256, 64, 1, False]           
 17                  -1  1     36992  ultralytics.nn.modules.conv.Conv             [64, 64, 3, 2]                
 18            [-1, 13]  1         0  ultralytics.nn.modules.conv.Concat           [1]                           
 19                  -1  1     86720  ultralytics.nn.modules.block.C3k2            [192, 128, 1, False]          
 20                  -1  1    147712  ultralytics.nn.modules.conv.Conv             [128, 128, 3, 2]              
 21            [-1, 10]  1         0  ultralytics.nn.modules.conv.Concat           [1]                           
 22                  -1  1    378880  ultralytics.nn.modules.block.C3k2            [384, 256, 1, True]           
 23        [16, 19, 22]  1    431062  ultralytics.nn.modules.head.Detect           [2, [64, 128, 256]]           
YOLO11n summary: 319 layers, 2,590,230 parameters, 2,590,214 gradients, 6.4 GFLOPs

Transferred 448/499 items from pretrained weights
TensorBoard: Start with 'tensorboard --logdir runs/detect/train', view at http://localhost:6006/
Freezing layer 'model.23.dfl.conv.weight'
AMP: running Automatic Mixed Precision (AMP) checks...
AMP: checks passed ✅
train: Scanning /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/label
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20240629_113134.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20240629_113136.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20240907_190005.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20240907_190007.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20250214_170005.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20250214_170020.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20250214_170033.jpg: corrupt JPEG restored and saved
train: WARNING ⚠️ /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/images/train/20250214_170035.jpg: corrupt JPEG restored and saved
train: New cache created: /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/labels/train.cache
val: Scanning /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/labels/
val: New cache created: /home/elisa/uni/tfg-ematos/test/dataset_faces_yolo/dataset/labels/val.cache
Plotting labels to runs/detect/train/labels.jpg... 
optimizer: 'optimizer=auto' found, ignoring 'lr0=0.01' and 'momentum=0.937' and determining best 'optimizer', 'lr0' and 'momentum' automatically... 
optimizer: AdamW(lr=0.001667, momentum=0.9) with parameter groups 81 weight(decay=0.0), 88 weight(decay=0.0005), 87 bias(decay=0.0)
TensorBoard: model graph visualization added ✅
Image sizes 640 train, 640 val
Using 8 dataloader workers
Logging results to runs/detect/train
Starting training for 10 epochs...
Closing dataloader mosaic

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       1/10      2.39G      1.677      4.118      1.798         14        640: 100%|██████████| 11/11 [00:03<00:00,  2.76it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  1.2
                   all         21         26    0.00258      0.618      0.174     0.0966

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       2/10      2.39G      1.291       3.36      1.399         18        640: 100%|██████████| 11/11 [00:01<00:00,  6.04it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.5
                   all         21         26    0.00339      0.821      0.362      0.256

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       3/10      2.41G      1.275      2.719      1.444         16        640: 100%|██████████| 11/11 [00:01<00:00,  6.16it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.8
                   all         21         26    0.00364      0.888      0.526      0.313

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       4/10      2.39G      1.219      2.413      1.321         17        640: 100%|██████████| 11/11 [00:01<00:00,  6.24it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.8
                   all         21         26    0.00378      0.921      0.648      0.446

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       5/10       2.4G      1.218      2.254       1.32         17        640: 100%|██████████| 11/11 [00:01<00:00,  6.25it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.8
                   all         21         26       0.99      0.477      0.684      0.443

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       6/10       2.4G      1.169       1.99      1.256         15        640: 100%|██████████| 11/11 [00:01<00:00,  6.35it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.2
                   all         21         26      0.864      0.506      0.648      0.474

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       7/10      2.39G      1.099      1.875      1.209         12        640: 100%|██████████| 11/11 [00:01<00:00,  6.43it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.5
                   all         21         26      0.835      0.569      0.727      0.523

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       8/10      2.39G      1.121      1.773      1.217         15        640: 100%|██████████| 11/11 [00:01<00:00,  6.33it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.4
                   all         21         26      0.752       0.65      0.818      0.611

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
       9/10      2.39G      1.051      1.669      1.191         14        640: 100%|██████████| 11/11 [00:01<00:00,  6.49it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.3
                   all         21         26      0.878      0.804      0.898      0.626

      Epoch    GPU_mem   box_loss   cls_loss   dfl_loss  Instances       Size
      10/10      2.39G      1.021      1.576      1.186         14        640: 100%|██████████| 11/11 [00:01<00:00,  6.28it/s]
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  7.4
                   all         21         26       0.81      0.879       0.95      0.674

10 epochs completed in 0.008 hours.
Optimizer stripped from runs/detect/train/weights/last.pt, 5.5MB
Optimizer stripped from runs/detect/train/weights/best.pt, 5.5MB

Validating runs/detect/train/weights/best.pt...
Ultralytics 8.3.74 🚀 Python-3.9.21 torch-2.2.2+cu121 CUDA:0 (NVIDIA GeForce RTX 3050 Ti Laptop GPU, 3902MiB)
YOLO11n summary (fused): 238 layers, 2,582,542 parameters, 0 gradients, 6.3 GFLOPs
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100%|██████████| 1/1 [00:00<00:00,  8.1
                   all         21         26      0.809      0.878       0.95      0.674
                  Adri         11         11      0.755      0.909      0.955      0.671
                 Elisa         15         15      0.864      0.847      0.946      0.677
Speed: 0.3ms preprocess, 2.6ms inference, 0.0ms loss, 1.4ms postprocess per image
Results saved to runs/detect/train
```

Algunos de los resultados del entremiento

<p align="center">
   <img src="https://github.com/user-attachments/assets/4557ebb9-bbb8-40e5-bf5e-9e3d55c0ccb0" 
      width="600">
</p>

## Semana 4 (24/02/24 - 2/03/2025)

La semana pasada porfin conseguí entrenar un modelo que reconociera mi cara y la de mi hermano.

<p align="center">
   <img src="https://github.com/user-attachments/assets/5218b757-cdd4-4939-867d-fbdffc4ca45f" 
      width="600">
</p>

<p align="center">
   <img src="https://github.com/user-attachments/assets/5ee4a8fb-21d7-47c7-87c3-44e2820358eb" 
      width="600">
</p>

Lo único es que no es muy preciso por lo que voy a probar a entrenar para que reconozca a otra persona para comprbar si el problema es que mi hermano y yo nos parecemos mucho.

<p align="center">
   <img src="https://github.com/user-attachments/assets/e8dadb57-e07d-47e3-a86c-2333c1d6b27f" 
      width="600">
</p>

Con esta nueva persona que he etiquetado funciona mucho mejor en cuanto a precisión, por lo que el modelo se entrena bien.

### Investigación

Ahora me encuentro en una fase de investigación para la estimulación cognitiva de las personas mayores.

(Buscar pantallas táctiles en aliexpress)

He tenido reunión con mi tutor Julio y nos hemos dado cuenta que mi modelo entrenado no funciona muy bien puesto que le ha detectado a él como Elisa en un 30% lo cuál es un **MUY RARO**.

Por tanto voy a seguir mejorando mi reconocimento facial.

Como el enfoque que estoy tomando es crear mis propias clases que serás las personas que tiene que reconocer, no estoy teniendo en cuenta las personas a las que no tiene que reconocer.

Para evitar "ignorar" a los desconocidos voy a probar face recognition de opencv para que detecte personas.