# Reglas compartidas de K3D

Este repo contiene las reglas que siguen todos los agentes de codificación de K3D.
Aplican a todos los proyectos K3D, sin importar el repo en el que estés trabajando.

## Precedencia

- Estas reglas son la base común.
- Lo específico de un proyecto, y cualquier excepción a estas reglas, va en el `CLAUDE.md` de ese proyecto.
- Si el `CLAUDE.md` del proyecto declara una excepción explícita, manda la del proyecto. Si no la declara, mandan estas reglas.

## Reglas por tema

- `.claude/rules/puertas-calidad-csharp.md`: puertas de calidad en C# (CRAP, duplicación, mutación).
- `.claude/rules/frontend.md`: stack base, scripts y definición de terminado del frontend.
- `.claude/rules/efcore-dotnet.md`: patrón Result, repositorios, borrado, paginación y tracking.
- `.claude/rules/api-errores-logging.md`: verbos y rutas, códigos HTTP, ProblemDetails y logging.
- `.claude/rules/ramas-commits.md`: punto de partida, rama asignada y commits.
- `.claude/rules/conocimiento.md`: banco de conocimiento: qué documentar, dónde y cómo mantenerlo.

`AGENTS.md` tiene las mismas reglas condensadas para Cursor. No lo uses como fuente si estás en Claude Code.
