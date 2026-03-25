# Opción A: Aplicación Empresarial de IA
## Sistema de Gestión Predictiva de Inventario para Tienda de Alimentación

---

## 1. Idea seleccionada

De las funcionalidades propuestas en la presentación "Redefiniendo los procesos de una empresa", se ha elegido:

> **Sistema de gestión predictiva de inventario con generación automática de pedidos**, que utiliza modelos predictivos para anticipar la demanda por producto, temporada y tendencias del mercado, reduciendo roturas de stock y excesos de mercancía.

### ¿Por qué esta idea?

| Aspecto | Justificación |
|---------|---------------|
| **Necesidad real** | Las tiendas de alimentación pierden entre un 2-5% de ingresos por falta de stock y un 3-5% adicional por desperdicio de productos caducados |
| **Impacto medible** | Reducción directa de costes operativos y mejora de satisfacción del cliente |
| **Viabilidad técnica** | Existen modelos y tecnologías maduras que pueden implementarse de forma incremental |
| **Diferenciación** | Combina múltiples fuentes de datos (ventas, clima, eventos locales, redes sociales) para predicciones más precisas |

---

## 2. Arquitectura del Sistema

### 2.1 Diagrama general de flujo

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    SISTEMA DE GESTIÓN PREDICTIVA DE INVENTARIO                   │
│                         Tienda de Alimentación con IA                            │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌──────────────┐   ┌───────────────────────────────┐   ┌──────────────┐
    │   TPV/POS    │   │        Datos externos         │   │   ERP/SAP    │
    │  (Ventas)    │   │ (Clima, eventos, calendarios) │   │  (Contab.)   │
    └──────┬───────┘   └───────────────┬───────────────┘   └──────┬───────┘
           │                           │                           │
           ▼                           ▼                           ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                     CAPA DE INGESTA DE DATOS                            │
    │            Apache Kafka / AWS Kinesis (streaming en tiempo real)         │
    └───────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                     CAPA DE ALMACENAMIENTO                              │
    │    PostgreSQL (transaccional) + Amazon S3 (data lake histórico)          │
    └───────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                     CAPA DE PROCESAMIENTO Y ML                          │
    │                                                                         │
    │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  │
    │  │  Prophet     │  │  XGBoost    │  │  LSTM        │  │ K-Means      │  │
    │  │ (Tendencia   │  │ (Demanda    │  │ (Secuencias  │  │ (Segmentac.  │  │
    │  │  estacional) │  │  multi-var) │  │  temporales) │  │  productos)  │  │
    │  └─────────────┘  └─────────────┘  └─────────────┘  └──────────────┘  │
    │                                                                         │
    │              Orquestación: Apache Airflow / Prefect                      │
    │              Entrenamiento: AWS SageMaker / Google Vertex AI             │
    │              Registro de modelos: MLflow                                 │
    └───────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                     CAPA DE DECISIÓN AUTOMÁTICA                         │
    │                                                                         │
    │  ┌────────────────────┐    ┌────────────────────┐                      │
    │  │ Motor de reglas     │    │ Generación auto.   │                      │
    │  │ (umbrales stock,    │───▶│ de pedidos a       │                      │
    │  │  márgenes, caducid.)│    │ proveedores        │                      │
    │  └────────────────────┘    └────────────────────┘                      │
    └───────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                     CAPA DE PRESENTACIÓN                                │
    │                                                                         │
    │  ┌──────────────┐   ┌──────────────┐   ┌───────────────┐              │
    │  │  Dashboard   │   │  Alertas     │   │  API REST     │              │
    │  │  Grafana     │   │  WhatsApp    │   │  FastAPI       │              │
    │  │  (Gerente)   │   │  (Gerente)   │   │  (Integración)│              │
    │  └──────────────┘   └──────────────┘   └───────────────┘              │
    └─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tecnologías y Modelos Concretos

### 3.1 Modelos de IA utilizados

| Modelo | Propósito | Justificación |
|--------|-----------|---------------|
| **Prophet (Meta)** | Predicción de demanda estacional | Excelente para series temporales con estacionalidad múltiple (semanal, mensual, festivos). Maneja automáticamente días especiales y cambios de tendencia. Ideal para productos estacionales. |
| **XGBoost** | Predicción de demanda multi-variable | Modelo de gradient boosting que integra múltiples variables (precio, clima, promociones, día de la semana, eventos locales). Alta precisión y velocidad de inferencia. |
| **LSTM (Long Short-Term Memory)** | Predicción de secuencias complejas | Red neuronal recurrente para patrones de venta complejos donde las dependencias de largo plazo son importantes (ej: tendencias de meses o campañas). Se usa como modelo complementario. |
| **K-Means Clustering** | Segmentación de productos | Agrupa productos por patrones de venta similares (alta rotación, estacionales, nicho) para aplicar estrategias de stock diferenciadas a cada grupo. |
| **Isolation Forest** | Detección de anomalías | Detecta ventas anómalas (picos inesperados, desabastecimiento repentino) para ajustar las predicciones y generar alertas tempranas. |

