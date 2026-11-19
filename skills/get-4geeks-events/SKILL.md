---
name: get-4geeks-events
description: Lista los próximos eventos/workshops en vivo de 4Geeks disponibles para el estudiante.
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: get-4geeks-events

## Responsabilidad ÚNICA
Mostrar los próximos eventos, workshops y live sessions de 4Geeks a los que el estudiante puede unirse. **NO** modifica la autenticación, proyectos ni progreso.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/events/me?upcoming=true`

## Implementación
1. Petición GET al endpoint con `Authorization: Token ***}`.
2. Devuelve título, fecha, hora de inicio/fin y tipo de evento.
3. Usa `?upcoming=true` para filtrar solo eventos futuros.

## Prueba Real
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/events/me?upcoming=true"
```

## Resultado (resumido)
```json
[
  {
    "title": "El Agente Caza-Ofertas: Automatiza tu Black Friday con IA en 3 días (DIA 1)",
    "starting_at": "2026-11-17T18:30:00Z",
    "ending_at": "2026-11-17T19:30:00Z",
    "event_type": { "name": "Coding with AI" }
  },
  {
    "title": "Buscar empleo no es suerte, es método: Crea tu Tracker con IA",
    "starting_at": "2026-11-29T18:00:00Z",
    "ending_at": "2026-11-29T19:00:00Z"
  }
]
```

## Estado
✅ Funcionando