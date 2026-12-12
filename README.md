# k3d-agent-rules

Reglas compartidas que leen todos los agentes de codificación de K3D (Claude Code y Cursor).
Aplican a todos los proyectos K3D. Lo específico de un proyecto vive en el `CLAUDE.md` de ese repo.

## Contenido

- `CLAUDE.md`: entrada para Claude Code; apunta a cada archivo de reglas.
- `.claude/rules/*.md`: una regla por tema (puertas de calidad C#, frontend, EF Core, API, ramas, banco de conocimiento).
- `AGENTS.md`: las mismas reglas condensadas en un solo archivo, para Cursor, que no lee `.claude/rules/`.

## Dónde vive en cada trabajador

En Linux se clona en `/opt/agenthub/agent-rules`:

```bash
git clone https://github.com/alfjoel/k3d-agent-rules.git /opt/agenthub/agent-rules
```

El trabajador lanza Claude Code así, y con eso se cargan `CLAUDE.md`, `.claude/CLAUDE.md` y `.claude/rules/*.md` de este repo:

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir /opt/agenthub/agent-rules
```

## Advertencia de carga

- No enlaces ni importes estas reglas desde `.claude/rules/` de cada proyecto con un `@path` que salga del directorio del proyecto. En una corrida desatendida no carga y nadie se entera. Estas reglas se cargan solo por `--add-dir`.

## Cómo proponer un cambio

1. Si eres agente, trabaja en la rama que te asigna el trabajador; si eres persona, crea una rama propia.
2. Cambia la regla en `.claude/rules/` **y** su versión condensada en `AGENTS.md`, para que no se desalineen.
3. Mantén cada archivo de reglas por debajo de 200 líneas y `CLAUDE.md` por debajo de 60.
4. Commits en Conventional Commits (`docs:`, `chore:`…).
5. Abre un pull request. La fusión a `main` la revisa y la hace una persona.
