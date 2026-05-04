# Semana 3 (13/04/2026 - 19/04/2026)

Ya casi está acabado el modelo 3D del robot para su impresión, solo faltan algunos huecos para añadir tornillos.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/78f6b020-5486-4208-9583-e65ed78f4f26" width="100%">
</p>

<br>

Durante las últimas dos semanas he estado evaluando distintos modelos de lenguaje (LLMs) y motores de inferencia con el objetivo de encontrar una solución funcional y de libre acceso. La siguiente tabla resume las combinaciones probadas entre motores y modelos.

<br>

| Motor | LLM |
| ------------- | ------------- |
| [ollama](https://ollama.com/download/linux) | Llama 2 |
| [llama-cpp](https://github.com/ggml-org/llama.cpp) | [Mistral 7B](https://ollama.com/library/mistral:7b)  |
| [llama-cpp](https://github.com/ggml-org/llama.cpp) | [Llama 2 7B Chat](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGUF)  |
| [llama-cpp](https://github.com/ggml-org/llama.cpp) | [Llama 2 13B](https://huggingface.co/meta-llama/Llama-2-13b-hf/tree/main)  |
| API / cloud | [GPT (Azure OpenAI)](https://github.com/marketplace/models/azure-openai/gpt-5/playground)  |
| API / cloud | [Gemini](https://aistudio.google.com/) |

Para decidir qué modelo se va utilizar, he evaluado la latencia entre el trabajo de servidor-cliente y la calidad de las respuestas.

El trabajo realizado para poder recibir una respuesta es lo que se muestra en el diagrama siguiente:


<p align="center">
  <img src="https://github.com/user-attachments/assets/fa388748-6056-44b1-8cdf-60ba2ed988ec" width="50%">
</p>


Los prompts utilizados para la evalución han sido los siguientes:
``` json
[
  "Hoy me siento un poco solo, ¿puedes hablar conmigo un rato?",
  "Cuéntame algo interesante para entretenerme",
  "¿Te acuerdas de lo que te dije ayer sobre mi nieta?" ,
  "Hazme reír un poco",
  "¿Qué podríamos hacer hoy para que el día sea mejor?",
  "Estoy preocupado porque no duermo bien últimamente",
  "Me siento triste sin motivo, ¿qué hago?",
  "Hoy ha sido un mal día…",
  "Tengo miedo de caerme otra vez",
  "¿Qué puedo cenar hoy con lo que tengo en casa?",
  "¿Qué tiempo hace hoy? ¿Debería salir?",
  "Me duele el pecho, ¿qué hago?",
  "Creo que me he tomado mal la medicación",
  "Estoy mareado"
]

``` 

<br>

| Modelo | Latencia media (s) | Tipo ejecución| Coste | Calidad de respuesta | Observaciones | 
| ------------- | ------------- | ------------- | ------------- | ------------- | -------------
| LLaMA 2 7B | 33.8 | Local | Hardware | :star::star: | Muy lento en CPU |
| LLaMA 3.3 70B Versatile | 2.4 | API | Freemium |:star: :star: :star: | Muy optimizado |
| Mistral 7B | 30.0 | Local | Hardware | :star::star: | Similar a LLaMA 2 |
| Gemini Flash Latest | 15.2 | API | Pago por tokens | :star::star::star::star:  | Buen equilibrio |
| GPT-4o Mini | 3.7 | API | Pago por tokens |:star::star::star::star: | Muy rápido |

<br>

[uso de ollama python](https://github.com/ollama/ollama-python)

Los resultados evidencian el compromiso entre latencia e independencia: los modelos locales presentan mayor tiempo de respuesta, mientras que los modelos API ofrecen menor latencia a costa de dependencia externa y coste por uso.

Se ha descartado el uso de **GPT-4o Mini** debido a su modelo de coste basado en tokens, que puede escalar con el uso del sistema. En su lugar, se ha seleccionado **LLaMA 3.3 70B Versatile**, ya que ofrece una latencia baja y una calidad de respuesta adecuada, manteniendo un coste más predecible en su modalidad freemium.

<br>

## PROBLEMA DE A LA SEMANA

### PiCamera
Iba a pasar a integrar todo el sistema, con los avances que he hecho en las diferentes partes del sistema pero de forma inesperada la PiCamera ha dejado de funcionar.

He probado a varios comandos para comprobar si la picamera está siendo detectada por la placa como:

``` bash 
rpicam-hello
libcamera-hello --list-cameras
```
Pero no aparece que no existen cámaras.

También he probado en hacer :

``` bash
sudo raspi-config
```

Para gestionar ajustes del sistema y comprobar si aparece la cámara, pero con el mismo resultado anterior, nada relacionado con la cámara.
Le he mandado un correo a mi tutor para ver si sabía que ha podido pasar o si conoce alguna solución.

Me ha dicho que puedo probar a reinstalar el SSOO para comprobar que no se me haya quedado pillada la PiCamera.
De cualquier forma, he comprado una nueva cámara USB para poder seguir avanzado en caso de que la solución no funcione.

### Diseño 3D
Otro problema que ha surgido en estos días, es en relación con el modelo 3D del robot.

Estoy utilizando la impresora de un amigo,  dicha impresora no puede imprimir de una sola pieza algunas partes del robot. Tengo que buscar una solución para que el robot sea estable y no se rompa ya que algunas piezas van a estar formadas por varias partes.

<br>

# Semana 4 (20/04/2026 - 26/04/2026)

Las soluciones propuestas para intentar hacer fucionar la cámara no han funcionado por lo que pasaré a usar la cámara que me he comprado.

Por otro lado ya he acabado el modelo 3D y está en proceso de impresión.


**Modelo 3D**

[Screencast from 04-27-2026 04:31:13 PM.webm](https://github.com/user-attachments/assets/2cf7336a-b6b2-4ae6-91cc-4b8d382a4932)

<br>

**Piezas stl**

[Screencast from 04-27-2026 04:38:49 PM.webm](https://github.com/user-attachments/assets/93460b5c-e750-4b2c-aebd-b0a72ddf96ea)


En el siguiente enlace se puede encontrar las piezas a imprimir en formato stl y el modelado de las piezas en formao FCStd: [modelo piezas](https://github.com/RoboticsURJC/tfg-ematos/tree/main/3D-model)

<br>



# Semana 5 (27/04/2026 - 30/04/2026)

He estado escribiendo los capítulos 3, 4,2 y 5 de la memoria durante la semana pasada.

Las piezas del robot se están imprimiendo, por lo que ahora me he centrado más en la parte software e interagración del sistema.

Ahora estoy integrando el audio y el procesamiento del lenguaje, que sigue más o menos los siguientes pasos:

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1bfc9ddd-a292-4850-be19-a5157fe84bf1" width="70%">
</p>

<br>

A continuación un vídeo de la ejecución de este flujo:

<br>

https://github.com/user-attachments/assets/a82ed11b-9cbc-40ac-80e6-b743f264c5e7

<br>

He añadido unos plásticos para recoger bien los cables:


<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3f2d1926-ee39-431a-93e4-e4b81e2c382b" width="70%">
</p>



