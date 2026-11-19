---
name: get-4geeks-projects
description: Obtiene los proyectos/módulos asignados al estudiante en 4Geeks y su estado actual (graduado, activo, no completando).
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: get-4geeks-projects

## Responsabilidad ÚNICA
Listar los proyectos (cohorts) asignados al estudiante, indicando si están activos, completados o pendientes. **NO** muestra trabajo pendiente detallado ni progreso general.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

## Implementación
1. Petición GET con `Authorization: Token ***}`.
2. Extrae el array `cohorts` del JSON de respuesta.
3. Para cada cohort, muestra: nombre, ID, educational_status, finantial_status y stage.
4. Identifica el macro-cohort principal (spain-aie-pt-5, id=1839) y sus micro-cohorts.

## Prueba Real
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); \
  for c in d['cohorts']: ch=c['cohort']; \
  print(f\"{c['educational_status']:15s} | {ch['name'][:45]:45s} | cohort={ch['id']}\")"
```

## Resultado (resumido)
```
ACTIVE          | Agentic Workflows                 | cohort=1804
ACTIVE          | Real-Time Communication            | cohort=1816
GRADUATED       | Working with AI coding agents      | cohort=1810
GRADUATED       | Personal assistants with Openclaw  | cohort=1688
STARTED         | spain-aie-pt-5                     | cohort=1839
```

## Estado
✅ Funcionando