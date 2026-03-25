# Clasificación de Técnicas Básicas de Inteligencia Artificial

Este documento sirve como referencia para construir el diagrama en draw.io (Punto 2 de la parte común).
Cada técnica incluye un enlace a un ejemplo real de aplicación.

---

## Estructura de la clasificación

```
Inteligencia Artificial
├── 1. Aprendizaje Automático (Machine Learning)
│   ├── 1.1 Aprendizaje Supervisado
│   │   ├── Clasificación
│   │   └── Regresión
│   ├── 1.2 Aprendizaje No Supervisado
│   │   ├── Clustering
│   │   └── Reducción de dimensionalidad
│   ├── 1.3 Aprendizaje por Refuerzo
│   └── 1.4 Aprendizaje Semi-supervisado
├── 2. Aprendizaje Profundo (Deep Learning)
│   ├── 2.1 Redes Neuronales Convolucionales (CNN)
│   ├── 2.2 Redes Neuronales Recurrentes (RNN/LSTM)
│   ├── 2.3 Transformers
│   ├── 2.4 Redes Generativas Adversarias (GAN)
│   └── 2.5 Autoencoders
├── 3. Procesamiento del Lenguaje Natural (NLP)
│   ├── 3.1 Clasificación de texto
│   ├── 3.2 Traducción automática
│   ├── 3.3 Generación de texto
│   ├── 3.4 Reconocimiento de entidades (NER)
│   └── 3.5 Chatbots y asistentes conversacionales
├── 4. Visión por Computadora
│   ├── 4.1 Detección de objetos
│   ├── 4.2 Segmentación de imágenes
│   ├── 4.3 Reconocimiento facial
│   └── 4.4 OCR (Reconocimiento óptico de caracteres)
├── 5. Sistemas Expertos y Basados en Reglas
│   ├── 5.1 Sistemas basados en reglas
│   └── 5.2 Lógica difusa (Fuzzy Logic)
├── 6. Búsqueda y Optimización
│   ├── 6.1 Algoritmos genéticos
│   ├── 6.2 Búsqueda heurística (A*)
│   └── 6.3 Optimización por enjambre (PSO)
├── 7. Sistemas de Recomendación
│   ├── 7.1 Filtrado colaborativo
│   └── 7.2 Filtrado basado en contenido
├── 8. Robótica e IA Embodied
│   ├── 8.1 Vehículos autónomos
│   ├── 8.2 Robots industriales
│   └── 8.3 Drones inteligentes
├── 9. Procesamiento de Voz y Audio
│   ├── 9.1 Reconocimiento de voz (ASR)
│   ├── 9.2 Síntesis de voz (TTS)
│   └── 9.3 Generación de música
└── 10. Sistemas Multiagente
    ├── 10.1 Inteligencia de enjambre
    └── 10.2 Agentes autónomos
```

---

## 1. Aprendizaje Automático (Machine Learning)

### 1.1 Aprendizaje Supervisado

