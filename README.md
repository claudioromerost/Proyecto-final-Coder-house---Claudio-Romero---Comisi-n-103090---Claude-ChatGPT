# Ecosistema de Automatización IA para Postventa con HubSpot y n8n

## Descripción
Este ecosistema de automatización No-code / Low-code, construido en **n8n**, gestiona el ciclo completo de atención a prospectos (inbound leads) desde su primer contacto por correo electrónico. Está diseñado para optimizar el proceso de preventa y atención al cliente. Utiliza agentes de Inteligencia Artificial bajo una arquitectura de enrutamiento eficiente (AI Agent Routing) para clasificar la intención comercial, interactuar de manera autónoma respondiendo preguntas mediante la consulta a una base de conocimientos (RAG), y generar propuestas de negocios estructuradas con un sistema integrado de aprobación humana (*human-in-the-loop*).

## Caso de uso
Ideal para agencias o consultoras (especialmente en servicios de RevOps y CRM como HubSpot, Klaviyo o automatizaciones con n8n) que buscan escalar su proceso de preventa. Resuelve el cuello de botella en la calificación de leads, filtrando automáticamente el spam o correos sin interés comercial, ahorrando tiempo en la atención inicial, y nutriendo al prospecto automáticamente hasta que solicita explícitamente una cotización, momento en el cual la IA genera un presupuesto formal listo para revisión.

## Flujo (alto nivel)
1. **Disparador:** Entrada de un nuevo correo electrónico vía nodo de Gmail (`Trigger de emails de prospección`).
2. **Transformaciones y Clasificación Inicial (Decisión 1):** Un Agente IA clasificador (OpenAI `gpt-4o-mini`) evalúa si es un prospecto válido o spam/venta externa.
   - *Camino A (No apto):* Guarda el registro en una hoja de cálculo de Google Sheets para auditoría y termina el flujo para ese usuario.
   - *Camino B (Apto):* Registra el lead en el panel de control de Notion (`Status: Pendiente`) y avanza a la siguiente etapa.
3. **Decisiones (Filter/Switch) y Análisis de Conversación (Decisión 2):** Un segundo evaluador IA (OpenAI `gpt-4o-mini`) determina si el prospecto pide una cotización ("Quote") o solo hace preguntas.
   - *Bucle de Ventas (Loop de Preguntas):* Si no pide cotización, el "Agente de ventas IA" (Anthropic `Claude Haiku`) consulta la Base de Conocimientos en Notion, envía una respuesta por Gmail (usando el nodo `Send and Wait`), y queda en espera de la siguiente interacción del cliente para volver a evaluar.
   - *Generación de Quote:* Si el prospecto solicita presupuesto, el estatus en Notion cambia a "Procesado por IA" y el "Creador de propuesta de negocios" (Anthropic `Claude Haiku`) redacta el documento estructurado utilizando la base de datos de Notion y convierte el formato Markdown a HTML.
4. **Acciones finales (Aprobación Humana y Notificación):** Se envía un correo interno para que un humano apruebe o rechace la propuesta (*Aprobación Humana*). 
   - Una vez aprobado (mediante un switch), se actualiza el status en Notion a "Aprobado por humano".
   - Se envía la cotización formal al cliente final vía Gmail.
   - Se notifica del éxito en un canal público de Slack (`#maxima-prioridad`) con el texto de la propuesta enviada.

