# Semana 1 (01/10/2025 - 04/10/2025)

Hace unas semanas estuve probando la instalación de las librerías del neural stick en la raspberry pero me fue imposible instalar dicha librería.

Seguí los pasos aquí propuestos:
[setup neural stick y raspberry](https://www.intel.com/content/www/us/en/developer/articles/guide/raspberry-pi-4-and-intel-neural-compute-stick-2-setup.html)

Pero me surgieron problemas puesto que tenía instalado otro sistema operativo que no era raspbian 10. 

Entonces, cambié de sistema operativo  pero surgieron otros problemas con la incompatibilidad de otros librerías que utilizo y la libreria de openvino tampoco se instalaba correctamente.

Encontré un repositorio ([repo openvino](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_linux.md)) que decía cómo instalar la librería en ubuntu 20.04 y 18.04, así que otra vez cambié de sistema operativo a 20.04 para pobrar a ver si funcionaba.

Pero la version 20.04 viene sin interfaz gráfica, cosa que me costó entender puesto que pensé que se había cargado mal la imagen.
por lo que descarté esta solución también. 

Este repo tiene un script que te automatiza los pasos de instalacion de librerias y dependecias de openvino [script útil](https://github.com/EthanGaoTianyu/NCS2Data/blob/main/Shell%20code/OpenVINORuntime.sh) me funcionó hasta cierto punto pero no acabó de compilar.

Así que finalmente, sin la neural stick funcianando y sin encontrar una solución óptima de reconocimiento facial con la google coral he decidido pasar a otro planteamiento.

La raspberry va ser el núcleo de los sensores y todo lo hardware y mi portátil va a ser el "cerebro".
Va ser como un sistema distribuido.
El portátil y la raspberry **tienen que estar conectados a la misma red** para que funcione. 

Este es un poco el principio del funcionamiento que tengo por ahora:
<img width="743" height="502" alt="image" src="https://github.com/user-attachments/assets/e631b4e6-1687-430e-8a56-2d29f16dd06b" />


