# Ramas y commits

## Punto de partida

- Empieza toda tarea con `git fetch origin`.
- Parte de `origin/main`, o de la rama base del proyecto si el `CLAUDE.md` del proyecto declara otra.
- Si la tarea indica otro punto de partida (por ejemplo, la rama de un pull request sin fusionar), parte de ahí.

## Rama de trabajo

- Trabaja en la rama que te asigna el trabajador (hoy `agenthub/<id de tarea>`).
- No crees ni renombres ramas.
- Nunca trabajes directo en `main`.

## Commits

- Escribe los commits en Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- El asunto del commit tiene como máximo 72 caracteres y va en imperativo.
- Un commit agrupa un solo cambio lógico.

## Fusión y push

- Nunca fusiones a `main`. La fusión la revisa y la hace una persona.
- Nunca hagas force push.
- Empuja la rama y abre el pull request solo si la tarea lo pide.
