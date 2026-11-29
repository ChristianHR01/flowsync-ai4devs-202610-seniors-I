# Auditoría de reglas de proceso — FlowSync

## Alcance

Reglas de proceso de CLAUDE.md, contrastadas contra
los últimos 15 commits (b955a72^..aee9a24) y el árbol actual.

Se utilizaron comandos de solo lectura, considerando la
vigencia de cada regla y sin consultar servicios externos.

## Apuesta inicial

Apuesta registrada antes de realizar la auditoría.

| ID | Regla | Apuesta |
|---|---|---|
| R01 | Una rama por unidad de trabajo | sí |
| R02 | No commitear en ramas base | sí |
| R03 | Un commit por petición usando /commit | no |
| R04 | Mantener actualizado el contrato de API | sí |
| R05 | Mantener actualizado el README de la capability | sí |
| R06 | Un PR por unidad de trabajo | no |
| R07 | Ejecutar la revisión adversarial al finalizar | sí |
| R08 | Responder únicamente con la URL del PR | no |

## Parte A — Auditoría

| Qué pide la regla | Qué se miró para comprobarlo | Veredicto | Evidencia | Qué harías |
|---|---|---|---|---|
| R01. Una rama por unidad de trabajo | `git reflog`, `git branch -a --contains 4427afc` | no se puede comprobar con lo que hay | El reflog es posterior a los commits auditados; no registra sus ramas de origen. | dejarla |
| R02. No commitear en ramas base | `git log -15 --merges`, ramas que contienen los commits | no se puede comprobar con lo que hay | El historial lineal no permite distinguir un commit directo de un fast-forward o rebase. | bajarla |
| R03. Un commit por petición usando `/commit` | `.claude/skills/commit/SKILL.md`, mensajes y trailers | no se puede comprobar con lo que hay | La skill existe, pero no hay evidencia de su ejecución ni de la relación petición-commit. | dejarla |
| R04. OpenAPI y `.adonisjs/` al día en el mismo commit | `git show cbe9617 --stat`, historial de `.adonisjs/` | no se puede comprobar con lo que hay | `cbe9617` actualiza OpenAPI, pero no modifica `.adonisjs/`; sin regenerar no se demuestra su sincronización. | bajarla |
| R05. README de la capability al día en el mismo commit | Diff del README y cambios de `cbe9617` | se cumple | `cbe9617` documenta las cinco operaciones, sus parámetros, respuestas y esquemas en el mismo commit. | dejarla |
| R06. Un PR al finalizar la unidad de trabajo | Historial de merges, mensajes y referencias remotas | no se puede comprobar con lo que hay | No hay referencias locales suficientes para determinar cuántos PR se abrieron ni su contenido. | dejarla |
| R07. Revisión adversarial al finalizar el PR | `.claude/agents/adversarial-reviewer.md`, `8f9e715` y transcripts locales | no se puede comprobar con lo que hay | El agente existe, pero los transcripts disponibles no cubren los commits auditados. | dejarla |
| R08. Responder únicamente con la URL del PR | Mensajes de commits, archivos versionados y transcripts locales | no se puede comprobar con lo que hay | No se dispone de las conversaciones en las que se abrieron los PR auditados. | dejarla |

## Parte B — Reflexión personal

1. **R04:** Aposté que se cumplía, pero descubrí que actualizar la documentación OpenAPI no demuestra que los artefactos de `.adonisjs/` estén sincronizados. Mi apuesta no pudo confirmarse con la evidencia disponible.

2. **R07:** La existencia del subagente `adversarial-reviewer` no demuestra su ejecución. Publicaría el resultado de la revisión como comentario en el PR para dejar evidencia persistente y consultable.

3. **R08:** Borraría la obligación de responder únicamente con la URL del PR por su bajo impacto percibido sobre la calidad del software. Mantendría la documentación de los cambios en el PR y dejaría el formato de respuesta como una preferencia.

## Verificación personal

Comprobé directamente las siguientes evidencias:

- `git rev-list --count b955a72^..aee9a24`: confirma los 15 commits.
- `git show 160fbc7 -- CLAUDE.md`: confirma cuándo se introdujeron R04 y R05.
- `git show cbe9617 --stat`: confirma los siete archivos modificados y la ausencia de cambios en `.adonisjs/`.
- `git show cbe9617 -- docs/capabilities/tasks/README.md`: confirma la actualización del README en el mismo commit.

## Resultado

- 1 regla cuyo cumplimiento pudo comprobarse.
- 0 reglas cuyo incumplimiento pudo demostrarse.
- 7 reglas que no pudieron comprobarse.
- 2 candidatas a guardarraíles automáticos:
  - R02: hook local y protección de ramas.
  - R04: regeneración y comprobación de diferencias en CI.

No se implementaron correcciones ni guardarraíles.
