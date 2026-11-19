---
name: get-4geeks-syllabus
description: Obtiene información detallada de un syllabus/módulo de 4Geeks: duración, nombre, tecnologías.
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: get-4geeks-syllabus

## Responsabilidad ÚNICA
Consultar los metadatos de un syllabus (plan de estudios) de 4Geeks por su ID. **NO** modifica datos del estudiante ni da progreso personal.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/syllabus/{id}?academy=6`

## Implementación
1. Petición GET al endpoint con `Authorization: Token ***}` y `?academy=6`.
2. Parámetros: `id` del syllabus (ej: 338 = AI Engineer, 345 = AI Engineering Introduction).
3. Devuelve: nombre, slug, horas de duración, días, horas/semana, tecnologías, logo.

## Syllabus IDs relevantes
| ID  | Nombre                        |
|-----|-------------------------------|
| 338 | AI Engineer (programa ppal)   |
| 345 | AI Engineering Introduction   |
| 447 | AI Engineering Fundamentals   |
| 340 | No-Code & Automation          |
| 407 | Intro to 4Geeks Method        |
| 349 | Working with AI coding agents |
| 391 | Basic personal assistants w/ Openclaw |
| 394 | Advanced personal assistants w/ Openclaw |
| 389 | Backend development w/ Coding Agents |
| 399 | Architecture optimization     |

## Prueba Real
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/syllabus/338?academy=6"
```

## Resultado (resumido)
```json
{
  "id": 338,
  "slug": "ai-engineer",
  "name": "AI Engineer",
  "main_technologies": null,
  "duration_in_hours": 480,
  "duration_in_days": 72,
  "week_hours": 20
}
```

## Estado
✅ Funcionando