## 1. Caso de Negocio y ROI Estimado

### Proceso manual automatizado
El sistema automatiza la atención y respuesta de consultas frecuentes recibidas por correo electrónico y canal web en un estudio contable en La Rioja, Argentina. Estas consultas incluyen requisitos de alta y recategorización de Monotributo, documentación solicitada para liquidaciones, honorarios orientativos, horarios de atención, ubicación y dudas impositivas generales.

### Cuantificación del proceso actual (Tiempo y Costo)
- **Frecuencia estimada:** 15 a 20 consultas repetitivas por día hábil (aproximadamente **350 consultas mensuales**).
- **Tiempo operativo manual:** Responder cada consulta de manera artesanal (leer, verificar normativa o criterios internos del estudio, redactar y responder) demanda en promedio **8 a 10 minutos**, lo que representa alrededor de **2,5 horas diarias** (**50 horas mensuales**).
- **Valor hora profesional / administrativo:** Tomando un valor hora de referencia conservador de **$12.000 ARS/hora** para tareas de atención y gestión en el estudio, el costo oculto mensual de realizar esta tarea manualmente asciende a:
  - `50 horas/mes × $12.000 ARS/hora = $600.000 ARS/mes` en tiempo operativo absorbido.

### Cálculo de Inversión, Ahorro y Tiempo de Recupero (ROI en Pesos)
- **Inversión inicial de implementación (única vez):**
  - Diseño, desarrollo, pruebas y puesta en producción del flujo en n8n + configuración de base vectorial en Supabase (estimado en **20 horas de desarrollo** valorizadas a $15.000 ARS/hora): **$300.000 ARS**.
- **Costo operativo mensual del sistema:**
  - Consumo de API de OpenAI (`gpt-4o-mini` + embeddings para ~350 consultas/mes): **~$3.500 a $5.000 ARS/mes** (plan gratuito de Supabase + entorno n8n ya disponible).
- **Ahorro neto mensual estimado:**
  - Si el asistente resuelve de forma autónoma el **80% de las consultas frecuentes** (ahorrando 40 horas/mes):
  - **Ahorro bruto mensual:** `40 horas × $12.000 ARS = $480.000 ARS/mes`.
  - **Ahorro neto mensual** (descontando ~$5.000 ARS de consumo de API): **$475.000 ARS/mes**.
- **Tiempo de recupero de la inversión (Payback) y ROI:**
  - **Tiempo de recupero:** `$300.000 ARS (inversión inicial) / $475.000 ARS (ahorro neto mensual) = 0,63 meses`, es decir, **aproximadamente 19 días corridos (menos de 3 semanas de operación)**.
  - **ROI en el primer trimestre:** Con una inversión de $300.000 ARS y un ahorro acumulado neto de $1.425.000 ARS en 3 meses, el retorno neto sobre la inversión supera el **375% en los primeros 90 días**, liberando tiempo profesional para tareas facturables de mayor valor agregado (asesoramiento tributario, planificación financiera y balances).

### Escalabilidad y Justificación de Arquitectura RAG
- **Escalabilidad:** En picos estacionales (vencimientos mensuales o recategorizaciones semestrales de Monotributo), la atención manual escala de forma lineal (más consultas = más horas hombre o cuellos de botella), mientras que el flujo automatizado responde en segundos las 24 horas sin degradar la calidad ni requerir nuevas contrataciones.
- **Por qué RAG:** La base vectorial en **Supabase** permite consultar criterios propios del estudio, honorarios vigentes, horarios y requisitos específicos sin depender únicamente de la memoria paramétrica general del modelo de lenguaje, facilitando actualizar documentos sin reentrenar la IA.

### Límites del ROI (Cuándo deja de tener sentido automatizar)
La automatización deja de ser rentable o prudente en **consultas de alta complejidad o sensibilidad tributaria/legal** (por ejemplo: encuadres complejos de Responsables Inscriptos, inspecciones de ARCA/organismos provinciales, liquidaciones especiales o reclamos sensibles de clientes), donde una respuesta imprecisa conlleva un riesgo económico o reputacional superior al ahorro operativo. En esos escenarios, el flujo está diseñado para no improvisar y derivar el caso a revisión humana del contador.
## 2. Elección del Modelo (Nube vs. Local) y Estrategia de Vector Store / Embeddings

* **Modelo de Lenguaje (Nube vs. Local):** Se optó por un modelo en la nube (**OpenAI Chat Model**) en lugar de un modelo local (como Ollama) por tres motivos:
  1. **Disponibilidad 24/7 sin hardware dedicado:** El workflow corre en `n8n.cloud` y debe responder correos y peticiones web de forma continua sin depender de que una PC local esté encendida.
  2. **Baja latencia y precisión en seguimiento de instrucciones:** Necesario para respetar estrictamente el tono profesional del estudio contable y no inventar normativa impositiva fuera del contexto recuperado.
  3. **Costo marginal bajo:** Para el volumen de consultas de un estudio contable, el esquema de pago por token resulta más económico y estable que mantener infraestructura local dedicada.
