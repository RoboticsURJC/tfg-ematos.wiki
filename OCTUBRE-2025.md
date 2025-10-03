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


