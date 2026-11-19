---
name: get-4geeks-pending-work
description: Identifica qué módulos/proyectos del programa principal de 4Geeks están pendientes (ACTIVE pero no GRADUATED).
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: get-4geeks-pending-work

## Responsabilidad ÚNICA
Decir al estudiante qué trabajo le falta completar en su programa principal. **NO** lista proyectos ya graduados ni da resumen general de progreso.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

## Implementación
1. Petición GET al endpoint.
2. Localiza el macro-cohort principal `spain-aie-pt-5` (id=1839).
3. De sus micro-cohorts, filtra aquellos con `educational_status != "GRADUATED"`.
4. También detecta el cohort `1533` (AI Engineering Introduction, PREWORK) con sus micro-cohorts pendientes.
5. Muestra solo los no completados.

## Prueba Real
```bash
curl -sS -H "Authorization: Token ***" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me"
```

## Resultado (resumido)
```
PENDIENTE | Agentic Workflows                   | ACTIVE
PENDIENTE | Intro to 4Geeks Method              | ACTIVE
PENDIENTE | Real-Time Communication             | ACTIVE
PENDIENTE | Coding Fundamentals with Python     | ACTIVE
[... y más]
COMPLETADO | Working with AI coding agents      | GRADUATED
COMPLETADO | Personal assistants with Openclaw  | GRADUATED
```

## Estado
✅ Funcionando