### 3.2 Stack tecnológico completo

| Capa | Tecnología | Función |
|------|-----------|---------|
| **Ingesta de datos** | Apache Kafka | Streaming de datos de ventas en tiempo real desde TPV |
| **Base de datos** | PostgreSQL 16 | Almacenamiento transaccional de ventas, inventario y pedidos |
| **Data Lake** | Amazon S3 | Almacenamiento de datos históricos para entrenamiento de modelos |
| **Procesamiento batch** | Apache Spark / PySpark | ETL de datos históricos y feature engineering |
| **Orquestación ML** | Apache Airflow | Programación y ejecución de pipelines de reentrenamiento |
| **Entrenamiento** | AWS SageMaker | Entrenamiento de modelos en la nube con escalado automático |
| **Registro de modelos** | MLflow | Versionado, tracking de experimentos y deployment de modelos |
| **Serving** | FastAPI + Docker | API REST para servir predicciones en tiempo real |
| **Dashboard** | Grafana | Visualización de KPIs, niveles de stock y predicciones |
| **Alertas** | WhatsApp Business API + Twilio | Notificaciones automáticas al gerente |
| **Infraestructura** | AWS (EC2, ECS, S3, RDS) | Infraestructura cloud escalable |
| **Contenedores** | Docker + Docker Compose | Empaquetado y despliegue de microservicios |
| **CI/CD** | GitHub Actions | Automatización de tests y despliegue |

---

## 4. Flujo detallado del sistema

### Fase 1: Recopilación de datos
```
TPV (punto de venta) ──► Kafka ──► PostgreSQL
                                        │
API clima (OpenWeatherMap) ──► Airflow ──┤
                                        │
Calendario eventos locales ──► Manual ───┘
```

**Datos recopilados por producto:**
- Ventas diarias históricas (mínimo 2 años)
- Precio de venta y coste
- Fecha de caducidad del lote
- Día de la semana, mes, festivo
- Condiciones meteorológicas (API OpenWeatherMap)
- Eventos locales (ferias, fiestas del pueblo, partidos)
- Promociones activas

### Fase 2: Feature Engineering (Airflow + PySpark)
```python
# Ejemplo de features generadas:
features = {
    "ventas_media_7d": media_movil(ventas, 7),
    "ventas_media_30d": media_movil(ventas, 30),
    "tendencia_semanal": calcular_tendencia(ventas, 'semanal'),
    "es_festivo": es_festivo(fecha),
    "temperatura_max": temperatura_max_prevista(fecha),
    "dias_hasta_caducidad": caducidad - fecha_actual,
    "precio_relativo": precio / precio_medio_categoria,
    "hay_promocion": tiene_promocion_activa(producto, fecha),
    "dia_semana_encoded": one_hot(dia_semana),
    "mes_encoded": one_hot(mes),
}
```

### Fase 3: Entrenamiento de modelos (SageMaker + MLflow)

**Modelo ensemble (combinación):**
1. **Prophet** genera predicción base con estacionalidad
2. **XGBoost** ajusta con variables externas (clima, promociones)
3. **LSTM** captura patrones no lineales a largo plazo
4. **Ponderación final** mediante stacking (meta-learner)

```
Prophet ──────┐
              │
XGBoost ──────┼──► Meta-Learner (Ridge) ──► Predicción final
              │
LSTM ─────────┘
```

**Métricas de evaluación:**
- MAE (Mean Absolute Error): error medio por producto
- MAPE (Mean Absolute Percentage Error): < 15% objetivo
- Cobertura de stock: > 95% objetivo
- Tasa de desperdicio: < 3% objetivo

### Fase 4: Generación automática de pedidos

```
Predicción demanda (7 días) ──► Motor de reglas ──► Pedido sugerido
                                     │
                                     ├─ Stock actual
                                     ├─ Stock de seguridad (calculado por K-Means cluster)
                                     ├─ Lead time del proveedor
                                     ├─ Mínimo de pedido del proveedor
                                     ├─ Fecha caducidad lote actual
                                     └─ Descuentos por volumen
                                     
Pedido sugerido ──► Aprobación gerente (WhatsApp) ──► Envío a proveedor
                    o aprobación automática si < umbral
```

