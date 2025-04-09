## Semana 2 (07/04/2025 - 13/04/2025)

Estoy probando a detectar caras usando la librería face_recognition y me he apoyado en un ejemplo que he encontrada para probarlo. [face-recognition](https://pypi.org/project/face-recognition/)

El código original da fallo y buscando el problema he encontrado la solución para hacer que funcione [solución](https://github.com/ageitgey/face_recognition/issues/1582).

Hay que añadir estas líneas en el programa.
```python
rgb_small_frame = small_frame[:, :, ::-1]
rgb_small_frame = cv2.cvtColor(rgb_small_frame , cv2.COLOR_BGR2RGB)
face_locations = face_recognition.face_locations(rgb_small_frame)
```