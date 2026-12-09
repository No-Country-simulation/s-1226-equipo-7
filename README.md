# 🛡️ Sistema de Detección de Fraude Transaccional
## Ciberseguridad | Fintech | S-1226 — Equipo 7

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Fraud%20Detection-purple)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Status](https://img.shields.io/badge/Status-MVP%20en%20desarrollo-orange)

---

## 👥 1. Equipo del Proyecto

| Integrante | Usuario / Contacto | Acceso solicitado |
|---|---|---|
| Angel De La Rosa | @Arcanalyra | Admin |
| Ivan Joel Rovner | rovnerivan@gmail.com | Admin |
| Sebastián Campo | @scamposul | Admin |
| Waner Acosta | Wanersalvadora@gmail.com | Admin |

**Organización:** S-1226 — Equipo 7  
**Área:** Ciberseguridad  
**Sector:** Fintech  
**Rol técnico:** Cybersecurity Engineer

> Los permisos de administrador deben ser concedidos por un propietario o administrador autorizado de la organización.

---

## 📌 2. Descripción del Proyecto

El proyecto consiste en desarrollar un sistema inteligente de detección de fraude transaccional para una fintech de pagos digitales en América Latina.

Con el crecimiento del volumen de transacciones entre usuarios, comercios y billeteras digitales, también aumenta el riesgo de operaciones fraudulentas.

La solución propone automatizar la identificación de patrones sospechosos, generar alertas accionables y explicar las razones que llevaron al modelo a clasificar una transacción como potencialmente fraudulenta.

El objetivo es proporcionar información clara y útil para los equipos de seguridad y compliance, reduciendo la dependencia de revisiones manuales.

## 🎯 3. Objetivos del Proyecto

- Detectar transacciones potencialmente fraudulentas.
- Identificar patrones anormales de comportamiento.
- Reducir el impacto del desbalance entre transacciones legítimas y fraudulentas.
- Implementar modelos de Machine Learning.
- Explicar las decisiones del sistema mediante información comprensible.
- Generar alertas para apoyar a los analistas de seguridad.
- Mejorar la eficiencia operacional de la fintech.

---

# 🏗️ 4. Arquitectura de la Solución

La arquitectura propuesta utiliza una estructura modular, separando la adquisición de datos, el procesamiento, la inteligencia artificial, la explicación de resultados y la visualización.

## 4.1. Arquitectura lógica

```mermaid
flowchart TD
    A["Dataset financiero público<br/>PaySim / IEEE-CIS"]
    B["Ingestión de datos<br/>Python / Pandas"]
    C["Preprocesamiento<br/>Limpieza y validación"]
    D["Feature Engineering<br/>Variables transaccionales"]
    E["Tratamiento del desbalance<br/>Class Weights / SMOTE"]
    F["Modelo de Machine Learning<br/>Detección de fraude"]
    G["Evaluación del modelo<br/>Precision / Recall / AUC-ROC"]
    H["Motor de decisión<br/>Clasificación por riesgo"]
    I["Explicabilidad<br/>Factores de alerta"]
    J["Dashboard interactivo<br/>Streamlit"]
    K["Analista de seguridad<br/>Compliance"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

## 4.2. Capas de la arquitectura

| Capa | Responsabilidad | Tecnología propuesta |
|---|---|---|
| Datos | Carga de transacciones financieras | PaySim / IEEE-CIS |
| Ingestión | Lectura y organización de datos | Python / Pandas |
| Procesamiento | Limpieza y transformación | Pandas / NumPy |
| Feature Engineering | Creación de variables relevantes | Scikit-learn |
| Balanceamiento | Tratamiento de clases minoritarias | Class Weights / SMOTE |
| Inteligencia | Entrenamiento y predicción | Scikit-learn / XGBoost |
| Evaluación | Validación del rendimiento | Precision / Recall / AUC-ROC |
| Explicabilidad | Interpretación de alertas | SHAP |
| Visualización | Panel de monitoreo | Streamlit |
| Persistencia | Almacenamiento de resultados | SQLite / PostgreSQL |

*Las tecnologías indicadas son recomendaciones para la implementación del MVP.*

## 4.3. Flujo de procesamiento

1. **Ingestión:** recepción del dataset de transacciones financieras.
2. **Preprocesamiento:** eliminación de inconsistencias y tratamiento de valores ausentes.
3. **Ingeniería de características:** creación de variables que permitan identificar comportamientos sospechosos.
4. **Balanceamiento:** aplicación de estrategias para tratar la baja proporción de transacciones fraudulentas.
5. **Entrenamiento:** desarrollo del modelo de clasificación.
6. **Evaluación:** medición de Precision, Recall y AUC-ROC.
7. **Clasificación:** categorización de las transacciones según su nivel de riesgo.
8. **Explicabilidad:** identificación de los principales factores asociados a cada alerta.
9. **Visualización:** presentación de resultados en un dashboard.
10. **Análisis:** consulta de alertas por parte del equipo de seguridad y compliance.

---

## 🧠 5. Inteligencia Artificial y Machine Learning

El sistema utilizará modelos de clasificación para identificar transacciones potencialmente fraudulentas.

### Modelos candidatos

- Logistic Regression.
- Random Forest.
- XGBoost.

La selección del modelo definitivo dependerá de los resultados obtenidos durante los experimentos.

### Tratamiento del desbalance de datos

En los datasets financieros reales, las transacciones fraudulentas representan una pequeña proporción del total.

Por esta razón, la accuracy no será utilizada como único indicador de rendimiento.

Se evaluarán estrategias como:

- Class Weights.
- SMOTE, aplicado exclusivamente sobre los datos de entrenamiento.
- División estratificada de los conjuntos de entrenamiento y prueba.

### Métricas de evaluación

| Métrica | Objetivo |
|---|---|
| Precision | Medir la proporción de alertas que realmente corresponden a fraude |
| Recall | Identificar la proporción de fraudes detectados |
| AUC-ROC | Evaluar la capacidad de discriminación del modelo |

**Meta del proyecto:** alcanzar un Recall superior al 70%, manteniendo un análisis adecuado de Precision y falsos positivos.

---

## 🔎 6. Explicabilidad de las Decisiones

La solución utilizará mecanismos de explicabilidad para facilitar la interpretación de las predicciones.

Se propone utilizar SHAP para identificar las variables que más contribuyen a una clasificación.

Ejemplos de factores que podrían explicar una alerta:

- Valor de la transacción fuera del patrón habitual.
- Frecuencia inusual de operaciones.
- Comportamiento transaccional atípico.
- Características asociadas a operaciones anteriores.

Las explicaciones deberán estar relacionadas con las variables efectivamente disponibles y utilizadas por el modelo.

---

## 📊 7. Dashboard de Monitoreo

El dashboard permitirá visualizar y analizar las transacciones clasificadas.

### Categorías de clasificación

| Clasificación | Descripción |
|---|---|
| 🟢 Aprobada | Transacción clasificada como de bajo riesgo |
| 🟡 Revisión manual | Transacción que requiere análisis adicional |
| 🔴 Bloqueada | Transacción clasificada para bloqueo según las reglas de decisión autorizadas |

### Indicadores propuestos

- Total de transacciones analizadas.
- Cantidad de alertas generadas.
- Transacciones clasificadas por categoría.
- Porcentaje de fraude detectado.
- Precision y Recall del modelo.
- Principales factores asociados a las alertas.

---

## 🛠️ 8. Tecnologías y Herramientas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje principal |
| Pandas | Manipulación de datos |
| NumPy | Operaciones numéricas |
| Scikit-learn | Machine Learning |
| XGBoost | Modelos de clasificación |
| Imbalanced-learn | Tratamiento del desbalance |
| SHAP | Explicabilidad |
| Streamlit | Dashboard |
| Git / GitHub | Control de versiones |
| SQLite / PostgreSQL | Persistencia de datos |

---

## 📁 9. Estructura Propuesta del Repositorio

```text
s-1226-equipamento-7/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb
│
├── src/
│   ├── data_processing.py
│   ├── feature_engineering.py
│   ├── train.py
│   ├── predict.py
│   ├── explainability.py
│   └── decision_engine.py
│
├── dashboard/
│   └── app.py
│
├── models/
│
├── reports/
│   └── technical_decisions.md
│
├── tests/
│
├── requirements.txt
└── .gitignore
```

*Esta estructura representa la organización prevista para el desarrollo, no archivos que ya estén implementados.*

---

## 🔐 10. Seguridad y Buenas Prácticas

- Utilizar datasets públicos o datos debidamente anonimizados.
- No publicar información financiera sensible.
- Proteger credenciales y variables de entorno.
- Restringir el acceso a los datos y modelos.
- Registrar las predicciones y decisiones relevantes.
- Validar periódicamente el rendimiento del modelo.
- Evitar decisiones automáticas sin controles de seguridad adecuados.

---

## 📦 11. Entregables

- Pipeline de datos.
- Modelo de detección de fraude entrenado y evaluado.
- Dashboard interactivo.
- Sistema de explicación de alertas.
- Documento de decisiones técnicas.
- Demo funcional.
- MVP documentado.

---

## 🏆 12. Criterios de Éxito

El proyecto será considerado exitoso cuando:

1. El modelo alcance Recall superior al 70%.
2. Las métricas de evaluación estén documentadas.
3. El sistema identifique patrones sospechosos.
4. Las alertas presenten explicaciones comprensibles.
5. Un analista sin conocimientos técnicos pueda interpretar el dashboard.
6. La solución demuestre eficiencia operacional.

---

## 🤝 13. Colaboración y Control de Versiones

El desarrollo se realizará de manera colaborativa mediante Git y GitHub.

Cada integrante podrá contribuir al código, documentación, pruebas y evolución del sistema de acuerdo con las responsabilidades definidas por el equipo.

Se solicita acceso de administrador para los cuatro integrantes, sujeto a las políticas de la organización.

---

## 📌 14. Estado del Proyecto

**Fase:** Desarrollo del MVP.

**Objetivo de impacto:** Eficiencia operacional.

**Área:** Ciberseguridad.

**Sector:** Fintech.

---

### Equipo S-1226 — Equipo 7
**Sistema de Detección de Fraude Transaccional**

*Tecnología, inteligencia artificial y ciberseguridad para fortalecer la confianza en las transacciones digitales.*
