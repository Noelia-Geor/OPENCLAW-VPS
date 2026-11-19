# Skill Log — Proyecto "Mi Asistente 4Geeks"

Skills construidas para que OpenClaw siga el progreso en 4Geeks/BreatheCode.

---

## 1. authenticate-4geeks

### Necesidad
"Quiero comprobar que mi token de 4Geeks sigue siendo válido"

### Responsabilidad
Verificar que el token FOURGEEKS_TOKEN es válido contra la API de BreatheCode. NO obtiene proyectos, tareas ni progreso.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/auth/user/me`

### Implementación
Petición GET con `Authorization: Token ***}`. HTTP 200 = válido, HTTP 401 = inválido/expirado.

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" https://breathecode.herokuapp.com/v1/auth/user/me
```

### Resultado
HTTP 200, JSON con datos del usuario (id: 21922, first_name: "Noelia").

### Estado
✅ Funcionando

---

## 2. get-4geeks-projects

### Necesidad
"Quiero ver qué proyectos me han asignado en 4Geeks"

### Responsabilidad
Listar los cohorts (proyectos/módulos) asignados al estudiante con su estado actual (ACTIVE, GRADUATED, NOT_COMPLETING, etc.). NO muestra trabajo pendiente detallado ni progreso general.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

### Implementación
Petición GET al endpoint, extrae el array `cohorts`, filtra por educational_status y stage. Identifica el macro-cohort principal spain-aie-pt-5 (id=1839) con sus micro-cohorts.

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); \
  for c in d['cohorts']: ch=c['cohort']; \
  print(f\"{c['educational_status']:15s} | {ch['name'][:45]:45s} | cohort={ch['id']}\")"
```

### Resultado
32 cohorts encontrados, 5 completados. Macro-cohort spain-aie-pt-5 activo (STAGE=STARTED).

### Estado
✅ Funcionando

---

## 3. get-4geeks-pending-work

### Necesidad
"¿Qué me falta por completar en 4Geeks?"

### Responsabilidad
Identificar qué módulos/proyectos del programa principal están pendientes (educational_status != GRADUATED). NO lista proyectos ya completados ni da resumen general.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

### Implementación
Filtra el array `cohorts` para mostrar solo aquellos con `educational_status != "GRADUATED"`. Incluye micro-cohorts del programa principal y cohorts sueltos.

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); \
  [print(f\"PENDIENTE | {c['cohort']['name'][:50]} | {c['educational_status']}\") \
  for c in d['cohorts'] if c['educational_status'] != 'GRADUATED']"
```

### Resultado
27 módulos pendientes de 32 totales (5 completados, ~15% del programa).

### Estado
✅ Funcionando

---

## 4. get-4geeks-progress

### Necesidad
"Dame un resumen de mi progreso en 4Geeks"

### Responsabilidad
Proveer un resumen general del progreso en el programa AI Engineer: total módulos, completados vs pendientes, estado financiero y fechas del programa. NO modifica datos ni envía notificaciones.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/user/me`

### Implementación
Analiza el JSON completo del usuario: total de cohorts, cuántos están GRADUATED vs ACTIVE, identifica el macro-cohort spain-aie-pt-5 (stage, fechas, finantial_status).

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/user/me" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); \
  t=len(d['cohorts']); g=sum(1 for c in d['cohorts'] if c['educational_status']=='GRADUATED'); \
  print(f'Total: {t} | Completados: {g} ({g*100//t}%) | Pendientes: {t-g}')"
```

### Resultado
Total: 32 | Completados: 5 (15%) | Pendientes: 27
Programa principal: AI Engineer (spain-aie-pt-5) | Stage: STARTED | Finanzas: UP_TO_DATE
Fechas: 2026-09-28 → 2027-04-02

### Estado
✅ Funcionando

---

## 5. get-4geeks-events

### Necesidad
"¿Qué eventos/talleres vienen pronto en 4Geeks?"

### Responsabilidad
Listar los próximos eventos, workshops y live sessions disponibles para el estudiante. NO modifica autenticación, proyectos ni progreso.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/events/me?upcoming=true`

### Implementación
Petición GET simple. Devuelve título, fechas, tipo de evento. Usa `?upcoming=true` para filtrar solo futuros.

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/events/me?upcoming=true"
```

### Resultado
4 próximos eventos encontrados, incluyendo taller "El Agente Caza-Ofertas" (17-19 Nov) y "Buscar empleo con IA" (29 Nov).

### Estado
✅ Funcionando

---

## 6. get-4geeks-syllabus

### Necesidad
"¿Qué contiene el syllabus de AI Engineer?"

### Responsabilidad
Consultar metadatos de un syllabus por ID: nombre, duración, tecnologías. NO modifica datos del estudiante ni da progreso personal.

### Endpoint
`GET https://breathecode.herokuapp.com/v1/admissions/syllabus/{id}?academy=6`

### Implementación
Petición GET con el ID del syllabus. Devuelve nombre, slug, horas totales, días, horas/semana. Requiere parámetro academy=6.

### Syllabus IDs relevantes
| ID  | Nombre | Horas |
|-----|--------|-------|
| 338 | AI Engineer | 480h |
| 345 | AI Engineering Introduction | 30h |
| 447 | AI Engineering Fundamentals | — |
| 340 | No-Code & Automation | — |
| 407 | Intro to 4Geeks Method | — |

### Prueba
```bash
curl -sS -H "Authorization: Token ***}" \
  "https://breathecode.herokuapp.com/v1/admissions/syllabus/338?academy=6"
```

### Resultado
`{"id":338,"slug":"ai-engineer","name":"AI Engineer","duration_in_hours":480,"duration_in_days":72,"week_hours":20}`

### Estado
✅ Funcionando

---

# Tabla de Validación Final

| SKILL | ENDPOINT | PRUEBA | ESTADO |
|-------|----------|--------|--------|
| authenticate-4geeks | `GET /v1/auth/user/me` | HTTP 200, usuario Noelia | ✅ |
| get-4geeks-projects | `GET /v1/admissions/user/me` | 32 cohorts, macro-cohort activo | ✅ |
| get-4geeks-pending-work | `GET /v1/admissions/user/me` | 27 módulos pendientes | ✅ |
| get-4geeks-progress | `GET /v1/admissions/user/me` | 15% completado (5/32) | ✅ |
| get-4geeks-events | `GET /v1/events/me?upcoming=true` | 4 próximos eventos | ✅ |
| get-4geeks-syllabus | `GET /v1/admissions/syllabus/{id}?academy=6` | AI Engineer 480h, AI Intro 30h | ✅ |

---

# Archivos a subir a GitHub

Para entregar el proyecto, sube estos archivos de tu workspace:

1. **`skills/authenticate-4geeks/SKILL.md`** — Skill 1: verificar autenticación
2. **`skills/get-4geeks-projects/SKILL.md`** — Skill 2: listar proyectos asignados
3. **`skills/get-4geeks-pending-work/SKILL.md`** — Skill 3: trabajo pendiente
4. **`skills/get-4geeks-progress/SKILL.md`** — Skill 4: resumen de progreso
5. **`skills/get-4geeks-events/SKILL.md`** — Skill 5 (adicional): próximos eventos
6. **`skills/get-4geeks-syllabus/SKILL.md`** — Skill 6 (adicional): info de syllabus
7. **`SKILL_LOG.md`** — Documentación completa del proyecto
8. **`openclaw.json`** — Configuración con skills registrados (sección `skills.entries`)
