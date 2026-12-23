# Detección de enfermedades en hojas de café

Comparación de cuatro modelos YOLO ajustados para detectar enfermedades, plagas y deficiencias nutricionales en hojas de café. La pregunta es práctica: ¿qué modelo es lo bastante ligero para usarse en campo y sigue siendo preciso?

Proyecto académico desarrollado durante el Máster en Big Data y Ciencia de Datos de la VIU.

## Resultados

El modelo más pequeño, **YOLO11n**, iguala a los grandes: mAP50 de 0,970 con 2,6 millones de parámetros.

| Modelo | Precisión | Recall | mAP50 | mAP50-95 | Parámetros (M) | CPU con ONNX (ms) |
|---|---|---|---|---|---|---|
| **YOLO11n** | 0,924 | 0,936 | **0,970** | 0,911 | 2,58 | **22,3** |
| YOLO12n | 0,912 | 0,956 | 0,968 | 0,911 | 2,56 | 25,3 |
| YOLO11s | 0,916 | 0,930 | 0,965 | 0,908 | 9,42 | 52,6 |
| YOLO12s | 0,937 | 0,923 | 0,968 | 0,910 | 9,24 | 63,2 |

Métricas sobre el conjunto de validación (1.876 imágenes), con imágenes de 640 px y 50 épocas. Los datos completos están en [`comparacion_modelos.csv`](comparacion_modelos.csv).

## Datos

Se combinaron conjuntos públicos de imágenes etiquetadas, con 13 clases:

- **Enfermedades y plagas:** cercospora, phoma, roya y minador
- **Hoja sana**
- **Deficiencias:** boro, calcio, fósforo, hierro, magnesio, manganeso, potasio y nitrógeno

El aumento de datos para equilibrar las clases se aplicó solo al conjunto de entrenamiento. Las imágenes no están incluidas en el repositorio.

## Estructura

```plaintext
notebooks/Modelos.ipynb    # Preparación de datos, entrenamiento y comparación
notebooks/Modelo2.ipynb    # Experimentos adicionales
comparacion_modelos.csv    # Métricas de los cuatro modelos
requirements.txt           # Dependencias
```

## Cómo usarlo

```bash
git clone https://github.com/AlexPrietoRomani/detection-diseases-coffee.git
cd detection-diseases-coffee
pip install -r requirements.txt
```

Abre `notebooks/Modelos.ipynb` y cambia las rutas de los datos por las tuyas antes de ejecutarlo.

## Limitaciones

- Las métricas son de validación; falta evaluarlo con fotos propias tomadas en campo.
- El tiempo de inferencia se midió en CPU de escritorio, no en un celular.

## Licencia

MIT.
