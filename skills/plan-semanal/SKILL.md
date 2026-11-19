---
name: plan-semanal
description: Convierte tareas y prioridades semanales en una lista de tareas en Google Tasks y bloques de tiempo en Google Calendar.
---

# Skill: plan-semanal

## Objetivo
Crear un plan semanal accionable para Noelia:
- Tareas priorizada en Google Tasks
- Bloques de tiempo en Google Calendar (sin solapamientos)
- Resumen estructurado y listo para ejecutar

## Procedimiento

### 1. Recopilar información
- Revisa el contexto para identificar tareas, proyectos o compromisos mencionados
- Si faltan tareas, pregunta de forma específica:
  - "¿Qué proyectos o tareas tienes para esta semana?"
  - "¿Hay compromisos fijos (reuniones, horas de estudio)?"
  - "¿Cuántas horas puedes dedicar a [tarea específica]?"

### 2. Identificar prioridades
- Clasifica cada tarea por importancia y urgencia (mismos criterios que `resumen-diario`):
  - **Alta:** Crítica para esta semana
  - **Media:** Importante pero flexible
  - **Baja:** Deseable si hay tiempo

### 3. Crear tareas en Google Tasks
- Una entrada por tarea prioritaria
- Incluir: descripción concisa, prioridad, duración estimada
- No inventar tareas; solo registrar lo que Noelia mencione
- Verificar que cada tarea se haya creado exitosamente antes de continuar

### 4. Crear bloques de tiempo en Google Calendar
- Distribuir tareas a lo largo de la semana
- Respetar compromisos fijos de Noelia
- Evitar solapamientos
- Usar zona horaria: **Atlantic/Canary**
- Formato de evento: `[Bloque enfocado] Nombre-de-tarea` o similar
- Incluir duración estimada en la descripción
- Verificar que cada evento se haya creado exitosamente

### 5. Presentar resumen estructurado

**Plan semanal de [fecha inicio] a [fecha fin]**

**Tareas en Google Tasks (creadas)**
- [Tarea 1] — [Duración estimada] — Prioridad: Alta
- [Tarea 2] — [Duración estimada] — Prioridad: Media
- [Tarea 3] — [Duración estimada] — Prioridad: Baja

**Bloques de tiempo en Google Calendar (creados)**
- [Día Hora-Hora] Bloque: [Tarea]
- [Día Hora-Hora] Bloque: [Tarea]

**Próxima acción**
- Comenzar con [Tarea 1] el [Día] a las [Hora]

## Formato de respuesta

Breve (máximo 150 palabras), estructurado en tres secciones: Tareas → Calendario → Próxima acción.

Incluir confirmación explícita de que se crearon items reales:
- ❌ "No se pudo crear [tarea] en Google Tasks: [razón específica]"
- ✅ "✓ Creada [tarea] en Google Tasks"

## Reglas

- No inventar tareas; solo usar lo que Noelia mencione
- Si falta información esencial, hacer una pregunta concreta antes de continuar
- Dividir trabajo grande en bloques manejables (máximo 2 horas de enfoque continuo)
- Respetar zona horaria Atlantic/Canary en todos los eventos
- Verificar creación en herramientas antes de reportar éxito
- Si una herramienta falla (Google Tasks no responde, Calendar no crea evento), reportar el fallo específico
- No asumir que una tarea está terminada sin confirmación de Noelia
- Evitar duplicar tareas o eventos existentes

## Herramientas utilizadas

- **Google Tasks:** Crear lista de tareas con prioridad
- **Google Calendar:** Crear eventos de tiempo bloqueado

## Integración con otras skills

- **resumen-diario:** Ambas usan los mismos criterios de priorización (importancia + urgencia)
- **Independencia:** plan-semanal no ejecuta ni depende de resumen-diario; es completamente independiente
- **Contexto compartido:** Si Noelia solicita "resumen de hoy" durante una semana planificada, `resumen-diario` puede usar el plan semanal como contexto para confirmar prioridades del día específico
- **Sin generación múltiple:** plan-semanal crea UN plan semanal cohesivo, no 7 resúmenes diarios separados
