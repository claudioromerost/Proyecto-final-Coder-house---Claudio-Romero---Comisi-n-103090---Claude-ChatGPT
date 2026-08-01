# Matriz Comparativa de Costos y Decisión de Modelos de IA (n8n Workflow)

## 1. Matriz de Decisión: Optimización de Tareas Simples vs. Complejas

El flujo de n8n está diseñado bajo una arquitectura de enrutamiento eficiente (AI Agent Routing), delegando tareas específicas al modelo con la mejor relación costo/rendimiento según la complejidad cognitiva requerida.

| Criterio / Tarea | Tareas Simples (Clasificación y Ruteo) | Tareas Complejas (RAG y Generación) |
| :--- | :--- | :--- |
| **Modelo Asignado** | `gpt-4o-mini` (OpenAI) | `Claude Haiku` (Anthropic) |
| **Función en el Flujo** | Clasificar intención comercial (Apto/No Apto) y requerimiento de cotización. | Consultar base de datos en Notion (KB) y redactar propuestas o respuestas al cliente. |
| **Complejidad Cognitiva** | Baja. Decisiones binarias o categorización estricta. | Alta. Comprensión de contexto técnico, tono comercial y estructuración de propuestas. |
| **Estructura de Salida** | Estricta (JSON `{"Apto": "True"}`). | Flexible / Redacción natural (~300 palabras). |
| **Motivador de Decisión** | Menor costo por token de salida en tareas repetitivas y alta fiabilidad en retornos JSON estructurados. | Redacción más humana y directa para correos comerciales. Optimización de costos al ser la versión más ligera de la familia Claude. |

---

## 2. Proyección de Tráfico y Ratios de Conversión

Basado en el embudo de ventas inicial, se establecen los siguientes ratios para la proyección de costos:
*   **Total de correos entrantes procesados (Clasificador):** 100%
*   **Tasa de correos que requieren Respuesta de Base de Conocimiento (Agente 1):** 15% (6 de cada 40)
*   **Tasa de correos que requieren Propuesta de Negocios (Agente 2):** 2.5% (1 de cada 40)

**Consumo promedio de tokens por ejecución:**
*   **Clasificador (`gpt-4o-mini`):** ~300 tokens (Input) / ~30 tokens (Output).
*   **Generador (`Claude Haiku`):** ~1,500 tokens (Input con contexto Notion) / ~400 tokens (Output).

---

## 3. Matriz de Proyección de Costos Mensuales (USD)

La siguiente tabla proyecta el costo operativo de la IA en tres escenarios de volumen mensual, utilizando las tarifas estándar de las APIs (gpt-4o-mini: $0.150 Input / $0.600 Output por 1M tokens | Claude 3 Haiku: $0.25 Input / $1.25 Output por 1M tokens).

| Volumen Mensual (Correos Recibidos) | Costo Fase 1: Clasificación (gpt-4o-mini) | Costo Fase 2: Respuestas KB (Claude Haiku) | Costo Fase 3: Cotizaciones (Claude Haiku) | **Costo Total Mensual Estimado** |
| :--- | :--- | :--- | :--- | :--- |
| **1,000 correos** | $0.06 | $0.13 | $0.02 | **$0.21 USD** |
| **5,000 correos** | $0.32 | $0.66 | $0.11 | **$1.09 USD** |
| **10,000 correos** | $0.63 | $1.31 | $0.22 | **$2.16 USD** |

---

## 4. Análisis de Ahorro Estimado (Optimización de Arquitectura)

El diseño de usar **modelos mixtos** (gpt-4o-mini + Claude Haiku) en lugar de un modelo único "pesado" o estándar, representa un ahorro drástico a escala. 

A continuación se presenta la comparativa de ahorro asumiendo un volumen de **10,000 correos mensuales**:

**Escenario A: Arquitectura Optimizada Actual (Mixta)**
*   Clasificación (gpt-4o-mini) + Generación (Claude Haiku) = **$2.16 USD / mes**

**Escenario B: Uso Exclusivo de un Modelo Premium (ej. GPT-4o estándar)**
*   *Costo de GPT-4o: $2.50 Input / $10.00 Output (por 1M tokens).*
*   Clasificación de 10,000 correos: ~$10.50 USD.
*   Generación de 1,750 respuestas/cotizaciones: ~$13.56 USD.
*   Total mensual: **~$24.06 USD / mes**

**Escenario C: Uso Exclusivo de Claude Haiku para todo el flujo**
*   Clasificación (al ser más costoso que gpt-4o-mini): ~$1.13 USD.
*   Generación: ~$1.53 USD.
*   Total mensual: **~$2.66 USD / mes**

### 💡 Conclusión de Ahorro:
1. **Frente a modelos Premium:** La arquitectura actual genera un **ahorro de más del 90% (~$21.90 USD ahorrados por cada 10,000 correos)**, obteniendo resultados de igual o mejor calidad para este caso de uso específico.
2. **Frente a usar solo Claude Haiku:** Delegar la clasificación a `gpt-4o-mini` reduce los costos de enrutamiento inicial casi a la mitad (ahorro del **~20% del costo total** de la operación mensual).