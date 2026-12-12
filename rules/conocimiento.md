# Banco de conocimiento

## Qué documentar

- Al terminar una tarea, si aprendiste algo que no estaba documentado, agrégalo.
- Hazlo en la misma rama del cambio, para que se revise en el mismo pull request.

## Dónde

- El `CLAUDE.md` de cada proyecto es corto y funciona como índice.
- El detalle va en `docs/` del proyecto, un archivo por módulo, y se abre solo cuando se trabaja en ese módulo.
- Lo que cruza proyectos no va en `docs/` de un proyecto: va en el contrato del servicio (`INTEGRATION.md`, OpenAPI) o en este repo de reglas.

## Cómo mantenerlo

- Corrige en vez de agregar: si algo ya está escrito y cambió, reemplaza esa línea. No añadas otra al final.
- No dupliques: si el dato ya está en otro archivo, enlázalo.
- Cada cierto tiempo (por ejemplo, una vez al mes por proyecto) se hace una tarea de poda que quita lo obsoleto y lo repetido.
