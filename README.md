# Predicción de la prioridad de triaje en urgencias pediátricas con Machine Learning

Modelo de clasificación que, a partir de la evaluación inicial de enfermería en urgencias pediátricas, predice la **prioridad de triaje (Baja, Media o Alta)**. Sirve para **detectar registros incoherentes** y **apoyar al personal nuevo**.

> ⚠️ Los datos son **sintéticos y con finalidad docente**: 1.000 registros simulados, sin pacientes reales. Proyecto realizado en el Grado en Ingeniería de la Salud (Universidad de Sevilla).

**Pregunta:** ¿qué prioridad recibirá un niño a partir de su evaluación inicial? Para responderla se usan el triángulo de evaluación pediátrica, las constantes vitales, las escalas, los antecedentes y el motivo de consulta.

## Resultados principales

| Modelo | Balanced accuracy (test) | Kappa ponderada | Infratriaje de prioridad Alta |
|---|---|---|---|
| **Regresión logística** (elegido) | **0,835** [IC 95 %: 0,79–0,88] | **0,859** | **11,3 %** |
| Perceptrón multicapa | 0,814 | 0,855 | 13,2 % |
| Gradient Boosting | 0,806 | 0,854 | 13,2 % |
| Árbol de decisión | 0,790 | 0,832 | 13,2 % |
| Random Forest | 0,776 | 0,823 | 11,3 % |
| KNN (selección de variables) | 0,763 | 0,825 | 20,8 % |
| Referencia (*dummy*) | 0,333 | 0,000 | 100 % |

- El modelo elegido acierta la prioridad en el **84 %** de los pacientes de prueba y su **acuerdo con la enfermera es casi perfecto** (kappa de 0,86).
- Se elige la **regresión logística** por cuatro motivos:
  - **Seguridad clínica:** es el modelo que menos subestima la prioridad alta (menor infratriaje).
  - **Estabilidad:** es el que menos sobreajusta.
  - **Interpretabilidad:** sus coeficientes muestran el peso de cada variable.
  - **Rendimiento:** queda en el grupo de cabeza, sin diferencias significativas con el MLP.
- **Variables más influyentes:**
  1. El **triángulo de evaluación pediátrica (TEP)**.
  2. La **frecuencia respiratoria y la cardiaca ajustadas a la edad**.
  3. La saturación de O₂, la deshidratación y el dolor.

  Este orden concuerda con la literatura clínica sobre triaje pediátrico.
- El modelo señala un **4,3 % de registros potencialmente incoherentes**, una lista manejable para una auditoría de calidad.

![Comparación de modelos con validación cruzada repetida](img/comparativa_cv.png)

![Matrices de confusión en el conjunto de prueba](img/matrices_confusion.png)

## Metodología

1. **Preparación de los datos:**
   - Control de calidad: duplicados y rangos fisiológicos plausibles.
   - Análisis de valores ausentes.
   - Análisis exploratorio bivariante.
   - Tratamiento de atípicos.
   - **Ingeniería de características con criterio clínico:** constantes relativas a la edad e indicadores de riesgo.
   - Imputación y codificación sin fuga de información.
2. **Aprendizaje supervisado:**
   - Árbol de decisión.
   - KNN con selección secuencial de variables.
   - Perceptrón multicapa.
   - Regresión logística.
   - Random Forest.
   - Gradient Boosting.

   Los hiperparámetros se ajustan con `GridSearchCV` y `RandomizedSearchCV`, y se usan pesos de clase balanceados.
3. **Estudio comparativo:**
   - Validación cruzada repetida 5×10.
   - Test de Friedman y test t corregido.
   - Curvas de aprendizaje.
   - Evaluación única en el conjunto de prueba, con intervalos de confianza por *bootstrap*.
4. **Interpretación:**
   - Importancia por permutación.
   - Coeficientes del modelo.
   - Detección de registros incoherentes.
   - Ejemplo de uso para apoyo al personal.
   - Limitaciones: pocos lactantes menores de 3 meses y datos sintéticos.

## Tecnologías

Python · pandas · NumPy · scikit-learn · SciPy · matplotlib · seaborn · Jupyter

## Estructura

```
triaje_pediatrico_ml.ipynb        → cuaderno completo y ejecutado
triaje_pediatrico.csv             → datos originales (sintéticos)
triaje_pediatrico_preparado.csv   → datos preparados para el modelado
DICCIONARIO_DATOS.md              → descripción de las variables
requirements.txt                  → dependencias
img/                              → figuras del README
```

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter lab triaje_pediatrico_ml.ipynb
```

## Autora

**Sara Durán Rodríguez** · Ingeniería de la Salud (Informática Clínica), Universidad de Sevilla
