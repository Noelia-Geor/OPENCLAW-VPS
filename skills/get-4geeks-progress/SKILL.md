---
name: get-4geeks-progress
description: Da un resumen general del progreso del estudiante en el curso principal de 4Geeks.
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: get-4geeks-progress

## Responsabilidad ÚNICA
Proveer un resumen general del progreso en el programa AI Engineer: total de módulos, completados vs pendientes, estado financiero, y eventos próximos. **NO** modifica datos ni envía notificaciones.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

## Implementación
1. Petición GET al endpoint.
2. Analiza el macro-cohort `spain-aie-pt-5` (id=1839, stage=STARTED):
   - Total micro-cohorts (módulos del programa)
   - Cuántos están GRADUATED vs ACTIVE vs NOT_COMPLETING
3. Analiza el cohort PREWORK `1533` (AI Engineering Introduction):
   - Micro-cohorts y su estado
4. Extrae métricas generales:
   - Cohorts totales vs GRADUATED
   - Estado financiero (finantial_status)
   - Fechas del programa (kickoff_date, ending_date)

## Prueba Real
```bash
curl -sS -H "Authorization: Token ***" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me" \
  | python3 -c "
import json,sys
d = json.load(sys.stdin)
total = len(d['cohorts'])
grads = sum(1 for c in d['cohorts'] if c['educational_status']=='GRADUATED')
active = sum(1 for c in d['cohorts'] if c['educational_status']=='ACTIVE')
print(f'Total cohorts: {total}')
print(f'Completados: {grads}')
print(f'Activos: {active}')
print(f'Pendientes: {total-grads}')
"
```

## Resultado (resumido)
```
Total cohorts: 32
Completados: 6
Activos: 25
Pendientes: 26
Programa principal: AI Engineer (spain-aie-pt-5)
Estado: STARTED | Finanzas: UP_TO_DATE
Fechas: 2026-09-28 → 2027-04-02
Módulos principales: ~22 micro-cohorts
```

## Estado
✅ Funcionando