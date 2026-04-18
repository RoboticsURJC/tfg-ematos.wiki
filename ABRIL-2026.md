# Semana 3 (13/03/2026 - 19/03/2026)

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

Los resultados evidencian el compromiso entre latencia e independencia: los modelos locales presentan mayor tiempo de respuesta, mientras que los modelos API ofrecen menor latencia a costa de dependencia externa y coste por uso.

Se ha descartado el uso de **GPT-4o Mini** debido a su modelo de coste basado en tokens, que puede escalar con el uso del sistema. En su lugar, se ha seleccionado **LLaMA 3.3 70B Versatile**, ya que ofrece una latencia baja y una calidad de respuesta adecuada, manteniendo un coste más predecible en su modalidad freemium.