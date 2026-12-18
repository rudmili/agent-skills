---
name: git-atomic-commit
description: Crea commits de Git atómicos en inglés siguiendo Conventional Commits a partir de cambios pendientes en cualquier stack o lenguaje. Usar cuando el usuario pida hacer commit, commitear, guardar cambios en git, agrupar cambios, redactar mensajes de commit o registrar cambios al cerrar una tarea solicitada. No hacer push, rebase, amend ni reset salvo orden explícita.
---

# Git Atomic Commit

Crea commits de Git pequeños, coherentes y en inglés siguiendo **Conventional Commits**, con ejecución determinista y verificable en cualquier stack, lenguaje o estructura de repositorio.

## Reglas bloqueantes (Hard Stops)

- **Idioma y formato:** todo mensaje va en **inglés** con la estructura `<type>(<scope>): <description>`, cuerpo opcional y footer opcional.
- **Sin trailers ni firmas:** prohibido incluir `Co-authored-by`, `Reviewed-by`, `Signed-off-by`, referencias a tickets/issues (`Closes`, `Fixes`, `Refs`) o frases de autoría, herramienta o IA.
- **Sin staging ciego:** prohibido usar `git add .` o `git add -A` sin revisar y acotar cada grupo.
- **Sin alterar historial remoto o reescribir historia:** prohibido ejecutar `git push`, `git rebase`, `git commit --amend` o `git reset` destructivo salvo que el usuario lo pida expresamente.
- **Detención ante fallo:** si fallan las comprobaciones aplicables del proyecto o hay ambigüedad que comprometa la integridad del repositorio, detenerse y reportar antes de continuar.

## Estándar del mensaje

### Tipos permitidos (únicos válidos)
- `feat`: nueva funcionalidad visible o capacidad nueva.
- `fix`: corrección de un bug o comportamiento incorrecto.
- `refactor`: reestructuración de código sin cambiar comportamiento externo.
- `test`: adición o ajuste de tests no acoplados a un único `feat`/`fix` atómico.
- `docs`: cambios exclusivamente de documentación.
- `chore`: mantenimiento general o configuración no cubierta por otros tipos.
- `build`: cambios en sistema de build, empaquetado o dependencias.
- `ci`: cambios en pipelines o configuración de integración continua.
- `perf`: mejora medible de rendimiento.
- `style`: formato, espacios, lint o estilo sin cambios lógicos.

### Scope
- Usar el nombre del módulo, paquete, componente o feature según la estructura del repo (p. ej., `auth`, `billing`, `api`, `ui`, `core`, `cli`).
- Usar `shared` o `config` para cambios transversales acotados.
- Omitir el scope en `build`, `ci` o `chore` cuando el cambio aplica a todo el repositorio o cuando el proyecto no use scopes por módulo.
- Un commit tiene **un solo scope**. Si toca dos módulos o features distintos, dividir en dos commits.

### Asunto (línea 1)
- Objetivo preferente: **máximo 50 caracteres**; límite absoluto/duro: **72 caracteres** (contando tipo, scope, `: ` y descripción).
- Verbo en **imperativo** (`add`, `fix`, `remove`, `rename`, `extract`); nunca `added`, `adds`, `fixing` o `fixed`.
- En **minúscula** después de `: ` y **sin punto final**.
- Específico y concreto; prohibido usar `fix`, `update`, `changes` o `wip` a secas.

### Cuerpo y Footer
- **Cuerpo (opcional):** separado por una línea en blanco; líneas de **máximo 72 caracteres**. Explicar **el porqué**, contexto o consecuencias no obvias; omitir en cambios triviales.
- **Footer (opcional):** usar **únicamente** `BREAKING CHANGE: <explicación y migración>` (y marcar `!` tras `type` o `type(scope)` en el encabezado, p. ej. `feat(api)!: remove v1 endpoints`).

## Reglas de agrupación atómica

1. **Un propósito por commit:** cada commit representa un único cambio lógico y coherente.
2. **Separar tipos distintos:** no mezclar `refactor`, `style`, `docs`, `chore`, `build` o `ci` con `feat` o `fix` en el mismo commit.
3. **Separar scopes distintos:** no mezclar cambios de dos módulos, paquetes o features distintas en el mismo commit.
4. **Cohesión de feature/fix:** dentro de una feature, módulo o fix, mantener juntos los archivos necesarios para que el cambio tenga sentido completo en el stack del proyecto (incluyendo los tests propios de ese cambio cuando aplique).
5. **División parcial:** si un archivo contiene cambios de distintos grupos o temas, aislar los cambios por hunk/línea (`git add -p`) en lugar de mezclarlos.

## Flujo de ejecución

1. **Inspeccionar:** ejecutar `git status --short` y `git diff` (y `git diff --cached` si ya hay cambios preparados). Si no hay cambios, informar y terminar.
2. **Filtrar riesgos:** revisar rutas y diffs para evitar incluir secretos, credenciales, variables/archivos de entorno local (como `.env`, llaves o tokens) o artefactos generados, dependencias instaladas o archivos temporales no deseados. Si existen, dejarlos fuera y notificarlo.
3. **Planificar grupos:** clasificar los cambios pendientes en grupos atómicos siguiendo las reglas de agrupación.
4. **Preparar y validar por grupo:**
   - Preparar solo los archivos o hunks del grupo actual.
   - Ejecutar las comprobaciones aplicables al stack del proyecto (compilación/transpilación/typecheck, linters/formatters requeridos y tests) si existen y son pertinentes; si fallan, detener el flujo y reportar el error.
5. **Commitear:** crear el commit con el mensaje validado. Repetir los pasos 4 y 5 para cada grupo.
6. **Reportar:** mostrar el resumen de los commits creados (`git log -n <cantidad> --oneline`), los archivos incluidos y cualquier elemento pendiente o excluido, confirmando que no se hizo `push`.