## Documentación de seguridad y resiliencia: minimización de datos + rutas de error (Error Handlers) + los puntos de Human-in-the-loop
Este proyecto está diseñado bajo principios de minimización de datos y alta resiliencia operativa, integrando puntos de control y manejo de excepciones para garantizar la estabilidad del sistema:
- **Human-in-the-loop (Aprobación Humana):** Antes de enviar cualquier propuesta comercial o cotización al cliente final, el sistema requiere una revisión y aprobación manual por parte de un operador. Esto asegura la calidad del contenido y previene el envío de información incorrecta generada por la IA.
- **Rutas de Error (Error Handlers):** Cada nodo clave del ecosistema cuenta con una ruta de error (fallout). Si un proceso falla, el sistema captura el evento y envía inmediatamente un mensaje de alerta a Slack.
- **Monitoreo y Logs en Dashboard:** Todos los agentes de IA tienen asignado un mensaje de Slack para el reporte de fallos y, adicionalmente, agregan un log de error al dashboard de control en Notion. Cada registro en este log detalla de forma precisa:
  - Nombre del Workflow (WF).
  - KPI de la tasa de errores del WF.
  - Nombre del error.
  - ID del error.
  - Fecha y hora del error.

## Cómo ejecutar
1. Instalar y correr **n8n** en una PC de manera local utilizando **Docker** como servidor. (Alternativamente, acceder a una instancia cloud).
2. Clonar el repositorio.
3. Importar el archivo JSON del flujo (`ZERO Wing Final :) - Proyecto final Coder house - Claudio Romero - Comisión #103090 - Claude copy.json`) desde la interfaz de usuario de n8n.
4. Configurar y conectar las credenciales (OAuth2 / API Keys) requeridas por los diferentes nodos (ver sección "Configuración").
5. Activar el webhook/trigger de Gmail y encender el workflow.

## Configuración
Solo es necesario vincular las cuentas a los nodos correspondientes. No se requiere especificar scopes personalizados más allá de los estándares de n8n. Se deben configurar las siguientes credenciales de entorno o integraciones dentro de n8n antes de ejecutar:
- `Credenciales de Gmail (GMAIL_OAUTH2)`: Credenciales de Google Workspace para el trigger de correos entrantes, envíos de respuesta y correos de aprobación.
- `Credenciales de Slack (SLACK_OAUTH2)`: Integración para enviar avisos a los canales `#errores-de-automatizacion` (alertas de error) y `#maxima-prioridad` (notificaciones de cotizaciones enviadas).
- `Credenciales de Notion (NOTION_OAUTH2)`: Conexión al workspace de Notion para actualizar dashboards de control de leads (`Status`), registrar log de errores y permitir a la IA leer la "Base de conocimiento de Hubsflow" (RAG).
- `Credenciales de Google Sheets (GOOGLE_SHEETS_OAUTH2)`: Acceso para escribir y registrar los correos sin interés comercial (No aptos).
- `API Key de OpenAI (OPENAI_API_KEY)`: Para ejecutar los agentes clasificadores de correos y de conversación (`gpt-4o-mini`).
- `API Key de Anthropic (ANTHROPIC_API_KEY)`: Para ejecutar el agente de ventas y el agente creador de propuestas de negocios (`Claude Haiku`).

## Estructura del repositorio
Todos los archivos se encuentran ubicados en la raíz del repositorio:
- `README.md`: Documentación principal del proyecto detallando el funcionamiento del ecosistema (Este archivo).
- `ZERO Wing Final :) - Proyecto final Coder house - Claudio Romero - Comisión #103090 - Claude copy.json`: Archivo de exportación JSON del workflow que contiene la definición completa de nodos, variables y conexiones.
- `Matriz_Comparativa_Modelos_IA.xlsx`: Archivo Excel con la matriz comparativa de costos de los modelos de IA.
- `Tabla_Ahorro_en_modelos_de_AI.xlsx`: Archivo Excel con la proyección de ahorro al utilizar una arquitectura mixta.
- `Proyecto final Coder house 4.2 - Claudio Romero - Comisión #103090.pdf`: Documento con imágenes de la arquitectura y evidencias del funcionamiento.

