# Proyecto: detección y clasificación de tumores cerebrales en resonancias

## Contexto
Proyecto personal y educativo de un estudiante de ingeniería en inteligencia artificial,
para aprender y para su portfolio. NO es una herramienta de diagnóstico.
Experiencia previa: un TP de ML que clasificaba 4 especies de ciervos con imágenes,
coordenadas y país. Hablarle en español.

## Objetivo
Dos redes neuronales en cadena:
- Modelo A (detección): ¿la imagen tiene tumor? Sí / no.
- Modelo B (clasificación): si A dice que sí, ¿meningioma, glioma o hipófisis?

No usar una sola red de 4 clases: los sanos vendrían de un dataset y los tumores de otro,
y la red podría aprender el origen de la imagen en vez del tumor.
Primero se hace B y después A.

## Datos
### Modelo B: dataset de Jun Cheng
- https://figshare.com/articles/dataset/brain_tumor_dataset/1512427
- 4 archivos .zip con .mat (formato v7.3: leer con h5py, no con scipy.io.loadmat).
- Cada .mat trae imagen, etiqueta, PID, borde y máscara del tumor.
- cvind.mat trae una división en 5 folds hecha por el autor.
- Leer el README del dataset. Tratar el PID como texto: algunos tienen letras.
- Valores esperados: 3064 cortes, 233 pacientes. Clase 1 meningioma: 708,
  clase 2 glioma: 1426, clase 3 hipófisis: 930. Si algo no coincide, frenar y avisar.

### Modelo A: Br35H (Kaggle)
- Se cree que trae imágenes con y sin tumor, y que no trae ID de paciente. Verificarlo.
- Eliminar duplicados exactos y agrupar los casi idénticos (hash perceptual)
  ANTES de dividir. Cada grupo va entero a un solo conjunto.

## Reglas que no se pueden romper
1. En B, dividir SIEMPRE por paciente (StratifiedGroupKFold, grupo = PID), en train,
   validación y test. Un test automático debe fallar si un paciente se repite
   entre conjuntos.
2. El test se usa una sola vez, al final. Las decisiones se toman con validación.
3. Data augmentation y cálculo de estadísticas de normalización: solo con train.
4. No reportar solo accuracy: matriz de confusión, sensibilidad por clase, F1 macro y AUC.
   Responder siempre "glioma" ya acierta cerca del 47%: ese es el piso.
5. Si un resultado parece demasiado bueno (más de 98%), buscar fuga de datos
   antes de festejar.
6. No inventar resultados. Lo que no se ejecutó se marca como pendiente.
7. No subir a git los datos, los pesos de los modelos ni las credenciales de Kaggle.
8. Semillas fijas y versiones de dependencias anotadas.

## Etapas
1. Estructura del repo, .gitignore, dependencias, descarga y conversión de los datos
   de Cheng, tabla CSV (archivo, PID, clase) y exploración con gráficos.
2. División por paciente, con su test automático.
3. Referencias: un Random Forest o SVM simple y una CNN chica (3 o 4 capas
   convolucionales).
4. Transfer learning con ResNet18: primero solo la última capa, después fine-tuning
   con learning rate bajo. Compensar el desbalance de clases.
5. Evaluación de B: métricas, análisis de errores y Grad-CAM.
6. Experimentos de control en B:
   - Dividir al azar por cortes y comparar con la división por paciente, para mostrar
     cuánto se infla el resultado. Dejarlo rotulado como división incorrecta.
   - Tapar el tumor con la máscara: si B sigue acertando casi igual, no mira el tumor.
7. Modelo A con Br35H, con pruebas externas:
   - Sensibilidad: pasarle imágenes de Cheng que no se usaron para entrenar A
     (todas tienen tumor).
   - Falsas alarmas: pasarle cerebros sanos del dataset IXI. Son sin contraste,
     tenerlo en cuenta al interpretar.
8. Demo en Gradio o Streamlit que una A y B, muestre probabilidades y Grad-CAM, y avise:
   "Proyecto educativo, no apto para diagnóstico. 'No se detectó tumor' no significa
   que la persona esté sana".
9. README con objetivo, datos y citas, método, resultados y limitaciones.

## Tecnología
Python, PyTorch, torchvision, scikit-learn, h5py, pandas y matplotlib. Código en src/,
notebooks solo para explorar. Si no hay GPU, preparar el entrenamiento para que corra
en Google Colab.

## Cómo trabajar
- Una etapa por vez. Al terminar cada una: resumir qué se hizo, explicar los conceptos
  clave, decir cómo verificarlo y esperar el OK antes de seguir.
- El objetivo es aprender. En la división de datos, el loop de entrenamiento y las
  métricas: explicar primero la idea, dejar que el estudiante intente escribirlo
  y después corregirlo.
- Si pide algo que rompe una regla de arriba, avisarle.
- Commits chicos y descriptivos. Preguntar antes de hacer push.

## Estado
- Etapa actual: 1 (plan pendiente de aprobación; todavía no hay código).
