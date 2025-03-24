## Semana 1 (03/03/2025 - 09/03/2025)

Para evitar que el algoritmo ignore las personas que no "conoce", uso haar cascade para detectar caras y para intentar evitar falsos positivos también tengo en cuenta los ojos.

<p align="center">
 <img src="https://github.com/user-attachments/assets/0d6d5b60-c0f7-4a6c-93aa-2f3f29705570" width="350">
</p>

He usado este [articulo](https://github.com/RoboticsURJC/tfg-ematos/blob/main/articles/Face_Recognition_using_Open_Source_Computer_Vision_Library_OpenCV_with_Python.pdf) para probar haar cascade y la siguente página [opencv](https://www.geeksforgeeks.org/opencv-python-program-face-detection/).

El modelo que he estado entrenando no funciona bien puesto que hace falsas deteciones, por ello he probado a entrenar un modelo usando un dataset ya creado para comprobar si es que la forma de entrenamiento que estoy siguiendo es incorrecta.

Para ello me he ayudado del siguiente tutorial: [entrenamiento](https://blog.roboflow.com/how-to-train-yolov8-on-a-custom-dataset/)

Con este ejemplo, el entrenamiento ha funcionado por lo que el problema no es la forma de entrenar.

<p align="center">
 <img src="https://github.com/user-attachments/assets/04eb3ba5-d480-40ee-a4fe-2ac17cd89a72" width="350">
</p>


## Semana 2 (10/03/2025 - 15/03/2025)

https://www.luisllamas.es/en/miniconda-on-raspberry-pi/

https://docs.ultralytics.com/guides/raspberry-pi/#install-ultralytics-package