## Tests
Para validar el funcionamiento del flujo, puedes realizar las siguientes pruebas (enviando correos reales a la bandeja de entrada conectada en el trigger de Gmail):
1. **Prueba de filtro negativo:** Envía un correo de prueba intentando vender servicios de SEO (o cualquier otro servicio no relacionado). El workflow se activará, el primer agente IA de clasificación decidirá de forma autónoma que el correo no es comercial, verificando que los datos caigan en Google Sheets y el flujo se detenga.
2. **Prueba de nutrición:** Envía un correo preguntando por algún proyecto de CRM (ej. "¿De qué trata el servicio de implementación de CRM?"). Verifica que el Agente de Ventas IA responda con un correo coherente basado exclusivamente en la base de datos de Notion y quede a la espera.
3. **Prueba de cotización (End-to-End):** Responde al correo anterior diciendo "Me interesa, necesito una propuesta de negocios" o solicitando una cotización. Verifica que el sistema detecte la intención de "Quote", genere la propuesta y envíe el correo interno de aprobación humana. Autorízalo y confirma la entrega del correo final al cliente y la respectiva notificación en el canal de Slack.

---

## Matriz Comparativa de Costos y Decisión de Modelos de IA

El flujo de n8n está diseñado bajo una arquitectura de enrutamiento eficiente (AI Agent Routing), delegando tareas específicas al modelo con la mejor relación costo/rendimiento según la complejidad cognitiva requerida.

### 1. Matriz de Decisión: Optimización de Tareas Simples vs. Complejas
| Criterio / Característica | Tareas Simples (gpt-4o-mini) | Tareas Complejas (Claude Haiku) |
| :--- | :--- | :--- |
| **Proveedor** | OpenAI | Anthropic |
| **Función en el Flujo** | Clasificar intención comercial (Apto/No Apto) y requerimientos de cotización. | Consultar base de datos en Notion (KB) y redactar propuestas / respuestas. |
| **Complejidad Cognitiva** | Baja (Decisiones binarias, enrutamiento rápido) | Alta (Comprensión técnica, asimilación de contexto, tono comercial) |
| **Formato de Salida** | Estricto (JSON) | Flexible / Redacción natural (~300 palabras) |
| **Costo Input (x 1M tokens)**| $0.15 USD | $0.25 USD |
| **Costo Output (x 1M tokens)**| $0.60 USD | $1.25 USD |
| **Motivador de Decisión**| Menor costo por token para tareas repetitivas y alta fiabilidad en retornos JSON estructurados. | Redacción más humana y directa para correos, optimización de costos al ser la versión más ligera de Claude. |

### 2. Proyección de Costos Mensuales (USD)
| Volumen Mensual (Correos) | Clasificación (gpt-4o-mini) | Respuestas KB (Claude Haiku) | Cotizaciones (Claude Haiku) | **Costo Total Estimado** |
| :--- | :--- | :--- | :--- | :--- |
| **1,000 correos** | $0.06 | $0.13 | $0.02 | **$0.21 USD** |
| **5,000 correos** | $0.32 | $0.66 | $0.11 | **$1.09 USD** |
| **10,000 correos**| $0.63 | $1.31 | $0.22 | **$2.16 USD** |

### 3. Análisis de Ahorro Estimado (BASE: 10,000 CORREOS / MES)
| Escenario | Descripción de la Arquitectura | Costo Fase 1 (Clasificación) | Costo Fase 2 y 3 (Generación) | Costo Total Mensual | Ahorro (vs Premium) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Escenario A (Tu Arquitectura Actual)** | Mixta: gpt-4o-mini (Ruteo) + Claude Haiku (RAG) | $0.63 USD | $1.53 USD | **$2.16 USD** | **91% de Ahorro** |
| **Escenario B (Premium)** | Único: GPT-4o (Premium) para todo el flujo | $10.50 USD | $13.56 USD | **$24.06 USD** | Base - |
| **Escenario C (Un Solo Modelo)** | Único: Claude Haiku para todo el flujo | $1.13 USD | $1.53 USD | **$2.66 USD** | 89% de Ahorro |
