# Ciclo de vida del modelo con MLflow y Docker

## Entrenamiento

En la fase de entrenamiento se utilizan los datos para construir un modelo de Machine Learning capaz de aprender patrones y realizar predicciones.

En el tutorial se utilizó un clasificador Random Forest de scikit-learn junto con el dataset Breast Cancer Dataset.

El entrenamiento se ejecutó dentro de Docker mediante el script:

```bash
python clf-train.py clf-model --outputTestData test.csv
```

Este proceso realiza:

- carga del dataset
- división de datos de entrenamiento y prueba
- entrenamiento del clasificador
- generación del modelo entrenado

Como resultado se genera la carpeta `clf-model/` con los artifacts del modelo.

---

## Validación

Después del entrenamiento se evalúa el desempeño del modelo utilizando datos de prueba.

Durante esta fase se calculan métricas como:

- accuracy
- precision
- recall

MLflow registra automáticamente estas métricas para permitir comparar experimentos y validar el rendimiento del modelo.

La validación permite verificar si el modelo tiene un comportamiento adecuado antes de desplegarlo.

---

## Registro

En la fase de registro el modelo entrenado se almacena en MLflow Registry.

Esto permite:

- versionar modelos
- guardar métricas y parámetros
- administrar diferentes versiones
- asignar estados como Staging o Production

El registro se realizó mediante el comando:

```bash
python clf-train-registry.py clf-model "http://localhost:8000" \
--outputTestData test.csv
```

El modelo quedó visible en la interfaz de MLflow disponible en:

```text
http://localhost:8000
```

---

## Despliegue

En la fase de despliegue el modelo es expuesto mediante una API REST utilizando MLflow Model Serving.

El despliegue se realizó con el comando:

```bash
mlflow models serve \
-m models:/clf-model@Staging \
-p 1234 \
-h 0.0.0.0 \
--env-manager local
```

Con esto el modelo queda disponible para recibir solicitudes HTTP desde otras aplicaciones o servicios.

Docker garantiza que el entorno de ejecución sea reproducible y consistente.

---

## Inferencia

La inferencia corresponde al uso del modelo ya desplegado para generar predicciones sobre nuevos datos.

Las predicciones se realizaron enviando un archivo CSV al endpoint REST:

```bash
curl http://localhost:1234/invocations \
-H 'Content-Type: text/csv' \
--data-binary @test.csv
```

El modelo procesa los datos recibidos y devuelve probabilidades o predicciones generadas automáticamente.

Esta etapa representa el consumo final del modelo desplegado.
