TP4 – Asistente Inteligente de Licitaciones de Arquitectura
Proyecto: Asistente Inteligente de Licitaciones de Arquitectura – Mostaza
Apellido y nombre: Burgos Maria Victoria
Curso:  AI Avanzando
Fecha: 30/12/2026
1. Descripción general
El proyecto consiste en desarrollar un asistente inteligente para el área de Arquitectura de Mostaza, orientado a optimizar tareas relacionadas con licitaciones, seguimiento de obras y comunicación con proveedores. El asistente utiliza inteligencia artificial para interpretar solicitudes, clasificarlas y derivarlas a agentes especializados.
2. Objetivos
Automatizar la recepción y clasificación de solicitudes.
Asistir en el análisis de licitaciones y documentación técnica.
Generar borradores de comunicaciones profesionales.
Mantener memoria contextual de las interacciones.
Integrar herramientas externas para centralizar información.
Incorporar supervisión humana en los casos necesarios.
3. Arquitectura del sistema
El workflow se desarrolla en n8n y contempla los siguientes componentes:
Gmail Trigger: recibe correos electrónicos.
IF: filtra respuestas automáticas.
Set: limpia y adapta los datos de entrada.
Airtable Search: consulta si existe una sesión previa.
Airtable Create Record: registra nuevas sesiones.
Basic LLM Chain: clasifica las solicitudes.
Structured Output Parser: estructura la respuesta del clasificador.
Switch: deriva las solicitudes según su categoría.
AI Agent: coordina las tareas y utiliza herramientas especializadas.
Workers: ejecutan tareas específicas de análisis y comunicación.
Airtable: almacena y actualiza la memoria contextual.
4. Clasificación de solicitudes
El sistema contempla tres categorías:
ANALISIS_LICITACION: documentación técnica, presupuestos, cotizaciones, materiales y seguimiento de obras.
REDACCION_PROVEEDOR: preparación de respuestas y comunicaciones profesionales.
SUPERVISION_HUMANA: solicitudes que requieren revisión o intervención de una persona.

5. Agentes especializados
Worker 1 – Análisis de licitaciones
Orientado a analizar documentación de obra, comparar presupuestos, identificar inconsistencias y detectar información pendiente.
Worker 2 – Comunicación con proveedores
Orientado a preparar borradores de correos y comunicaciones profesionales, utilizando el contexto disponible.
6. Memoria contextual
Se utiliza Airtable como almacenamiento de información de las sesiones.
Los registros contemplan:
Identificador de sesión.
Nombre del usuario.
Estado del caso.
Fecha de actualización.
Resumen consolidado.
Datos clave.
El objetivo es conservar el contexto de las interacciones y facilitar la continuidad de los casos.
7. Integraciones y herramientas
Gmail: recepción de solicitudes mediante correo electrónico.
Airtable: almacenamiento y recuperación de memoria.
Google Gemini: procesamiento del lenguaje natural y clasificación de solicitudes.
HubSpot y Slack: integraciones contempladas dentro del alcance del proyecto, sujetas a configuración y validación de sus respectivas conexiones.
8. Supervisión y seguridad
El asistente no debe inventar presupuestos, fechas ni decisiones comerciales. Las comunicaciones se preparan como borradores y no se envían automáticamente. Las decisiones que requieren aprobación quedan sujetas a supervisión humana. 
9. Evidencias
Se incluyen capturas de:
Workflow general.
Configuración del trigger de Gmail.
Clasificación mediante IA.
Derivación a los agentes.
Integración con Airtable.
Ejecución de prueba.
10. Archivo entregable
https://drive.google.com/file/d/1T4nS7v9WRQVZpN3wgTKvGT5E9zDt2Vhm/view?usp=sharing


