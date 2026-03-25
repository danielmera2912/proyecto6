# Proyecto 6: Técnicas de IA y una Aplicación Empresarial

## Opción elegida: A (Aplicación empresarial de IA)

---

## Contenido del proyecto

### Parte común (Punto 2): Clasificación de técnicas de IA

| Archivo | Descripción |
|---------|-------------|
| [clasificacion_tecnicas_ia.drawio](https://drive.google.com/file/d/1Yy9r3zWByQP5Us3uIiPvGyKO45P-nyk0/view?usp=sharing) | **Diagrama draw.io** con la clasificación completa de técnicas de IA. Cada nodo enlaza a un ejemplo real |
| [CLASIFICACION_TECNICAS_IA.md](CLASIFICACION_TECNICAS_IA.md) | Documento de referencia con las 10 categorías, subcategorías, descripciones y enlaces a ejemplos reales |

**Categorías incluidas en el diagrama:**
1. Aprendizaje Automático (Supervisado, No supervisado, Refuerzo, Semi-supervisado)
2. Aprendizaje Profundo (CNN, RNN/LSTM, Transformers, GAN, Autoencoders)
3. Procesamiento del Lenguaje Natural (Clasificación, Traducción, Generación, NER, Chatbots)
4. Visión por Computadora (Detección objetos, Segmentación, Reconocimiento facial, OCR)
5. Sistemas Expertos (Basados en reglas, Lógica difusa)
6. Búsqueda y Optimización (Algoritmos genéticos, A*, PSO)
7. Sistemas de Recomendación (Filtrado colaborativo, Filtrado por contenido)
8. Robótica e IA Embodied (Vehículos autónomos, Robots industriales, Drones)
9. Procesamiento de Voz y Audio (ASR, TTS, Generación música)
10. Sistemas Multiagente (Inteligencia de enjambre, Agentes autónomos)

### Opción A (Punto 4): Aplicación empresarial - Sistema de Gestión Predictiva de Inventario

| Archivo | Descripción |
|---------|-------------|
| [aplicacion_empresarial.drawio](https://drive.google.com/file/d/1_Zc2isQVruNo1sVEQ8ZLAhFyrEMqKCq4/view?usp=sharing) | **Diagrama draw.io** con la arquitectura completa del sistema |
| [APLICACION_EMPRESARIAL.md](APLICACION_EMPRESARIAL.md) | Documento técnico detallado: idea, modelos, tecnologías, flujo, ejemplo y métricas |

**Funcionalidad elegida**: Sistema de gestión predictiva de inventario con generación automática de pedidos para una tienda de alimentación.

**Modelos de IA utilizados:**
- **Prophet** (Meta) → Predicción estacional de demanda
- **XGBoost** → Predicción multi-variable (clima, eventos, promociones)
- **LSTM** → Patrones temporales complejos
- **K-Means** → Segmentación de productos por comportamiento
- **Isolation Forest** → Detección de anomalías en ventas

**Stack tecnológico:** Apache Kafka, PostgreSQL, Amazon S3, Apache Airflow, AWS SageMaker, MLflow, FastAPI, Grafana, WhatsApp Business API (Twilio), Docker

---

## Cómo usar los diagramas

1. Ir a [app.diagrams.net](https://app.diagrams.net)
2. Archivo → Abrir desde → Dispositivo
3. Seleccionar el archivo `.drawio` correspondiente
4. El diagrama se abrirá con todos los nodos, enlaces y colores

Para compartir la URL pública:
1. Guardar el diagrama en Google Drive o GitHub
2. Compartir como público
3. Copiar la URL generada

---

## Referencia al trabajo previo

La idea empresarial se basa en la presentación **"Redefiniendo los procesos de una empresa"** (Presentación Redefiniendo los procesos de una empresa.pptx), que propone la transformación de una tienda de alimentación mediante IA.
