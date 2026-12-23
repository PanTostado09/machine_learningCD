# Machine Learning — Checkpoint 7

**Alumno:** Ian Zaid (PanTostado09)
**Materia:** Ciencia de datos — Hybridge Education
**Checkpoint 7:** Apliquemos lo aprendido (Fundamentos de Machine Learning)

Repositorio de trabajo a partir de la plantilla de la materia
(`mendiolaleonel2002-debug/machine_learningCD`), con los notebooks
ejecutados, verificados y las preguntas contestadas en las celdas.

## Contenido

- `1_validacion_modelos.ipynb` — Validación de un árbol de decisión que
  predice precios de casas en Melbourne (`data/melb_data.csv`). El MAE dentro
  de la muestra es engañosamente bajo (435 dólares); al separar entrenamiento
  y validación con `train_test_split`, el MAE real de validación es de
  258,616 dólares. Respuesta incluida comparando ambos errores.
- `2_underfitting_y_overfitting.ipynb` — Experimento con `max_leaf_nodes`
  (5 a 5000 hojas) midiendo el MAE de validación. Pocas hojas subajustan
  (underfitting) y demasiadas sobreajustan (overfitting); la mejor
  configuración de la corrida fue 700 hojas, con MAE de 242,955 dólares.
  Incluye la gráfica MAE vs nodos y la respuesta en celda.
- `data/melb_data.csv` — Dataset de precios de vivienda en Melbourne.

## Cómo ejecutarlos

```bash
pip install -r requirements.txt
jupyter notebook
```

Ejecuta los notebooks en orden y las celdas de arriba hacia abajo. Todas las
salidas y gráficas ya están incrustadas como evidencia.
