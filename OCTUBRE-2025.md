# Semana 1 (01/10/2025 - 04/10/2025)

Hace unas semanas probé instalar las librerías de la Neural Stick en la Raspberry Pi, pero me fue imposible hacer que funcionara.

Seguí los pasos aquí propuestos:
[setup neural stick y raspberry](https://www.intel.com/content/www/us/en/developer/articles/guide/raspberry-pi-4-and-intel-neural-compute-stick-2-setup.html)

Pero me surgieron problemas porque mi sistema operativo no era Raspbian 10. 

Decidí cambiar de sistema operativo, pero aparecieron nuevos conflictos: algunas librerías que uso no eran compatibles y OpenVINO tampoco se instalaba correctamente.

Encontré un repositorio ([repo openvino](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_linux.md)) que decía cómo instalar la librería en ubuntu 20.04 y 18.04, así que otra vez cambié de sistema operativo a 20.04 para pobrar a ver si funcionaba.

Pero me llevé otra sorpresa: la versión 20.04 venía sin interfaz gráfica. Por un momento pensé que la imagen se había cargado mal, pero no, era la versión “minimalista”, así que descarté esta solución también.

Este repo tiene un script que te automatiza los pasos de instalacion de librerias y dependecias de openvino [script útil](https://github.com/EthanGaoTianyu/NCS2Data/blob/main/Shell%20code/OpenVINORuntime.sh) me funcionó hasta cierto punto pero no acabó de compilar.

Así que finalmente, sin la neural stick funcianando y sin encontrar una solución óptima de reconocimiento facial con la google coral he decidido pasar a otro planteamiento.

La raspberry va ser el núcleo de los sensores y todo lo hardware y mi portátil va a ser el "cerebro".
Va ser como un sistema distribuido.
El portátil y la raspberry **tienen que estar conectados a la misma red** para que funcione. 

Este es un poco el principio del funcionamiento que tengo por ahora:
<img width="743" height="502" alt="image" src="https://github.com/user-attachments/assets/e631b4e6-1687-430e-8a56-2d29f16dd06b" />



***

<br>

# Semana 2 (05/10/2025 - 12/10/2025)

Esta semana he tenido reunión con mi tutor Julio y me ha dado alguno consejos para mejorar mi planteamiento.

Está bien la idea de cliente-servidor pero hay que medir la latencia que hay entre ellos porque podría ser un problema en la aplicación.

También me ha ayudado con la idea del diseño del robot:

- No debería tener una altura mayor que la de nuestros ojos cuando estamos sentados.

- La pantalla no puede ser muy pequeña.

Además, también he aprovechado para comprar algunas cosillas para empezar a "trastear"

<br>

<img width="753" height="769" alt="image" src="https://github.com/user-attachments/assets/415e5240-f68f-4e97-b913-86f82ec99fc6" />

<br>

***

<br>

# Semana 3 (19/10/2025-25/10/2025)

Me han llegado las componentes que pedí, así que voy a "cacharrear" un poco esta semana.

[servo ejemplo](https://www.tecnosalva.com/control-de-un-servomotor-con-arduino/)

[modulo lcd ejemplo](https://forum.arduino.cc/t/arduino-mega-y-pantalla-tft-psi-ili9341/353430)

Además también he estado probando código, pero me ha estado dando fallo la imagen pues me salía azul al intentar usar la librería pyside5.


<br>

``` python 
def update_frame(self):
        frame = self.picam2.capture_array()
        if frame is not None:
            frame = cv2.flip(frame, 1)

            # Aseguramos que el frame sea continuo en memoria
            frame = np.ascontiguousarray(frame)

            # Convertir correctamente a RGB para mostrar
            rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)

            h, w, ch = rgb.shape
            bytes_per_line = ch * w

            img = QImage(rgb.data, w, h, bytes_per_line, QImage.Format_RGB888)
            pixmap = QPixmap.fromImage(img).scaled(640, 480, Qt.KeepAspectRatio)
            self.image_label.setPixmap(pixmap)

            # Guardamos el frame original (BGR) para enviar al servidor
            self.current_frame = frame

```

Para ver el formato de la imagen que devuelve la camera pi 

``` python
print(self.picam2.camera_config)
```

``` python
'format': 'XBGR8888'
```
<br>

:exclamation:  Para solucionar el problema hay que eliminar la conversión de BGR a RGB, y el formato de QImage de RGB888 a RGBA8888 :exclamation: 

<br>


***

<br>

# Semana 4 (27/10/2025-31/10/2025)

Ya tengo la interfaz más o menos bonita para el registro.

Hice dos versiones, una con la librería de tinker y otra con pyside.

**TINKER:**

<p align="center">
  <img src="https://github.com/user-attachments/assets/d8834fc5-67b7-4ba7-9c5d-bb71718e85f4" width="45%">
  <img src="https://github.com/user-attachments/assets/67030ab1-9c3c-465f-9ba2-048568c3fce9" width="45%">
</p>

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/54887d1c-5b99-4ee3-aa04-de9363f002b5" width="45%">
  <img src="https://github.com/user-attachments/assets/09812693-a4de-4f71-9346-2984f6705316" width="45%">
</p>

<br>

**PYSIDE5:**

<p align="center">
  <img src="https://github.com/user-attachments/assets/07f91036-0496-4e83-9b4d-77c8cc27ae59" width="45%">
  <img src="https://github.com/user-attachments/assets/c11525d9-43b2-4b17-adc3-253ee292dab4" width="50%">
</p>

<br>
<br>

En el servidor se puede observar: 

<img width="740" height="374" alt="Screenshot from 2025-11-02 13-51-31" src="https://github.com/user-attachments/assets/7a583e6f-2eef-4c0f-a5ed-26b3e5e24031" />

<br>

<br>

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1095ec35-3b4b-4de9-beea-9fa070bbeb4b" width="45%">
  <img src="https://github.com/user-attachments/assets/a78dcb40-9231-4c39-9750-137a59871e71" width="50%">
</p>
<br>
<br>
<br>

En el servidor se puede observar: 

<img width="740" height="374" alt="Screenshot from 2025-11-02 13-53-10" src="https://github.com/user-attachments/assets/5e43a5da-5f5a-4be1-869d-fd190a015ecb" />


<br>
<br>
<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/dcc178d9-cabf-441b-a881-348311de559a" width="45%">
  <img src="https://github.com/user-attachments/assets/8281dbec-f582-4aba-87ae-c99eb7c64bc0" width="50%">
</p>

<br>
<br>


En el servidor se puede observar: 

<img width="740" height="374" alt="Screenshot from 2025-11-02 13-54-08" src="https://github.com/user-attachments/assets/6229f9c1-698d-4260-90d3-5d150620fd4c" />
