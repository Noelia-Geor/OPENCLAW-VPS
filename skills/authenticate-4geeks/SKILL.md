---
name: authenticate-4geeks
description: Verifica que el token FOURGEEKS_TOKEN sigue siendo válido contra la API de BreatheCode y que la sesión de estudiante está activa.
env:
  FOURGEEKS_TOKEN: ${FOURGEEKS_TOKEN}
---

# Skill: authenticate-4geeks

## Responsabilidad ÚNICA
Comprobar que el token de 4Geeks es válido y que la sesión del estudiante sigue activa. **NO** obtiene proyectos, tareas ni progreso.

## Uso
Llama a esta skill cuando el usuario pregunte "¿sigo autenticado en 4Geeks?" o antes de ejecutar cualquier otra skill de 4Geeks.

## Endpoint
`GET https://breathecode.herokuapp.com/v1/auth/user/me`

## Implementación
1. Realiza una petición GET al endpoint con `Authorization: Token ${FOURGEEKS_TOKEN}`.
2. Si la respuesta es HTTP 200 y contiene `first_name`, el token es válido.
3. Si la respuesta es HTTP 401, el token es inválido o ha expirado.

## Prueba Real
```bash
curl -sS -m 15 -H "Authorization: Token ${FOURGEEKS_TOKEN}" \
  "https://breathecode.herokuapp.com/v1/auth/user/me"
```

## Resultado Esperado
```json
{
  "id": 21922,
  "email": "noeliasotovega95@gmail.com",
  "first_name": "Noelia",
  "last_name": "De Los Ángeles Soto Vega"
}
```

## Estado
✅ Funcionando