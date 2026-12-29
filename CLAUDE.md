# Reglas compartidas de K3D

Este repo contiene las reglas que siguen todos los agentes de codificación de K3D.
Aplican a todos los proyectos K3D, sin importar el repo en el que estés trabajando.

## Precedencia

- Estas reglas son la base común.
- Lo específico de un proyecto, y cualquier excepción a estas reglas, va en el `CLAUDE.md` de ese proyecto.
- Si el `CLAUDE.md` del proyecto declara una excepción explícita, manda la del proyecto. Si no la declara, mandan estas reglas.

## Cómo se cargan

Aquí está solo lo común. **Antes de planificar, escribir o revisar código**, ten en tu contexto las reglas de lo que vas a tocar; si no se cargaron solas, léelas en la carpeta de este archivo. Obligan igual que estas:

- C#, .NET, EF Core o una API: `por-tipo/backend.md`.
- Web (TypeScript, React, CSS, `package.json`): `por-tipo/frontend.md`.
- Repo mixto: los dos, si tocas los dos lados. Android u otra cosa: ninguno.

Si llamas a una API de K3D desde la web o Android, su contrato está en `rules/api-errores-logging.md`.
El detalle de cada tema está en `rules/<tema>.md`: léelo solo si necesitas más precisión.

## Ramas y commits (detalle: `rules/ramas-commits.md`)

- Empieza con `git fetch origin` y parte de `origin/main` (o de la rama base del proyecto).
- Trabaja en la rama que asigna el trabajador (hoy `agenthub/<id de tarea>`). No crees ni renombres ramas. Nunca trabajes en `main`.
- Commits en Conventional Commits; asunto de máximo 72 caracteres, en imperativo.
- Nunca fusiones a `main`, nunca hagas force push. Empuja y abre pull request solo si la tarea lo pide.

## Banco de conocimiento (detalle: `rules/conocimiento.md`)

- Si aprendiste algo no documentado, agrégalo en la misma rama del cambio.
- El `CLAUDE.md` de cada proyecto es un índice corto; el detalle va en `docs/`, por módulo.
- Corrige en vez de agregar: reemplaza la línea que cambió.
- Lo que cruza proyectos va en el contrato del servicio (`INTEGRATION.md`, OpenAPI) o en este repo.
- Poda periódica (por ejemplo, mensual por proyecto) de lo obsoleto y repetido.

`AGENTS.md` tiene las mismas reglas condensadas para Cursor. No lo uses como fuente si estás en Claude Code.