### Fase 5: Monitorización y retroalimentación

```
Dashboard Grafana:
├── Stock actual vs. predicho por producto
├── Alertas de rotura de stock inminente (< 2 días)
├── Productos con exceso de stock (> 15 días)
├── Productos próximos a caducar (< 3 días)
├── Precisión del modelo (MAPE semanal)
├── Ahorro estimado vs. gestión manual
└── Top productos con mayor desviación predicción/real

MLflow:
├── Tracking de métricas por modelo
├── Comparativa de versiones
├── Triggers de reentrenamiento automático
└── A/B testing de modelos nuevos
```

---

## 5. Ejemplo concreto de funcionamiento

### Escenario: Predicción de demanda de helados en junio

```
DATOS DE ENTRADA:
- Producto: Helado de vainilla 500ml
- Cluster K-Means: "Producto estacional verano" (alta varianza)
- Stock actual: 45 unidades
- Ventas últimas 4 semanas: 12, 18, 25, 32 (tendencia creciente)
- Temperatura prevista próxima semana: 32-36°C (ola de calor)
- Evento local: Feria del pueblo (viernes-domingo)
- Lead time proveedor: 2 días
- Promoción activa: No

MODELO PROPHET:
  → Predicción base: 42 unidades/semana (estacionalidad verano)

MODELO XGBOOST (ajuste por variables externas):
  → +15 unidades por ola de calor
  → +8 unidades por feria local
  → Predicción ajustada: 65 unidades/semana

MODELO LSTM (patrón no lineal):
  → Confirma tendencia acelerada: 61 unidades/semana

META-LEARNER (ensemble final):
  → Predicción final: 63 unidades/semana
  → Intervalo confianza 90%: [52, 74]

MOTOR DE REGLAS:
  → Stock necesario (con margen seguridad): 74 unidades
  → Stock actual: 45 unidades
  → Pedido necesario: 29 unidades (redondeado a 30 por mínimo proveedor)
  → Fecha pedido: HOY (lead time 2 días)

RESULTADO → Pedido automático: 30 uds. helado vainilla 500ml
            Notificación WhatsApp al gerente para aprobación
```

---

## 6. Beneficios esperados

| Métrica | Sin IA | Con IA | Mejora |
|---------|--------|--------|--------|
| Roturas de stock | 8-12% productos/semana | 2-3% productos/semana | -75% |
| Desperdicio por caducidad | 5-7% del inventario | 1.5-2.5% del inventario | -65% |
| Tiempo gestión pedidos | 10-15 h/semana (gerente) | 1-2 h/semana (revisión) | -85% |
| Margen de beneficio | Base | +3-5 puntos porcentuales | Significativo |
| Satisfacción cliente | Quejas por falta de stock | Stock disponible > 95% | Alta |

---

## 7. Plan de implementación (proyecto piloto)

| Fase | Duración | Acciones |
|------|----------|----------|
| **1. Análisis** | 2 semanas | Auditoría de datos existentes, selección de 50 productos piloto |
| **2. Infraestructura** | 2 semanas | Configuración Kafka, PostgreSQL, SageMaker, MLflow |
| **3. Desarrollo modelos** | 4 semanas | Entrenamiento Prophet + XGBoost con datos históricos |
| **4. Integración** | 2 semanas | API FastAPI, conexión con TPV y dashboard Grafana |
| **5. Prueba piloto** | 4 semanas | Funcionamiento en paralelo con gestión manual |
| **6. Evaluación** | 1 semana | Comparativa métricas IA vs. manual, ajustes |
| **7. Despliegue completo** | 2 semanas | Extensión a todos los productos y automatización |

**Total: ~17 semanas (4 meses aproximadamente)**

---

## 8. Consideraciones éticas y de privacidad

- **No se recopilan datos personales** de clientes (solo datos agregados de ventas)
- **Transparencia**: el gerente siempre puede ver por qué se sugiere un pedido (modelo explicable con SHAP values en XGBoost)
- **Control humano**: el gerente puede aprobar, modificar o rechazar cualquier pedido automático
- **Sesgo**: se monitoriza que el modelo no favorezca sistemáticamente unos proveedores sobre otros
- **Fallback**: si el modelo falla, se activa un sistema de stock de seguridad manual basado en medias históricas
