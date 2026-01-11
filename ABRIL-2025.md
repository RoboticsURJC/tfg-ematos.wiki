## Semana 2 (07/04/2025 - 13/04/2025)

Estas semanas he estado intentando arreglar el entrenamiento con YOLO porque hace deteciones falsas y no he logrado hallar el problema, tras muchos intentos he pasado a probar otro método para reconocer caras.

Estoy probando a detectar caras usando la librería face_recognition y me he apoyado en un ejemplo que he encontrada para probarlo. [face-recognition](https://pypi.org/project/face-recognition/)

He tenido que instalar el módulo:

```bash
pip3 install face_recognition
```

El código original da fallo:

```bash
python3 test-face-rec.py 
Traceback (most recent call last):
  File "/home/elisa/uni/tfg-ematos/test/recognition-models/face-recognition/test-face-rec.py", line 54, in <module>
    face_encodings = face_recognition.face_encodings(rgb_small_frame, face_locations)
  File "/home/elisa/anaconda3/envs/tfg/lib/python3.9/site-packages/face_recognition/api.py", line 214, in face_encodings
    return [np.array(face_encoder.compute_face_descriptor(face_image, raw_landmark_set, num_jitters)) for raw_landmark_set in raw_landmarks]
  File "/home/elisa/anaconda3/envs/tfg/lib/python3.9/site-packages/face_recognition/api.py", line 214, in <listcomp>
    return [np.array(face_encoder.compute_face_descriptor(face_image, raw_landmark_set, num_jitters)) for raw_landmark_set in raw_landmarks]
TypeError: compute_face_descriptor(): incompatible function arguments. The following argument types are supported:
    1. (self: _dlib_pybind11.face_recognition_model_v1, img: numpy.ndarray[(rows,cols,3),numpy.uint8], face: _dlib_pybind11.full_object_detection, num_jitters: int = 0, padding: float = 0.25) -> _dlib_pybind11.vector
    2. (self: _dlib_pybind11.face_recognition_model_v1, img: numpy.ndarray[(rows,cols,3),numpy.uint8], num_jitters: int = 0) -> _dlib_pybind11.vector
    3. (self: _dlib_pybind11.face_recognition_model_v1, img: numpy.ndarray[(rows,cols,3),numpy.uint8], faces: _dlib_pybind11.full_object_detections, num_jitters: int = 0, padding: float = 0.25) -> _dlib_pybind11.vectors
    4. (self: _dlib_pybind11.face_recognition_model_v1, batch_img: list[numpy.ndarray[(rows,cols,3),numpy.uint8]], batch_faces: list[_dlib_pybind11.full_object_detections], num_jitters: int = 0, padding: float = 0.25) -> _dlib_pybind11.vectorss
    5. (self: _dlib_pybind11.face_recognition_model_v1, batch_img: list[numpy.ndarray[(rows,cols,3),numpy.uint8]], num_jitters: int = 0) -> _dlib_pybind11.vectors

Invoked with: <_dlib_pybind11.face_recognition_model_v1 object at 0x729e4b948270>, array([[[125, 119, 116],
        [ 87,  82,  83],
        [ 88,  83,  85],
        ...,
        [199, 199, 203],
        [200, 199, 202],
        [202, 200, 200]],

       [[118, 114, 107],
        [ 88,  85,  81],
        [ 86,  79,  77],
        ...,
        [200, 200, 202],
        [199, 199, 200],
        [199, 199, 199]],

       [[ 89,  86,  88],
        [ 86,  82,  83],
        [ 76,  69,  70],
        ...,
        [198, 197, 200],
        [199, 199, 201],
        [199, 199, 201]],

       ...,

       [[161, 160, 163],
        [162, 163, 167],
        [161, 163, 167],
        ...,
        [146, 148, 152],
        [147, 148, 149],
        [148, 148, 148]],

       [[158, 159, 160],
        [158, 160, 162],
        [157, 159, 160],
        ...,
        [145, 146, 148],
        [148, 148, 149],
        [148, 147, 150]],

       [[158, 158, 160],
        [157, 159, 160],
        [156, 158, 159],
        ...,
        [145, 145, 146],
        [145, 145, 147],
        [146, 146, 150]]], dtype=uint8), <_dlib_pybind11.full_object_detection object at 0x729e4e924df0>, 1
```

Y buscando el problema he encontrado la solución para hacer que funcione [solución](https://github.com/ageitgey/face_recognition/issues/1582).

Hay que añadir estas líneas en el programa.
```python
rgb_small_frame = small_frame[:, :, ::-1]
rgb_small_frame = cv2.cvtColor(rgb_small_frame , cv2.COLOR_BGR2RGB)
face_locations = face_recognition.face_locations(rgb_small_frame)
```
<br>

He realizado algunos cambios importantes en el código para mejorar el reconocimiento de personas.

- El código ahora usa un archivo .pkl para almacenar las características faciales, lo que evita tener que recalcularlas cada vez que se ejecuta el programa.

- He agregado múltiples imágenes por persona para que el sistema sea más preciso al reconocer a una persona, ya que se compara con varias imágenes en lugar de una sola.

Usando este método para reconocer caras he tenido mejores resultados que con otros métodos. <br> <br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/36ac66d7-139d-427e-8768-d9b6bf14ce4c" width="350" style="display: inline-block;" />
  <img src="https://github.com/user-attachments/assets/f9177857-424e-4713-a962-faa1fa821c26" width="350" style="display: inline-block;" />
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/2642ce27-f59b-4fc3-baa3-683a6321677a" width="500" style="display: inline-block;" />
</p>

Tras conseguir que reconzca personas conocidas, me he puesto a ver cómo hacer para que reconozca caras desconocidas apriori.

El objetivo es:
- [x] Detecte persona desconocida.
- [x] Pregunte si la quieres registar para que ya no sea desconocida.
- [x] Ir guiando al usuario para que registre a la persona.
- [x] Persona registrada.

<br>

**¿Problemas con los que me he encontrado?** 

Para introducir el nombre de la persona he utilizado input, pero es una función bloquante por lo que la cámara se queda congelada.

<br>

![register-p1](https://github.com/user-attachments/assets/c5eb5a6a-ae05-494f-ad04-11692a8a6da8)

<br>



***

<br>

## Semana 3 (14/04/2025 - 20/04/2025)

Ahora que he conseguido que reconozaca caras y resgistre caras desconocidas voy a intentar hacer una interfaz para el usuario.

Como estoy programando en python, buscando cómo crear la interfaz he encontrado que puedo usar las librerías como Tkinter, PyGObject, PyGTK.

### Tkinter 

- Información sobre [Tkinter](https://docs.python.org/es/3.13/library/tkinter.html)

- [código tinker](https://github.com/Kalebu/Python-CameraApp/blob/master/app.py)

He utilizado el código anterior de base para ver cómo funciona el módulo tkinter.

Este es un ejemplo de la salida. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/2a179197-010e-49fb-bd44-98f3f1cd12f5" width="500" style="display: inline-block;" />
</p>

La idea del funcionamiento de la API es:

- Estar detectando caras. Sino hay persona no se puede hacer el registro.

- Registrar persona desconocida y guardarla.

<br>

https://github.com/user-attachments/assets/7ea4999a-a77c-4d88-8b10-60395d372728


<br> <br>

### PyGObject

He querido probar a implementar una interfaz con la libreria pyGObject pero me ha dado problemas para la instalación.

```bash
pip3 install PyGObject
Collecting PyGObject
  Using cached pygobject-3.52.3.tar.gz (1.2 MB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Installing backend dependencies ... done
  Preparing metadata (pyproject.toml) ... error
  error: subprocess-exited-with-error
  
  × Preparing metadata (pyproject.toml) did not run successfully.
  │ exit code: 1
  ╰─> [23 lines of output]
      + meson setup /tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4 /tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4/.mesonpy-s4wdw17p -Dbuildtype=release -Db_ndebug=if-release -Db_vscrt=md -Dtests=false -Dwheel=true --wrap-mode=nofallback --native-file=/tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4/.mesonpy-s4wdw17p/meson-python-native-file.ini
      The Meson build system
      Version: 1.7.2
      Source dir: /tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4
      Build dir: /tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4/.mesonpy-s4wdw17p
      Build type: native build
      Project name: pygobject
      Project version: 3.52.3
      C compiler for the host machine: cc (gcc 11.4.0 "cc (Ubuntu 11.4.0-1ubuntu1~22.04) 11.4.0")
      C linker for the host machine: cc ld.bfd 2.38
      Host machine cpu family: x86_64
      Host machine cpu: x86_64
      Program python3 found: YES (/home/elisa/anaconda3/envs/tfg/bin/python)
      Found pkg-config: YES (/usr/bin/pkg-config) 0.29.2
      Run-time dependency python found: YES 3.9
      Found CMake: /usr/bin/cmake (3.22.1)
      Run-time dependency girepository-2.0 found: NO (tried pkgconfig and cmake)
      Not looking for a fallback subproject for the dependency girepository-2.0 because:
      Use of fallback dependencies is disabled.
      
      ../meson.build:31:9: ERROR: Dependency 'girepository-2.0' is required but not found.
      
      A full log can be found at /tmp/pip-install-4be9jexw/pygobject_aa4deea57a5c4502b435bad2c1c3d8d4/.mesonpy-s4wdw17p/meson-logs/meson-log.txt
      [end of output]
  
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: metadata-generation-failed

× Encountered error while generating package metadata.
╰─> See above for output.

note: This is an issue with the package mentioned above, not pip.
hint: See above for details.
```

Leyendo foros he visto que no hay soporte para ubuntu 22.04, por lo que no puedo probar esta librería. ([respuestas](https://github.com/beeware/toga/issues/3143))
 

<br>

### PySide6 

Pyside6 ofrece una api más moderna y que permite una mayor personalización.

[código ejemplo](https://www.pythonguis.com/tutorials/pyqt6-creating-your-first-window/)

```bash
 python3 PySide6-interface.py 
qt.qpa.plugin: From 6.5.0, xcb-cursor0 or libxcb-cursor0 is needed to load the Qt xcb platform plugin.
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: wayland, minimalegl, offscreen, vnc, eglfs, minimal, xcb, linuxfb, wayland-egl, vkkhrdisplay.

Aborted (core dumped)
```

He solucionado este problema instalando una librería ([solución](https://stackoverflow.com/questions/68036484/qt-qpa-plugin-could-not-load-the-qt-platform-plugin-xcb-in-even-though-it)).

```bash
sudo apt install libxcb-cursor0
pip install PyQt6
```
<br>

### Interacción humano-robot :robot: 

Mientras voy probando cómo hacer la interfaz también estoy buscando información sobre la interacción entre la máquina y la persona.

He encontrado:

- DialogFlow [(dialogflow)](https://cloud.google.com/dialogflow/docs)

- Rasa [(rasa)](https://rasa.com/)

- TinyLlama [(tinyllama)](https://github.com/jzhang38/TinyLlama)

<br>

#### - DialogFlow

Para instalar dialogflow

**Crear proyecto**

<p align="center">
  <img src="https://github.com/user-attachments/assets/2c7a5b53-6079-4c04-a5ec-bdfa8b15ce8a" width="500" style="display: inline-block;" />
</p>

**Habilitar API**

<p align="center">
  <img src="https://github.com/user-attachments/assets/d5f473f6-e0f4-4dd5-8925-d74379b52a94" width="500" style="display: inline-block;" />
</p>


```bash
./install.sh 
Welcome to the Google Cloud CLI!

To help improve the quality of this product, we collect anonymized usage data
and anonymized stacktraces when crashes are encountered; additional information
is available at <https://cloud.google.com/sdk/usage-statistics>. This data is
handled in accordance with our privacy policy
<https://cloud.google.com/terms/cloud-privacy-notice>. You may choose to opt in this
collection now (by choosing 'Y' at the below prompt), or at any time in the
future by running the following command:

    gcloud config set disable_usage_reporting false

Do you want to help improve the Google Cloud CLI (y/N)?  N


Your current Google Cloud CLI version is: 518.0.0
The latest available version is: 518.0.0

┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                    Components                                                   │
├───────────────┬──────────────────────────────────────────────────────┬──────────────────────────────┬───────────┤
│     Status    │                         Name                         │              ID              │    Size   │
├───────────────┼──────────────────────────────────────────────────────┼──────────────────────────────┼───────────┤
│ Not Installed │ App Engine Go Extensions                             │ app-engine-go                │   4.7 MiB │
│ Not Installed │ Appctl                                               │ appctl                       │  21.0 MiB │
│ Not Installed │ Artifact Registry Go Module Package Helper           │ package-go-module            │   < 1 MiB │
│ Not Installed │ Cloud Bigtable Command Line Tool                     │ cbt                          │  19.1 MiB │
│ Not Installed │ Cloud Bigtable Emulator                              │ bigtable                     │   7.8 MiB │
│ Not Installed │ Cloud Datastore Emulator                             │ cloud-datastore-emulator     │  36.2 MiB │
│ Not Installed │ Cloud Firestore Emulator                             │ cloud-firestore-emulator     │  46.9 MiB │
│ Not Installed │ Cloud Pub/Sub Emulator                               │ pubsub-emulator              │  62.4 MiB │
│ Not Installed │ Cloud Run Proxy                                      │ cloud-run-proxy              │  13.3 MiB │
│ Not Installed │ Cloud SQL Proxy v2                                   │ cloud-sql-proxy              │  14.9 MiB │
│ Not Installed │ Cloud Spanner Emulator                               │ cloud-spanner-emulator       │  37.7 MiB │
│ Not Installed │ Google Container Registry's Docker credential helper │ docker-credential-gcr        │   1.8 MiB │
│ Not Installed │ Kustomize                                            │ kustomize                    │   4.3 MiB │
│ Not Installed │ Log Streaming                                        │ log-streaming                │  18.2 MiB │
│ Not Installed │ Managed Flink Client                                 │ managed-flink-client         │ 383.4 MiB │
│ Not Installed │ Minikube                                             │ minikube                     │  45.2 MiB │
│ Not Installed │ Nomos CLI                                            │ nomos                        │  33.3 MiB │
│ Not Installed │ On-Demand Scanning API extraction helper             │ local-extract                │  31.6 MiB │
│ Not Installed │ Skaffold                                             │ skaffold                     │  32.9 MiB │
│ Not Installed │ Spanner migration tool                               │ spanner-migration-tool       │  28.1 MiB │
│ Not Installed │ Terraform Tools                                      │ terraform-tools              │  66.6 MiB │
│ Not Installed │ anthos-auth                                          │ anthos-auth                  │  22.0 MiB │
│ Not Installed │ config-connector                                     │ config-connector             │  91.1 MiB │
│ Not Installed │ enterprise-certificate-proxy                         │ enterprise-certificate-proxy │  10.5 MiB │
│ Not Installed │ gcloud Alpha Commands                                │ alpha                        │   < 1 MiB │
│ Not Installed │ gcloud Beta Commands                                 │ beta                         │   < 1 MiB │
│ Not Installed │ gcloud app Java Extensions                           │ app-engine-java              │ 128.3 MiB │
│ Not Installed │ gcloud app Python Extensions                         │ app-engine-python            │   3.8 MiB │
│ Not Installed │ gcloud app Python Extensions (Extra Libraries)       │ app-engine-python-extras     │   < 1 MiB │
│ Not Installed │ gke-gcloud-auth-plugin                               │ gke-gcloud-auth-plugin       │   3.5 MiB │
│ Not Installed │ istioctl                                             │ istioctl                     │  24.7 MiB │
│ Not Installed │ kpt                                                  │ kpt                          │  15.1 MiB │
│ Not Installed │ kubectl                                              │ kubectl                      │   < 1 MiB │
│ Not Installed │ kubectl-oidc                                         │ kubectl-oidc                 │  22.0 MiB │
│ Not Installed │ pkg                                                  │ pkg                          │           │
│ Installed     │ BigQuery Command Line Tool                           │ bq                           │   1.8 MiB │
│ Installed     │ Bundled Python 3.12                                  │ bundled-python3-unix         │  89.2 MiB │
│ Installed     │ Cloud Storage Command Line Tool                      │ gsutil                       │  11.8 MiB │
│ Installed     │ Google Cloud CLI Core Libraries                      │ core                         │  21.4 MiB │
│ Installed     │ Google Cloud CRC32C Hash Tool                        │ gcloud-crc32c                │   1.4 MiB │
└───────────────┴──────────────────────────────────────────────────────┴──────────────────────────────┴───────────┘
To install or remove components at your current SDK version [518.0.0], run:
  $ gcloud components install COMPONENT_ID
  $ gcloud components remove COMPONENT_ID

To update your SDK installation to the latest version [518.0.0], run:
  $ gcloud components update


Modify profile to update your $PATH and enable shell command completion?

Do you want to continue (Y/n)?  Y

The Google Cloud SDK installer will now prompt you to update an rc file to bring the Google Cloud 
CLIs into your environment.

Enter a path to an rc file to update, or leave blank to use [/home/elisa/.bashrc]:  
Backing up [/home/elisa/.bashrc] to [/home/elisa/.bashrc.backup].
[/home/elisa/.bashrc] has been updated.

==> Start a new shell for the changes to take effect.


For more information on how to get started, please visit:
  https://cloud.google.com/sdk/docs/quickstarts
```