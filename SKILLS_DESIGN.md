# SKILLS_DESIGN.md - Diseño de Skills Personalizadas

Documento de diseño para las dos skills personalizadas de GEORGI.

---

## Skill 1: resumen-diario

**Reutilizada desde ejercicio anterior** (commit 005d2e7)

### ¿Qué hace?
Genera un resumen organizado del día y ayuda a establecer prioridades. Convierte conversación libre en un plan claro y accionable para las próximas horas.

### ¿Qué input necesita?
- Compromisos, tareas o prioridades mencionadas en la conversación actual
- Si no están claros, pide explícitamente: "¿Cuáles son tus 3 prioridades hoy?"

### ¿Qué conoce ya?
- De **IDENTITY.md:** Identidad de GEORGI (claro, resolutivo, cercano)
- De **SOUL.md:** No inventar, ser resourceful, foco en competencia
- De **AGENTS.md:** Respuestas concisas, respetar el contexto
- De **USER.md:** Noelia prefiere respuestas breves, prácticas, estructuradas
- De **TOOLS.md:** Puede crear tareas en Google Tasks si es necesario

### ¿Cómo es un buen output?
```
**Resumen del día**
- Prioridad 1: [tarea concreta]
- Prioridad 2: [tarea concreta]
- Prioridad 3: [tarea concreta]

**Enfoque**
- Próxima acción recomendada
```
- Máximo 80 palabras
- Viñetas claras
- Sin inventar tareas
- Accionable inmediatamente

### ¿Cómo se comprueba que funcionó?
- El usuario confirma que las prioridades reflejan su intención
- Puede empezar directamente con la prioridad 1
- No hay confusión ni ambigüedad

### Herramientas utilizadas
- Ninguna (pura lógica de diálogo)

---

## Skill 2: plan-semanal

**Nueva skill para esta entrega**

### ¿Qué hace?
Convierte las tareas y prioridades semanales de Noelia en:
1. Una lista de tareas priorizada en Google Tasks
2. Bloques de tiempo en Google Calendar (evitando solapamientos)
3. Un resumen estructurado del plan

Integra `resumen-diario` para identificar prioridades diarias dentro del contexto semanal.

### ¿Qué input necesita?
- Tareas, proyectos o compromisos que Noelia mencione para la semana
- Preferencias de duración y distribución de trabajo
- Compromisos fijos (reuniones, eventos, horas de estudio)

Si falta información crítica, pregunta de forma específica:
- "¿Cuántas horas puedes dedicar a [tarea] esta semana?"
- "¿Hay días bloqueados por otros compromisos?"

### ¿Qué conoce ya?
- De **IDENTITY.md:** Claro, resolutivo, cercano
- De **SOUL.md:** Ser resourceful, no inventar, competencia
- De **AGENTS.md:** Verificar antes de acciones públicas
- De **USER.md:** Breve, práctico, estructurado; zona horaria Atlantic/Canary
- De **TOOLS.md:** Acceso a Google Tasks y Google Calendar

### ¿Cómo es un buen output?

**Plan semanal de [fecha inicio - fecha fin]**

1. **Tareas en Google Tasks (creadas)**
   - [Tarea prioritaria 1] (duración estimada)
   - [Tarea prioritaria 2] (duración estimada)
   - [Tarea prioritaria 3] (duración estimada)

2. **Bloques de tiempo en Google Calendar (creados)**
   - [Lunes 09:00-10:30] - Bloque enfocado: [tarea]
   - [Martes 15:00-16:30] - Bloque enfocado: [tarea]
   - ...

3. **Próximas acciones**
   - Comenzar con [tarea prioritaria 1] en [día/hora]

- Máximo 150 palabras
- Estructura clara (Tareas → Calendario → Próximas acciones)
- Referencias concretas a fechas y horas
- Verificación explícita de creación en herramientas

### ¿Cómo se comprueba que funcionó?

1. **Google Tasks:** Las tareas aparecen en la lista con prioridad
2. **Google Calendar:** Los bloques de tiempo están creados, sin solapamientos, en zona Atlantic/Canary
3. **Coherencia:** Las duraciones estimadas caben en el tiempo disponible
4. **Resumen:** Noelia puede empezar inmediatamente con la próxima acción

Si alguna creación falla, reportar el fallo específico (p.ej., "Google Tasks no respondió") en lugar de afirmar éxito.

### Herramientas utilizadas
- **Google Tasks:** Crear tareas, asignar prioridad
- **Google Calendar:** Crear eventos con hora, duración, zona horaria
- Ninguna API nueva, ningún OAuth adicional

---

## Decisiones de Diseño

### ¿Por qué reutilizar `resumen-diario`?
- Ya funciona desde 005d2e7
- No requiere modificaciones
- Propósito claro: diario ↔ Skill 2 propósito: semanal
- Reutilización de ejercicio anterior = cero trabajo innecesario

### ¿Por qué `plan-semanal` como Skill #2?
- Complementa `resumen-diario` (escala: día → semana)
- Usa herramientas ya conectadas (Google Tasks + Calendar)
- Coherente con USER.md (Noelia estudia + trabaja en proyectos)
- Sin APIs nuevas, sin OAuth adicional
- Accionable: produce tareas y eventos reales

### Restricciones respetadas
- ✅ Solo herramientas de TOOLS.md (Google Tasks, Google Calendar)
- ✅ No se configura ninguna API nueva
- ✅ No se requiere OAuth adicional (Google ya está conectado)
- ✅ No se inventan APIs, tokens ni servicios externos

---

## Related

- [IDENTITY.md](/IDENTITY.md)
- [SOUL.md](/SOUL.md)
- [AGENTS.md](/AGENTS.md)
- [USER.md](/USER.md)
- [TOOLS.md](/TOOLS.md)
- [skills/resumen-diario/SKILL.md](/skills/resumen-diario/SKILL.md)
- [skills/plan-semanal/SKILL.md](/skills/plan-semanal/SKILL.md)
