## Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Comprueba que tienes acceso al repositorio Git local.

Ejecuta git branch --show-current, git status --short y git log -15 --oneline.

Muéstrame los resultados de los comandos. No realices todavía ninguna auditoría ni interpretación del cumplimiento de las reglas de proceso.

No modifiques ningún archivo, no realices commits y no cambies de rama.

```

**Qué salió:** Una respuesta afirmativa.


## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Actúa como auditor de las reglas de proceso del repositorio FlowSync.

## Objetivo

Contrastar las reglas de proceso de CLAUDE.md contra los últimos 15 commits del repositorio y el estado actual del árbol de trabajo.

## Alcance

Audita exclusivamente las siguientes reglas:

- R01: Una rama por unidad de trabajo, comprobando la rama antes de modificar código.
- R02: No realizar commits directamente en main ni en ramas sN/*.
- R03: Un commit por petición, utilizando la skill /commit.
- R04: Mantener actualizado el contrato OpenAPI y los artefactos generados correspondientes en el mismo commit que modifica la API de una capability.
- R05: Mantener actualizado el README de la capability en el mismo commit que modifica su API.
- R06: Crear un único PR al finalizar la unidad de trabajo, con una descripción completa.
- R07: Ejecutar el subagente adversarial-reviewer una sola vez, sobre el PR, al finalizar la unidad de trabajo.
- R08: Responder únicamente con la URL después de crear el PR.

Utiliza como referencia el texto original de CLAUDE.md.

## Criterios de auditoría

1. Utiliza comandos Git de solo lectura y consulta los archivos relevantes del repositorio.
2. Limita las evidencias del historial a los últimos 15 commits.
3. Comprueba si las reglas fueron introducidas o modificadas dentro de esa ventana. No atribuyas incumplimientos retroactivos.
4. No deduzcas la rama original de un commit únicamente porque actualmente sea alcanzable desde una rama base.
5. Distingue entre la existencia de una skill, hook o configuración y la evidencia de que realmente se ejecutó.
6. No confundas la ausencia de evidencia con un incumplimiento.
7. Sustenta cada veredicto con evidencia concreta y reproducible: hash del commit, ruta del archivo, comando utilizado o fragmento relevante.
8. Si no existe evidencia suficiente, indica exactamente qué información falta.
9. No consultes servicios externos ni amplíes el alcance de la auditoría.
10. Para recomendar automatización, considera si la regla es verificable de forma determinista, el impacto de su incumplimiento y el coste de mantener el guardarraíl.

## Formato de salida

Devuelve una tabla con una fila por regla y exactamente estas cinco columnas:

| Qué pide la regla | Qué se miró para comprobarlo | Veredicto | Evidencia | Qué harías |

Los únicos veredictos permitidos son:

- se cumple
- no se cumple
- no se puede comprobar con lo que hay

Las únicas acciones permitidas son:

- dejarla
- borrarla
- bajarla

Mantén la tabla concisa. Después de la tabla, indica qué evidencia recomendarías que comprobara personalmente y el comando necesario para reproducirla.

## Restricciones

Esta tarea es una auditoría, no una implementación.

No modifiques ningún archivo, incluyendo CLAUDE.md, prompts.md y docs/auditoria/cihr.md.

No corrijas los incumplimientos encontrados, no implementes guardarraíles, no realices commits, no cambies de rama y no abras pull requests.

No utilices mi apuesta inicial para determinar los veredictos ni redactes la reflexión personal de la Parte B.

Presenta únicamente los resultados sustentados por las evidencias disponibles.

```

**Qué salió:** La ivestigación con las restricciones solicitadas.


## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Revisa críticamente los resultados de tu auditoría anterior, manteniendo el mismo alcance y las restricciones de solo lectura.

Necesito que resuelvas las siguientes observaciones:

1. Confirma que la ventana auditada incluye exactamente los últimos 15 commits, incluyendo b955a72. El rango b955a72..aee9a24 excluye el primero.

2. R04: has emitido el veredicto "se cumple", pero reconoces que no regeneraste los artefactos de .adonisjs/. Distingue entre la actualización del documento OpenAPI y la sincronización efectiva de los artefactos generados. Determina si la evidencia disponible es suficiente para sostener el veredicto completo.

3. R05: comprueba el contenido del diff del README de la capability en cbe9617 y contrástalo con los cambios realizados en la API. Modificar el README no demuestra por sí solo que esté actualizado.

4. R08: indica qué archivos o fuentes locales consultaste para determinar que no existe evidencia disponible. No dejes vacía la columna de comprobación.

5. Revisa que las recomendaciones de automatización sean coherentes con las acciones indicadas en cada fila.

6. Comprueba que no has modificado ningún archivo mediante git status --short.

Devuelve nuevamente las ocho reglas en una tabla Markdown compacta, con exactamente las cinco columnas solicitadas originalmente.

Mantén los tres veredictos y las tres acciones permitidas.

No fuerces incumplimientos ni cumplimientos. Si la evidencia es insuficiente, utiliza "no se puede comprobar con lo que hay".

No modifiques archivos, no regeneres artefactos, no consultes servicios externos, no implementes soluciones y no redactes mi reflexión personal.

```

**Qué salió:** Corrigío y cambio de opinión.