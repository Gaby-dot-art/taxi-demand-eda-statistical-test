🚕 Taxi Trips in Chicago
EDA + Hypothesis Testing (Loop → O’Hare, Rain vs. No Rain)
📌 Contexto del proyecto

Las decisiones operativas en transporte urbano no deberían basarse solo en intuición.
Factores como demanda, desempeño de proveedores y condiciones climáticas pueden tener un impacto directo en tiempos de viaje, costos y experiencia del cliente.

En este proyecto analizo datos reales de viajes en taxi en Chicago para responder dos preguntas clave desde una perspectiva de negocio y datos:

¿Cómo se comporta la demanda de viajes y el desempeño de las empresas de taxi?

¿La lluvia afecta realmente la duración de los viajes entre el centro de la ciudad (Loop) y el aeropuerto O’Hare los sábados?

🎯 Objetivo del análisis

Entender patrones de demanda y rendimiento del servicio de taxis.

Comparar empresas desde una perspectiva operativa.

Evaluar, con evidencia estadística, si el clima impacta la duración de los viajes.

Demostrar cómo los datos pueden respaldar decisiones de planificación y operación.

🧠 Enfoque analítico

El proyecto se desarrolló en dos etapas complementarias, combinando análisis descriptivo e inferencia estadística.

🔍 Etapa 1 — Análisis Exploratorio de Datos (EDA)

En esta etapa se analizó el comportamiento general del servicio:

Demanda por zonas de recogida y bajada.

Desempeño de empresas de taxi según volumen de viajes y facturación.

Identificación de patrones temporales relevantes.

Hallazgos clave

En noviembre de 2017, el barrio Loop lideró la demanda con un promedio de 10.727 viajes, consolidándose como el principal punto de movilidad.

Flash Cab destacó como la empresa con mayor posicionamiento, registrando aproximadamente USD 19.558 en viajes, frente a USD 11.442 de Taxi Affiliation Services.

El aumento de la demanda coincide con eventos estacionales relevantes como Black Friday y Thanksgiving, lo que sugiere una fuerte influencia del contexto urbano y comercial.

📊 Etapa 2 — Prueba de hipótesis (lluvia vs. no lluvia)
Pregunta de investigación

¿La lluvia afecta la duración promedio de los viajes desde Loop hasta el aeropuerto O’Hare los sábados?

Hipótesis planteadas

H₀ (Hipótesis nula):
La duración promedio del viaje en sábados lluviosos es igual a la de sábados sin lluvia.

H₁ (Hipótesis alternativa):
La duración promedio del viaje en sábados lluviosos es diferente a la de sábados sin lluvia.

Metodología

Segmentación de los datos según condiciones climáticas.

Comparación de ambos grupos mediante una prueba estadística adecuada.

Uso de un nivel de significancia estándar para validar resultados.

📌 Conclusiones principales

El análisis demuestra cómo combinar EDA con pruebas de hipótesis permite pasar de observaciones descriptivas a conclusiones respaldadas por evidencia.

Los resultados aportan información relevante para:

Planificación operativa

Gestión de tiempos y expectativas del cliente

Análisis de riesgos asociados a condiciones climáticas

Este enfoque es aplicable a escenarios reales de transporte, logística y movilidad urbana.

🛠️ Herramientas utilizadas

Python

Pandas, NumPy (manipulación y análisis de datos)

Matplotlib / Seaborn (visualización)

SciPy (pruebas estadísticas)

Jupyter Notebook

GitHub (documentación y versionado)

📂 Estructura del repositorio
├── 01_chicago_taxi_eda_hipotesis_prueba.ipynb
└── README.md

🌱 Qué demuestra este proyecto

Este análisis demuestra la capacidad de:

Trabajar con datos reales y contextos urbanos complejos.

Formular preguntas claras de negocio.

Aplicar análisis exploratorio y estadístico de forma estructurada.

Comunicar resultados de manera comprensible para audiencias no técnicas.

Utilizar datos para respaldar decisiones operativas y estratégicas.