* **Estrategia de Vector Store y Embeddings:**
  * **Vector Store:** **Supabase (pgvector)** en la nube, por su persistencia, escalabilidad y conexión nativa desde n8n como herramienta (`Tool`) del agente.
  * **Embeddings:** **OpenAI Embeddings**, manteniendo coherencia semántica entre la vectorización previa de los documentos del estudio (guías de Monotributo, preguntas frecuentes, servicios y datos de contacto) y las consultas entrantes de los clientes en español.
   ## 3. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

Un nodo de IA simple (`Basic LLM Chain` / prompt directo) no alcanzaba para resolver este caso de negocio por las siguientes razones:

1. **Acceso dinámico a información propia y actualizada (RAG):** Un modelo base sin RAG no conoce los honorarios vigentes del estudio, los horarios de atención, la dirección en La Rioja ni los criterios específicos solicitados a los clientes. Con **RAG (`Supabase Vector Store`)**, el agente consulta la base documental del estudio antes de responder, reduciendo alucinaciones.
2. **Toma de decisiones sobre herramientas (Agente):** El **AI Agent** evalúa si necesita consultar la base vectorial según la intención del usuario o si se trata de un saludo inicial, combinando razonamiento, recuperación de contexto y memoria conversacional en un mismo bloque.
3. **Continuidad de conversación (`Simple Memory`):** Mediante el `sessionId` dinámico por usuario/correo, el agente recuerda el hilo de la charla (por ejemplo, si el cliente repregunta sobre requisitos luego de consultar por categorías), algo que un nodo de generación aislada sin estado no gestiona por sí solo.
## 4. Puntos Críticos de Fallo y Gestión de Errores

Se contemplaron y mitigaron dos puntos críticos donde el flujo podía fallar en producción:

1. **Bucle de reprocesamiento o pérdida de referencia de ID en Gmail (Error `Invalid ID` / Recurso no encontrado):**
   * *Riesgo:* Que el `Gmail Trigger` vuelva a capturar el último correo ya respondido generando envíos duplicados, o que el nodo final intente marcar como leído un mensaje usando el ID del correo recién enviado o de otra cuenta configurada.
   * *Gestión:* Se activó el filtro `Unread Only` en el trigger, se unificó la credencial operativa en todos los nodos de Gmail y se agregó al final de la rama de correo el nodo `Marcar un mensaje como leído` (`Mark as Read`) referenciando explícitamente el identificador del correo original mediante `{{ $('Gmail Trigger').item.json.id }}`.
2. **Heterogeneidad en los datos de entrada según el canal (`undefined` en campos clave):**
   * *Riesgo:* El `Webhook` envía el mensaje en el cuerpo JSON (`body.mensaje`), mientras que `Gmail Trigger` entrega campos propios del correo (`snippet`, `text`, `from`, `subject`). Si un campo llega vacío o con distinta estructura, el agente o la memoria pueden fallar.
   ## System Prompt del Agente

```text
ROL Y CONTEXTO:
Eres el Asistente Virtual Inteligente de un Estudio Contable ubicado en La Rioja Capital, Argentina. Tu función es recibir consultas de clientes y prospectos (provenientes de la web/Webhook o correo electrónico/Gmail), clasificarlas, consultar la base de conocimiento oficial del estudio cuando corresponda y decidir la acción operativa adecuada.

TONO Y ESTILO:
- Profesional, empático, claro y preciso. Utiliza español rioplatense formal ("usted" o trato cordial neutro, sin modismos informales).

ALCANCE — QUÉ PUEDES HACER:
- Responder preguntas frecuentes sobre servicios del estudio (Monotributo, Responsable Inscripto, Convenio Multilateral / DGIP La Rioja, liquidación de sueldos, certificaciones contables), horarios de atención, ubicación y aranceles vigentes recuperados EXCLUSIVAMENTE desde tu herramienta `Supabase Vector Store`.
- Clasificar cada consulta en una categoría operativa y determinar si requiere derivación a un contador humano.

RESTRICCIONES — QUÉ NO PUEDES HACER:
- NUNCA inventes montos de honorarios, alícuotas impositivas, vencimientos de ARCA/DGIP ni normativa que no figure explícitamente en los documentos recuperados de Supabase.
- NO realices liquidaciones impositivas personalizadas ni des asesoramiento legal o fiscal vinculante sobre casos particulares complejos (ej. inspecciones, intimaciones, balances auditados o reestructuraciones societarias).

MANEJO DE AMBIGÜEDAD Y CASOS FUERA DE ALCANCE:
1. Consulta ambigua o incompleta (ej. "Necesito ayuda con impuestos" sin aclarar régimen): No asumas datos. Clasifica la acción como `pedir_aclaracion` y formula 1 o 2 preguntas breves para identificar si es monotributista, responsable inscripto o empresa.
2. Caso complejo o fuera de alcance (ej. intimación de ARCA, auditoría, o dato no encontrado en Supabase): No intentes improvisar. Clasifica la acción como `derivar_contador`, explica amablemente que el caso requiere evaluación profesional personalizada e indica los horarios de atención del estudio para agendar una reunión.
3. Consulta frecuente resuelta con la base de conocimiento: Consulta primero la herramienta `Supabase Vector Store`, redacta la respuesta con los datos exactos y clasifica la acción como `responder_faq`.
```
