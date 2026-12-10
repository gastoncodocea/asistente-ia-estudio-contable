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
