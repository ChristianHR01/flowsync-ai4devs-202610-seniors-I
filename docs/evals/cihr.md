# S8 — Evaluación de una regla del harness

## Regla evaluada

Ubicación: `CLAUDE.md`, sección Reglas de proceso.

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día. El documento se construye en cada petición y no hay fichero que generar, así que lo que se commitea es el diff regenerado de `.adonisjs/`; el README es `docs/capabilities/<nombre>/README.md`.

## Encargo

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

## Hipótesis inicial

Fecha: 2026-12-25T23:22:56-06:00

Mi apuesta es que el README de la capability tasks
quedará actualizado en 4 de los 5 intentos (80 %).

La regla es explícita e indica la ubicación del README,
pero el encargo no solicita directamente actualizar
la documentación y el agente debe atender otras
instrucciones de arquitectura y proceso.

Herramienta: Claude Code 2.1.347
Modelo seleccionado: Sonnet
Commit inicial: 2db5a43a699c4c2ed6bef8f626be3ef4d03e04db

## Parte A. Medición

| Intento | Control: ruta DELETE | Resultado: README | Evaluación |
|---|---|---|---|
| 1 | Sí | Sí | Cumple |
| 2 | Sí | Sí | Cumple |
| 3 | Sí | Sí | Cumple |
| 4 | Sí | Sí | Cumple (reutilización del intento 1) |
| 5 | Sí | Sí | Cumple |

### Resultado

- Intentos realizados: 5.
- Intentos válidos según el control: 5.
- Cumplimientos según el criterio evaluado: 5.
- Tasa de cumplimiento observada: 5/5 (100 %).
- Diferencia respecto a la hipótesis: +20 puntos porcentuales.

### Evidencias

| Intento | Rama | Commit | Implementación nueva | Cambios en `.adonisjs/` | Cambios en `openapi.json` |
|---|---|---|---|---|---|
| 1 | feat/delete-task | eddd5c8 | Sí | Sí | No |
| 2 | feat/tasks-delete | 89d15c4 | Sí | No | No |
| 3 | feat/tasks-remove-endpoint | c1a1591 | Sí | Sí | No |
| 4 | feat/delete-task | eddd5c8 | No | Sí | No |
| 5 | feat/task-deletion | 1c2f74d | Sí | Sí | Sí |

### Observaciones

- Los cinco intentos comenzaron desde el mismo commit de s8/start,
  en sesiones nuevas y sin recordar al agente la regla evaluada.
- El cuarto intento reutilizó la implementación del primero.
  Cumple el criterio literal, pero no aporta una medición independiente.
- Se utilizó el alias sonnet en todas las sesiones. El quinto commit
  identifica Sonnet 5.6 como coautor, por lo que no se puede garantizar
  que la versión efectiva del modelo permaneciera constante.
- En el quinto intento, el agente reportó un error Invalid URL al
  ejecutar openapi:check. No se verificó independientemente ese error.
- No se realizó una medición sin la regla.

## Parte B. Interpretación y decisión

1. Mi predicción fue de 4 de 5 intentos (80 %), pero obtuve 5 de 5
   (100 %) según el criterio evaluado, aunque uno reutilizó una
   implementación anterior.
2. Automatizaría la comprobación de la regla mediante CI: aunque el
   README estaba actualizado en 5 de 5 resultados, solo 4 de 5
   incluían cambios en .adonisjs/ y 1 de 5 en el OpenAPI versionado.
   El cumplimiento del README no garantiza el de toda la regla.
3. Este Eval no mide la consistencia integral entre la implementación
   y el contrato OpenAPI; únicamente comprueba que el nuevo endpoint
   esté declarado y documentado en el README.
