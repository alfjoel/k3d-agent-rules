# Reglas compartidas de K3D (versión condensada para Cursor)

Estas reglas aplican a todos los proyectos K3D. Lo específico de un proyecto, y cualquier excepción, va en el `CLAUDE.md` de ese proyecto; si ahí se declara una excepción explícita, manda la del proyecto.
Este archivo condensa `.claude/rules/*.md`. Si cambias una regla, cámbiala en los dos lugares.

## Puertas de calidad en C#

Las puertas hacen verificable el trabajo, no solo plausible. Mismos umbrales para todos.

- **Crapper:** ningún método con CRAP 10 o más. Si pasa, agrega pruebas o simplifica; no subas el umbral.
  ```bash
  dotnet test --collect:"XPlat Code Coverage"
  python3 tools/gates/crap.py 5000
  ```
- **Dryer:** sin bloques duplicados nuevos: `jscpd src --format csharp`.
- **Mutator:** mata los sobrevivientes con Stryker.NET (configuración en `tools/gates/`).
- Corre Stryker **siempre con concurrencia limitada**, por ejemplo a la mitad de los núcleos: `dotnet stryker --concurrency $(( $(nproc) / 2 ))`. Sin límite satura el trabajador y el despachador corta la tarea.
- Dónde Stryker no puede correr, o un módulo con puertas propias, se declara en el `CLAUDE.md` del proyecto.

## Frontend

- Stack base de toda página nueva, que no se reabre: React 19, Vite, TypeScript, antd 6, Tailwind 4, TanStack Query para datos del servidor (nunca estado propio para eso), SignalR para tiempo real, dayjs para fechas, vitest + Testing Library para pruebas, msw para simular la red (nunca espiar `fetch`), ESLint y typecheck.
- Scripts: `dev`, `build` (`tsc -b && vite build`), `test` (`vitest run`), `coverage`, `lint`, `typecheck` (`tsc -b --noEmit`), `doctor` (`react-doctor . --no-telemetry --no-supply-chain --verbose`).
- Definición de terminado: pasan `npm run doctor`, `npm run lint`, `npm run typecheck` y `npm run test`.
- antd manda en los componentes; sus tokens se cambian solo con `ConfigProvider`. Nunca sobrescribas estilos internos de antd con clases de Tailwind.
- Tailwind manda en el layout, el espaciado y la composición. Revisa el preflight de Tailwind: reinicia estilos base que antd da por sentados.
- Consulta componentes, props y tokens con el MCP de Ant Design (`mcp__antd__*`) antes de usarlos; no los supongas.
- Criterio por defecto para la web: https://github.com/GoogleChrome/modern-web-guidance.

## EF Core y .NET

- Patrón Result en vez de excepciones para la lógica de negocio: `Result<T>` / `Result` con enum de error `None`, `NotFound`, `Conflict`, `Forbidden`, `Unauthorized`, `Validation`, `Failure`. Defínelos como `readonly struct`. Úsalos solo en la capa de servicio.
- Los repositorios devuelven `null` si no encuentran; el servicio lo envuelve en un Result con su significado.
- UnitOfWork para operaciones que tocan varios objetos de forma atómica.
- Borrado: sin referencias en ninguna otra tabla, se borra de verdad. Con alguna referencia, solo `IsActive = false`.
- Pagina y filtra siempre en la base de datos. Nunca `ToListAsync` y luego filtrar o paginar en memoria.
- Todo ordenamiento termina con desempate por `Id` (`.ThenBy(x => x.Id)`).
- No leas con `AsNoTracking` y luego hagas `Update` sin soltar antes la instancia ya rastreada.

## API, errores y logging

- Solo GET y POST. Modificar: `POST /{id}/update`. Desactivar: `POST /{id}/deactivate`. Borrar de verdad: `POST /{id}/delete`.
- `POST /{id}/delete` con referencias responde 409 y no desactiva por su cuenta; desactivar lo decide quien llama.
- Result a HTTP: NotFound 404, Conflict 409, Validation 400, Forbidden 403, Unauthorized 401, Failure 500.
- Todo error responde con `ProblemDetails`. En un 500 nunca mandes el detalle interno al cliente: va solo al log.
- Serilog en todos los proyectos, con un id de correlación por petición.

## Ramas y commits

- Cada tarea en su propia rama. Nunca trabajes directo en `main`.
- Commits en Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- Nunca fusiones a `main`, nunca hagas force push. La fusión la revisa una persona.
- Si aprendiste algo no documentado, agrégalo a `docs/` del proyecto en la misma rama del cambio.
