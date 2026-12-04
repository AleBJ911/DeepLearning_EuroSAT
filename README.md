# Clasificación de uso de suelo en imágenes satelitales (EuroSAT)
 
**CNN desde cero, Transfer Learning y Fine-Tuning con ResNet-50**
 
Proyecto final de Deep Learning · Alejandra Bustos
 
Clasificación multiclase de parches de imágenes Sentinel-2 (EuroSAT RGB, 64 × 64 px) en 10 clases de uso y cobertura del suelo. Se comparan tres técnicas bajo las mismas particiones, la misma normalización y las mismas métricas.
 
## Datos
 
- **Fuente:** [EuroSAT Dataset (Kaggle, apollo2506)](https://www.kaggle.com/datasets/apollo2506/eurosat-dataset), basado en Helber et al. (2019), *EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification*, IEEE JSTARS.
- **Tamaño:** 27 000 imágenes RGB de 64 × 64 px, 10 clases (2 000 a 3 000 por clase; desbalance máximo 1.5 : 1).
- **Clases:** AnnualCrop, Forest, HerbaceousVegetation, Highway, Industrial, Pasture, PermanentCrop, Residential, River, SeaLake.
- Sin imágenes ilegibles, sin etiquetas nulas y sin duplicados exactos (MD5).
 
## Metodología
 
**Partición:** estratificada 70 / 15 / 15 (`random_state=42`): 18 900 entrenamiento, 4 050 validación y 4 050 prueba. La normalización se calcula solo con entrenamiento y se verificó que no hay hashes compartidos entre particiones.
 
| Técnica | Qué se entrena |
|---|---|
| 1. CNN desde cero | Toda la red (4 bloques conv, inicialización He). Tres variantes: sin regularización, L2 + Dropout, L2 + Dropout + aumento de datos |
| 2. Transfer Learning | Solo una cabeza nueva sobre ResNet-50 (ImageNet) congelada, entrada 224 × 224 |
| 3. Fine-Tuning | Cabeza + bloque `conv5` de ResNet-50, con Adam (lr = 1e-5) |
 
Aumento de datos (solo entrenamiento): volteos horizontal y vertical y rotaciones de 90°. EarlyStopping y ReduceLROnPlateau sobre `val_loss`.
 
## Resultados
 
Validación:
 
| Modelo | Train (%) | Validación (%) | Brecha (pp) | F1 macro | Parámetros entrenables |
|---|---:|---:|---:|---:|---:|
| CNN sin regularización | 99.98 | 96.77 | 3.22 | 0.9670 | 1 241 578 |
| CNN L2 + Dropout | 98.59 | 96.20 | 2.40 | 0.9610 | 1 241 578 |
| CNN L2 + Dropout + Aumento | 97.25 | 96.25 | 1.01 | 0.9623 | 1 241 578 |
| ResNet-50 Transfer Learning | 98.01 | 96.20 | 1.81 | 0.9606 | 20 490 |
| **ResNet-50 Fine-Tuning** | 99.41 | **97.60** | 1.81 | **0.9752** | 14 973 962 |
 
Modelo seleccionado con validación: **ResNet-50 con Fine-Tuning**. En prueba: **exactitud 97.88 %**, precisión macro 0.9773, recall macro 0.9791, **F1 macro 0.9780**.
 
Principales observaciones:
 
- El Fine-Tuning mejora 1.40 pp sobre Transfer Learning en validación.
- Transfer Learning con la base congelada no superó a la mejor CNN desde cero (96.20 % vs. 96.77 %).
- Las confusiones más frecuentes en prueba son AnnualCrop → PermanentCrop (20), HerbaceousVegetation → Pasture (6) y Forest → HerbaceousVegetation (5).
- Costo: la CNN tarda unos 7–9.5 s/época; ResNet-50 unos 47–50 s/época.
