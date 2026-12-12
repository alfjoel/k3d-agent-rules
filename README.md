# k3d-agent-rules

Reglas compartidas que leen todos los agentes de codificación de K3D (Claude Code y Cursor).
Aplican a todos los proyectos K3D. Lo específico de un proyecto vive en el `CLAUDE.md` de ese repo.

## Contenido

- `CLAUDE.md`: entrada para Claude Code. Trae todas las reglas condensadas (menos de 200 líneas) y señala el detalle de cada tema.
- `rules/*.md`: el detalle de cada tema (puertas de calidad C#, frontend, EF Core, API, ramas, banco de conocimiento). El agente lo lee a pedido.
- `AGENTS.md`: las mismas reglas condensadas en un solo archivo, para Cursor.

## Dónde vive en cada trabajador

En Linux se clona en `/opt/agenthub/agent-rules`:

```bash
git clone https://github.com/alfjoel/k3d-agent-rules.git /opt/agenthub/agent-rules
```

El trabajador lanza Claude Code así, desde la carpeta del proyecto:

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir /opt/agenthub/agent-rules
```

## Advertencia de carga

- Lo único que se carga solo es el `CLAUDE.md` de la raíz de este repo, por `--add-dir` con la variable `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`. Por eso trae el contenido de las reglas directamente, condensado.
- `rules/*.md` **no** se carga solo. Es detalle que el agente abre cuando trabaja en ese tema.
- No uses importaciones `@` en `CLAUDE.md`. Desde un directorio añadido resuelven fuera del directorio de trabajo, y Claude Code trata esas importaciones como externas: piden aprobación en un diálogo interactivo, y en una corrida desatendida pueden no cargar sin que nadie se entere.
- Por la misma razón, no importes estas reglas desde el `CLAUDE.md` de un proyecto con un `@path` que salga del proyecto.
- Las reglas viven en `rules/`, una carpeta normal, y no dentro de `.claude/`, porque Claude Code trata `.claude/` como zona sensible y bloquea escribir ahí, aun con permiso explícito.

## Cómo proponer un cambio

1. Si eres agente, trabaja en la rama que te asigna el trabajador; si eres persona, crea una rama propia.
2. Cambia la regla en `rules/`, en su resumen de `CLAUDE.md` **y** en `AGENTS.md`, para que no se desalineen.
3. Mantén cada archivo de `rules/` y `CLAUDE.md` por debajo de 200 líneas. `AGENTS.md` no tiene límite estricto, pero debe ser condensado.
4. Commits en Conventional Commits (`docs:`, `chore:`…).
5. Abre un pull request. La fusión a `main` la revisa y la hace una persona.
