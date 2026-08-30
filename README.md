# IA_automation_avanzado
Proyecto curso de IA automation avanzado
# Checkpoint 1 – Construcción del Agente Base y Motor de Razonamiento

## Descripción

Este repositorio contiene el entregable correspondiente al **Checkpoint 1: Construcción del Agente Base y Motor de Razonamiento**, desarrollado en **n8n**.

El flujo implementa un agente de IA orientado al **triaje administrativo y consulta de solicitudes**, capaz de interpretar consultas del usuario, consultar información registrada en Google Sheets mediante una herramienta (*Tool*) y generar un registro automático de observabilidad mediante Gmail.

## Arquitectura del flujo

El workflow está compuesto por:

* **Chat Trigger:** captura la consulta inicial del usuario.
* **AI Agent:** actúa como motor central de razonamiento y triaje administrativo.
* **Chat Model:** proporciona el modelo de lenguaje al agente.
* **Google Sheets Tool:** permite consultar la base de solicitudes administrativas.
* **Gmail:** genera el Log de Control para observabilidad y supervisión.

El AI Agent está configurado con un límite máximo de **5 iteraciones** como guardrail de seguridad.

## Herramienta de consulta

La herramienta de Google Sheets está conectada lateralmente al AI Agent como una **Tool**, permitiendo consultar la base de datos de solicitudes sin modificar, crear ni eliminar registros.

La herramienta cuenta con una descripción semántica que establece los casos en los que debe ser utilizada y las restricciones de su utilización.

## Observabilidad

El workflow incorpora un **Log de Control mediante Gmail**, que registra automáticamente la ejecución del agente.

El mensaje recibido permite verificar:

* Fecha y hora de ejecución.
* Consulta recibida.
* Resultado de la consulta.
* Estado de la ejecución.

## Validación

El workflow fue probado mediante diferentes escenarios de consulta, incluyendo:

* Consulta de una solicitud existente.
* Consulta de una solicitud inexistente.
* Consulta con información insuficiente para identificar una solicitud.
* Solicitud de información completa de un registro.

Las pruebas permitieron verificar el funcionamiento del agente, la consulta de la fuente de datos y la generación del registro externo de observabilidad.

## Entregable

El repositorio contiene el archivo JSON exportado desde n8n correspondiente al workflow desarrollado.

## Evidencias

Las evidencias visuales se encuentran en la carpeta [`evidencias`](./evidencias):

1. **01 – Canvas completo:** muestra la arquitectura general del workflow y la conexión entre sus componentes.
2. **02 – Canvas con Chat:** muestra el workflow junto con la interfaz de chat utilizada para realizar las consultas al agente.
3. **03 – Nodo Agente IA:** muestra la configuración del AI Agent y sus parámetros principales.
4. **04 – Nodo Google Sheets – Base de datos:** muestra la configuración de la herramienta utilizada para consultar la base de solicitudes administrativas.
5. **05 – Correo Log de Observabilidad y Supervisión:** muestra el mensaje recibido en Gmail como registro externo de la ejecución del agente.
