# Reglas compartidas de K3D

Este repo contiene las reglas que siguen todos los agentes de codificación de K3D.
Aplican a todos los proyectos K3D, sin importar el repo en el que estés trabajando.

## Precedencia

- Estas reglas son la base común.
- Lo específico de un proyecto, y cualquier excepción a estas reglas, va en el `CLAUDE.md` de ese proyecto.
- Si el `CLAUDE.md` del proyecto declara una excepción explícita, manda la del proyecto. Si no la declara, mandan estas reglas.

## Cómo se cargan

- Este archivo trae las reglas completas en forma condensada. Basta con él.
- El detalle de cada tema está en `rules/<tema>.md` de este repo. Léelo cuando trabajes en ese tema y necesites más precisión.
- No uses importaciones `@` aquí: desde un directorio añadido con `--add-dir` cuentan como importaciones externas y en una corrida desatendida pueden no cargar sin aviso.

## Puertas de calidad en C# (detalle: `rules/puertas-calidad-csharp.md`)

- Crapper: ningún método con CRAP 10 o más. Mide con `dotnet test --collect:"XPlat Code Coverage"` y `python3 tools/gates/crap.py 5000`. Si pasa, agrega pruebas o simplifica; nunca subas el umbral.
- Dryer: `jscpd src --format csharp`, comparando contra `origin/<rama base>` (normalmente `origin/main`). Solo fallan los duplicados que tocan archivos cambiados en la rama; los viejos son deuda y no bloquean.
- Mutator: Stryker.NET con la configuración de `tools/gates/`, **siempre** con `dotnet stryker --concurrency 8`.
- Mutation score mínimo de 80% en el código nuevo. Justifica cada mutante sobreviviente en el resumen de la tarea.
- Dónde Stryker no puede correr, o un módulo con puertas propias, se declara en el `CLAUDE.md` del proyecto.
- Reporta el resultado de cada puerta. Si no se pudo correr, dilo; no la des por pasada.

## Frontend (detalle: `rules/frontend.md`)

- Stack fijo: React 19, Vite, TypeScript, antd 6, Tailwind 4, TanStack Query para datos del servidor (nunca estado propio), SignalR, dayjs, vitest + Testing Library, msw para la red (nunca espiar `fetch`), ESLint y typecheck.
- Scripts: `dev`, `build` (`tsc -b && vite build`), `test` (`vitest run`), `coverage`, `lint`, `typecheck` (`tsc -b --noEmit`), `doctor` (`react-doctor . --no-telemetry --no-supply-chain --verbose`).
- Terminado: pasan `npm run doctor`, `lint`, `typecheck` y `test`, y el código nuevo tiene al menos 70% de cobertura de líneas.
- antd manda en componentes; sus tokens solo con `ConfigProvider`. Nunca sobrescribas estilos internos de antd con Tailwind.
- Tailwind manda en layout, espaciado y composición. Revisa su preflight: reinicia estilos que antd da por sentados.
- Consulta componentes, props y tokens con el MCP de Ant Design (`mcp__antd__*`) antes de usarlos.
- Criterio web por defecto: https://github.com/GoogleChrome/modern-web-guidance.

## EF Core y .NET (detalle: `rules/efcore-dotnet.md`)

- Patrón Result en la capa de servicio: `Result<T>` / `Result` como `readonly struct`, con error `None`, `NotFound`, `Conflict`, `Forbidden`, `Unauthorized`, `Validation`, `Failure`.
- Los repositorios devuelven `null` si no encuentran; el servicio lo envuelve en un Result.
- UnitOfWork para operaciones atómicas sobre varios objetos.
- Borrado: sin referencias, se borra de verdad; con alguna referencia, solo `IsActive = false`.
- Pagina y filtra en la base de datos. Nunca `ToListAsync` y luego filtrar o paginar en memoria.
- Todo ordenamiento termina con `.ThenBy(x => x.Id)`.
- No leas con `AsNoTracking` y luego hagas `Update` sin soltar la instancia ya rastreada.

## API, errores y logging (detalle: `rules/api-errores-logging.md`)

- Solo GET y POST. Modificar: `POST /{id}/update`. Desactivar: `POST /{id}/deactivate`. Borrar: `POST /{id}/delete`.
- `POST /{id}/delete` con referencias responde 409 y no desactiva por su cuenta.
- Result a HTTP: NotFound 404, Conflict 409, Validation 400, Forbidden 403, Unauthorized 401, Failure 500.
- Todo error con `ProblemDetails`. En un 500, el detalle interno va solo al log. Validación: `ValidationProblemDetails` agrupado por campo.
- Serilog en todos los proyectos. `X-Correlation-Id`: respétalo o genéralo, devuélvelo siempre y ponlo en cada línea de log de la petición.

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
