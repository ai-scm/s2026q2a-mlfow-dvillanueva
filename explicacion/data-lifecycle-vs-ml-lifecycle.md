# Relación entre Data Lifecycle y ML Lifecycle

## Introducción

El Data Lifecycle se enfoca en la gestión y procesamiento de datos, mientras que el ML Lifecycle amplía este proceso incorporando entrenamiento, validación, despliegue y administración de modelos de Machine Learning.

---

# Data Lifecycle

El ciclo de vida de los datos se centra en transformar datos en información útil.

## Etapas principales

1. Ingestión
2. Transformación
3. Consumo

Su objetivo principal es garantizar calidad, disponibilidad y acceso a los datos.

---

# ML Lifecycle

El ciclo de vida del modelo extiende el flujo de datos agregando etapas relacionadas con Machine Learning.

## Etapas principales

1. Preparación de datos
2. Entrenamiento
3. Validación
4. Tracking
5. Registro del modelo
6. Despliegue
7. Inferencia

El objetivo ya no es únicamente administrar datos, sino construir modelos capaces de generar predicciones.

---

# Conceptos que se mantienen

Al pasar de Data Lifecycle a ML Lifecycle, algunos conceptos continúan siendo fundamentales.

## Ingestión y transformación de datos

Los modelos siguen dependiendo de datos correctamente preparados y transformados antes del entrenamiento.

## Almacenamiento

Continúa siendo necesario almacenar información y artifacts generados durante el proceso.

## Automatización

Los pipelines automatizados siguen siendo esenciales para garantizar procesos reproducibles y organizados.

---

# Conceptos que cambian

## El resultado ya no son solo datos

Ahora el objetivo es producir un modelo entrenado capaz de realizar predicciones.

## Evaluación de desempeño

Además de procesar datos, ahora es necesario medir el desempeño del modelo mediante métricas como accuracy, precision o recall.

## Reproducibilidad del entorno

No solo deben reproducirse los datos, sino también el entorno y las dependencias utilizadas durante el entrenamiento.

---

# Conceptos que se amplían

El ML Lifecycle incorpora capacidades adicionales sobre el flujo tradicional de datos.

## Tracking de experimentos

MLflow permite registrar métricas, parámetros y configuraciones para comparar modelos y experimentos.

## Versionado y registro de modelos

Los modelos pueden administrarse por versiones y estados como Staging o Production.

## Despliegue y serving

El modelo puede exponerse como una API REST para ser consumido por otras aplicaciones.

## Inferencia

El sistema ya no solo entrega datos, sino predicciones generadas automáticamente.

## MLOps

Se integran prácticas similares a DevOps enfocadas en automatización, despliegue, monitoreo y trazabilidad de modelos.
