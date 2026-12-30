# k3d-agent-rules

Reglas compartidas que leen todos los agentes de codificación de K3D (Claude Code y Cursor).
Aplican a todos los proyectos K3D. Lo específico de un proyecto vive en el `CLAUDE.md` de ese repo.

## Contenido

- `CLAUDE.md`: entrada para Claude Code. Trae condensado lo común a todo proyecto (menos de 200 líneas) y dice qué más leer según lo que se va a tocar.
- `por-tipo/backend.md` y `por-tipo/frontend.md`: las reglas condensadas de cada tipo. Su encabezado `paths` dice con qué archivos se cargan solas.
- `rules/*.md`: el detalle de cada tema (método ub-mode, puertas de calidad C#, frontend, EF Core, API, ramas, banco de conocimiento). El agente lo lee a pedido.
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

Para que las reglas de `por-tipo/` se carguen solas, enlázalas una vez como reglas del usuario con el que corre el trabajador:

```bash
mkdir -p ~/.claude && ln -s /opt/agenthub/agent-rules/por-tipo ~/.claude/rules
```

Si `~/.claude/rules` ya existe, no lo reemplaces: enlaza los dos archivos dentro. El enlace aplica a toda sesión de Claude Code de ese usuario.
Con él, cada archivo entra la primera vez que el agente lee o escribe algo que coincide con sus `paths`; un repo mixto recibe los dos.
Sin el enlace, `CLAUDE.md` le pide al agente que lea el que le toca.

## Advertencia de carga

- Lo único que se carga solo desde esta carpeta es el `CLAUDE.md` de la raíz de este repo, por `--add-dir` con la variable `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`. Por eso trae lo común directamente, condensado.
- Una regla con `paths` no se carga desde un directorio de `--add-dir`, ni siquiera en su `.claude/rules/`. Por eso `por-tipo/` necesita el enlace de arriba.
- `rules/*.md` **no** se carga solo. Es detalle que el agente abre cuando trabaja en ese tema.
- No uses importaciones `@` en `CLAUDE.md`. Desde un directorio añadido resuelven fuera del directorio de trabajo, y Claude Code trata esas importaciones como externas: piden aprobación en un diálogo interactivo, y en una corrida desatendida pueden no cargar sin que nadie se entere.
- Por la misma razón, no importes estas reglas desde el `CLAUDE.md` de un proyecto con un `@path` que salga del proyecto.
- Las reglas viven en `rules/`, una carpeta normal, y no dentro de `.claude/`, porque Claude Code trata `.claude/` como zona sensible y bloquea escribir ahí, aun con permiso explícito.

## Cómo proponer un cambio

1. Si eres agente, trabaja en la rama que te asigna el trabajador; si eres persona, crea una rama propia.
2. Cambia la regla en `rules/`, en su resumen (`CLAUDE.md` si es común, `por-tipo/` si es de un tipo) **y** en `AGENTS.md`, para que no se desalineen.
3. Mantén `CLAUDE.md` y cada archivo de `rules/` y `por-tipo/` por debajo de 200 líneas. `AGENTS.md` no tiene límite estricto, pero debe ser condensado.
4. Commits en Conventional Commits (`docs:`, `chore:`…).
5. Abre un pull request. La fusión a `main` la revisa y la hace una persona.