#### Clasificación
- **Descripción**: Predecir una categoría o etiqueta para cada entrada basándose en datos de entrenamiento etiquetados.
- **Ejemplo real**: [Detección de spam en Gmail](https://blog.google/products/gmail/gmail-security-spam-ai/) — Google utiliza modelos de clasificación para filtrar el 99.9% del spam.

#### Regresión
- **Descripción**: Predecir un valor numérico continuo a partir de variables de entrada.
- **Ejemplo real**: [Predicción de precios de viviendas en Zillow (Zestimate)](https://www.zillow.com/z/zestimate/) — Zillow estima el precio de millones de viviendas usando modelos de regresión.

### 1.2 Aprendizaje No Supervisado

#### Clustering
- **Descripción**: Agrupar datos en categorías sin etiquetas predefinidas, descubriendo patrones ocultos.
- **Ejemplo real**: [Segmentación de clientes en Spotify](https://engineering.atspotify.com/2021/02/spotifys-discover-weekly-how-machine-learning-finds-your-new-music/) — Spotify agrupa usuarios por patrones de escucha para crear listas personalizadas.

#### Reducción de dimensionalidad
- **Descripción**: Reducir el número de variables de un dataset manteniendo la información más relevante.
- **Ejemplo real**: [Análisis genómico con PCA](https://www.nature.com/articles/s41588-019-0379-x) — Se usa PCA para visualizar y analizar datos genéticos complejos en estudios de población.

### 1.3 Aprendizaje por Refuerzo
- **Descripción**: Un agente aprende a tomar decisiones secuenciales recibiendo recompensas o penalizaciones.
- **Ejemplo real**: [AlphaGo de DeepMind](https://deepmind.google/technologies/alphago/) — AlphaGo aprendió a jugar Go a nivel sobrehumano mediante aprendizaje por refuerzo.

### 1.4 Aprendizaje Semi-supervisado
- **Descripción**: Combina una pequeña cantidad de datos etiquetados con una gran cantidad de datos no etiquetados.
- **Ejemplo real**: [Google Photos - reconocimiento de caras](https://ai.googleblog.com/2018/05/automatic-photography-with-google-clips.html) — Google utiliza aprendizaje semi-supervisado para identificar caras con pocos ejemplos etiquetados.

---

## 2. Aprendizaje Profundo (Deep Learning)

### 2.1 Redes Neuronales Convolucionales (CNN)
- **Descripción**: Redes especializadas en procesamiento de imágenes, detectando patrones espaciales.
- **Ejemplo real**: [Tesla Autopilot](https://www.tesla.com/autopilot) — Tesla usa CNNs para procesar las imágenes de las cámaras del vehículo y detectar objetos en la carretera.

### 2.2 Redes Neuronales Recurrentes (RNN/LSTM)
- **Descripción**: Redes que procesan secuencias de datos, manteniendo memoria de entradas anteriores.
- **Ejemplo real**: [Predicción de texto en teclados móviles (SwiftKey)](https://blogs.microsoft.com/ai/microsoft-swiftkey/) — SwiftKey usa RNNs para predecir la siguiente palabra que el usuario va a escribir.

### 2.3 Transformers
- **Descripción**: Arquitectura basada en mecanismos de atención que procesa datos en paralelo, dominante en NLP y cada vez más en visión.
- **Ejemplo real**: [ChatGPT de OpenAI](https://openai.com/chatgpt) — Basado en la arquitectura Transformer (GPT-4), capaz de mantener conversaciones complejas y generar texto coherente.

### 2.4 Redes Generativas Adversarias (GAN)
- **Descripción**: Dos redes (generador y discriminador) compiten entre sí para generar datos sintéticos realistas.
- **Ejemplo real**: [NVIDIA StyleGAN - generación de rostros](https://github.com/NVlabs/stylegan3) — NVIDIA creó StyleGAN, que genera rostros humanos fotorrealistas que no existen ([thispersondoesnotexist.com](https://thispersondoesnotexist.com)).

### 2.5 Autoencoders
- **Descripción**: Redes que comprimen datos a una representación latente y luego los reconstruyen, útiles para detección de anomalías.
- **Ejemplo real**: [Detección de fraude en PayPal](https://medium.com/paypal-tech/fraud-detection-at-paypal-with-machine-learning-1ca51fd74eae) — PayPal usa autoencoders para detectar transacciones anómalas comparando patrones normales con transacciones sospechosas.

---

## 3. Procesamiento del Lenguaje Natural (NLP)

### 3.1 Clasificación de texto
- **Descripción**: Asignar categorías o sentimientos a un texto automáticamente.
- **Ejemplo real**: [Análisis de sentimiento en Hootsuite](https://www.hootsuite.com/platform/listening) — Hootsuite clasifica menciones en redes sociales como positivas, negativas o neutras.

### 3.2 Traducción automática
- **Descripción**: Traducir texto de un idioma a otro de forma automática.
- **Ejemplo real**: [DeepL Translator](https://www.deepl.com/translator) — DeepL ofrece traducciones de alta calidad utilizando redes neuronales avanzadas.

### 3.3 Generación de texto
- **Descripción**: Crear texto nuevo y coherente a partir de una instrucción o contexto.
- **Ejemplo real**: [GitHub Copilot](https://github.com/features/copilot) — Genera código fuente a partir de comentarios y contexto usando modelos de lenguaje.

### 3.4 Reconocimiento de Entidades (NER)
- **Descripción**: Identificar y clasificar entidades (personas, lugares, fechas, organizaciones) dentro de un texto.
- **Ejemplo real**: [Amazon Comprehend](https://aws.amazon.com/comprehend/) — Servicio de AWS que extrae entidades, sentimientos y temas clave de documentos.

### 3.5 Chatbots y Asistentes Conversacionales
- **Descripción**: Sistemas que mantienen conversaciones con usuarios, entendiendo intenciones y generando respuestas.
- **Ejemplo real**: [Asistente virtual de Banco Santander](https://www.santander.com/en/stories/santander-strengthens-commitment-to-ai) — El Santander usa un chatbot IA para atender consultas bancarias de clientes 24/7.

---

## 4. Visión por Computadora

### 4.1 Detección de objetos
- **Descripción**: Identificar y localizar objetos dentro de una imagen o vídeo.
- **Ejemplo real**: [Amazon Go (tiendas sin cajeros)](https://www.aboutamazon.com/news/retail/amazon-go-grocery-background) — Amazon Go usa detección de objetos con cámaras para saber qué productos coge cada cliente.

### 4.2 Segmentación de imágenes
- **Descripción**: Asignar una categoría a cada píxel de una imagen para diferenciar regiones.
- **Ejemplo real**: [Diagnóstico médico con IA de Google Health](https://health.google/health-research/imaging-and-diagnostics/) — Google Health segmenta imágenes de retina para detectar retinopatía diabética.

### 4.3 Reconocimiento facial
- **Descripción**: Identificar o verificar la identidad de una persona a partir de su rostro.
- **Ejemplo real**: [Face ID de Apple](https://support.apple.com/es-es/102381) — Apple usa un sistema de reconocimiento facial 3D para desbloquear el iPhone.

### 4.4 OCR (Reconocimiento óptico de caracteres)
- **Descripción**: Convertir texto en imágenes o documentos escaneados en texto digital editable.
- **Ejemplo real**: [Google Lens](https://lens.google/) — Google Lens permite apuntar con la cámara a un texto y convertirlo en texto digital, traducirlo o buscarlo.

---

## 5. Sistemas Expertos y Basados en Reglas

### 5.1 Sistemas basados en reglas
- **Descripción**: Sistemas que toman decisiones siguiendo un conjunto predefinido de reglas lógicas (si-entonces).
- **Ejemplo real**: [MYCIN - diagnóstico médico](https://en.wikipedia.org/wiki/Mycin) — Uno de los primeros sistemas expertos, diseñado para diagnosticar infecciones bacterianas y recomendar antibióticos.

### 5.2 Lógica difusa (Fuzzy Logic)
- **Descripción**: Permite manejar conceptos imprecisos (como "mucho" o "poco") con grados de verdad entre 0 y 1.
- **Ejemplo real**: [Control de frenado ABS en automóviles](https://www.sciencedirect.com/topics/engineering/fuzzy-logic-controller) — Los sistemas ABS utilizan lógica difusa para ajustar la presión de frenado de forma suave y segura.

---

## 6. Búsqueda y Optimización

### 6.1 Algoritmos genéticos
- **Descripción**: Algoritmos inspirados en la evolución natural que generan soluciones candidatas y las mejoran mediante selección, cruce y mutación.
- **Ejemplo real**: [Diseño de antenas de la NASA (ST5)](https://ti.arc.nasa.gov/tech/asr/computational-sciences/intelligent-systems/automated-antenna-design/) — La NASA usó algoritmos genéticos para diseñar antenas espaciales de forma óptima para la misión ST5.

### 6.2 Búsqueda heurística (A*)
- **Descripción**: Algoritmo de búsqueda de caminos que encuentra la ruta más corta usando una función heurística.
- **Ejemplo real**: [Navegación GPS en Google Maps](https://cloud.google.com/blog/products/maps-platform/how-google-maps-uses-machine-learning) — Google Maps utiliza variantes de A* para calcular rutas óptimas en tiempo real.

### 6.3 Optimización por enjambre de partículas (PSO)
- **Descripción**: Algoritmo inspirado en el comportamiento de bandadas de aves que busca soluciones óptimas.
- **Ejemplo real**: [Optimización de redes eléctricas](https://ieeexplore.ieee.org/document/8274950) — Se usa PSO para optimizar la distribución de energía en redes eléctricas inteligentes.

---

## 7. Sistemas de Recomendación

### 7.1 Filtrado colaborativo
- **Descripción**: Recomienda ítems basándose en las preferencias de usuarios similares.
- **Ejemplo real**: [Sistema de recomendación de Netflix](https://research.netflix.com/research-area/recommendations) — Netflix recomienda películas y series basándose en lo que usuarios con gustos similares han visto.

### 7.2 Filtrado basado en contenido
- **Descripción**: Recomienda ítems similares a los que el usuario ya ha consumido, basándose en características del contenido.
- **Ejemplo real**: [Discover Weekly de Spotify](https://engineering.atspotify.com/2022/03/how-spotify-discover-weekly-drives-music-discovery/) — Spotify analiza las características de la música que escuchas para sugerirte canciones similares.

---

## 8. Robótica e IA Embodied

### 8.1 Vehículos autónomos
- **Descripción**: Vehículos que se conducen solos combinando visión, sensores y toma de decisiones con IA.
- **Ejemplo real**: [Waymo (Google)](https://waymo.com/) — Waymo opera un servicio de taxis autónomos en varias ciudades de EE.UU.

### 8.2 Robots industriales
- **Descripción**: Robots que realizan tareas de fabricación, ensamblaje o manipulación de forma autónoma.
- **Ejemplo real**: [Robots de Boston Dynamics (Spot y Atlas)](https://bostondynamics.com/) — Spot se usa en inspección industrial, construcción y seguridad.

### 8.3 Drones inteligentes
- **Descripción**: Drones que utilizan IA para navegación autónoma, reconocimiento y toma de decisiones.
- **Ejemplo real**: [Amazon Prime Air](https://www.aboutamazon.com/news/transportation/amazon-prime-air) — Amazon desarrolla drones autónomos para entrega de paquetes a domicilio.

---

## 9. Procesamiento de Voz y Audio

### 9.1 Reconocimiento de voz (ASR)
- **Descripción**: Convertir audio hablado en texto escrito.
- **Ejemplo real**: [Amazon Alexa](https://developer.amazon.com/en-US/alexa) — Alexa convierte comandos de voz en texto para ejecutar acciones en el hogar.

### 9.2 Síntesis de voz (TTS)
- **Descripción**: Generar voz humana artificial a partir de texto.
- **Ejemplo real**: [ElevenLabs](https://elevenlabs.io/) — Plataforma que genera voces sintéticas ultrarrealistas en múltiples idiomas a partir de texto.

### 9.3 Generación de música
- **Descripción**: Crear composiciones musicales originales mediante IA.
- **Ejemplo real**: [Suno AI](https://www.suno.ai/) — Genera canciones completas con letra, melodía y voz a partir de una descripción textual.

---

## 10. Sistemas Multiagente

### 10.1 Inteligencia de enjambre
- **Descripción**: Múltiples agentes simples cooperan sin control centralizado para resolver problemas complejos.
- **Ejemplo real**: [Coordinación de drones de Intel en espectáculos](https://www.intel.com/content/www/us/en/technology-innovation/aerial-technology-light-show.html) — Intel coordina cientos de drones en espectáculos de luces usando inteligencia de enjambre.

### 10.2 Agentes autónomos
- **Descripción**: Sistemas de IA que pueden planificar, ejecutar tareas y tomar decisiones de forma independiente.
- **Ejemplo real**: [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — Framework de agentes autónomos que descompone tareas complejas en subtareas y las ejecuta usando LLMs.

---

## Resumen para el diagrama draw.io

| # | Categoría | Subcategoría | Ejemplo Real |
|---|-----------|-------------|--------------|
| 1.1a | ML Supervisado | Clasificación | Gmail - Detección de spam |
| 1.1b | ML Supervisado | Regresión | Zillow - Predicción de precios |
| 1.2a | ML No Supervisado | Clustering | Spotify - Segmentación de usuarios |
| 1.2b | ML No Supervisado | Reducción dim. | PCA en genómica |
| 1.3 | ML | Refuerzo | DeepMind - AlphaGo |
| 1.4 | ML | Semi-supervisado | Google Photos - Reconocimiento facial |
| 2.1 | Deep Learning | CNN | Tesla Autopilot |
| 2.2 | Deep Learning | RNN/LSTM | SwiftKey - Predicción de texto |
| 2.3 | Deep Learning | Transformers | ChatGPT (OpenAI) |
| 2.4 | Deep Learning | GAN | NVIDIA StyleGAN |
| 2.5 | Deep Learning | Autoencoders | PayPal - Detección de fraude |
| 3.1 | NLP | Clasificación texto | Hootsuite - Análisis sentimiento |
| 3.2 | NLP | Traducción | DeepL Translator |
| 3.3 | NLP | Generación texto | GitHub Copilot |
| 3.4 | NLP | NER | Amazon Comprehend |
| 3.5 | NLP | Chatbots | Banco Santander - Asistente virtual |
| 4.1 | Visión | Detección objetos | Amazon Go |
| 4.2 | Visión | Segmentación | Google Health - Retina |
| 4.3 | Visión | Reconocimiento facial | Apple Face ID |
| 4.4 | Visión | OCR | Google Lens |
| 5.1 | Sist. Expertos | Basado en reglas | MYCIN |
| 5.2 | Sist. Expertos | Lógica difusa | ABS en automóviles |
| 6.1 | Optimización | Algoritmos genéticos | NASA - Diseño de antenas |
| 6.2 | Optimización | Búsqueda A* | Google Maps |
| 6.3 | Optimización | PSO | Redes eléctricas inteligentes |
| 7.1 | Recomendación | Filtrado colaborativo | Netflix |
| 7.2 | Recomendación | Filtrado contenido | Spotify Discover Weekly |
| 8.1 | Robótica | Vehículos autónomos | Waymo |
| 8.2 | Robótica | Robots industriales | Boston Dynamics |
| 8.3 | Robótica | Drones | Amazon Prime Air |
| 9.1 | Voz/Audio | Reconocimiento voz | Amazon Alexa |
| 9.2 | Voz/Audio | Síntesis de voz | ElevenLabs |
| 9.3 | Voz/Audio | Generación música | Suno AI |
| 10.1 | Multiagente | Intel. de enjambre | Intel - Drones espectáculo |
| 10.2 | Multiagente | Agentes autónomos | AutoGPT |
