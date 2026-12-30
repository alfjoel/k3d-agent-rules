# Reglas compartidas de K3D (versión condensada para Cursor)

Estas reglas aplican a todos los proyectos K3D. Lo específico de un proyecto, y cualquier excepción, va en el `CLAUDE.md` de ese proyecto; si ahí se declara una excepción explícita, manda la del proyecto.
Este archivo condensa `rules/*.md`. Si cambias una regla, cámbiala en `rules/`, en su resumen (`CLAUDE.md` o `por-tipo/`) y aquí.

## Método ub-mode de Uncle Bob (backend)

- Primero que funcione: escribe la prueba que falla y haz el cambio más pequeño que la pase. Luego que quede bien: puertas de calidad y refactor sin cambiar el comportamiento.
- Reproduce el error y corrige la causa, no el síntoma.
- Prueba el comportamiento que ve quien llama, no la implementación.
- Valida los datos donde entran. Quita complejidad y código muerto antes de agregar.
- Aplica a lo que tocas; no reescribas código viejo solo por esto.
- En un cambio grande, usa además el skill `/ub-mode` si está instalado, pero sin empujar a `main`.

## Puertas de calidad en C#

Las puertas hacen verificable el trabajo, no solo plausible. Mismos umbrales para todos.

- **Crapper:** ningún método con CRAP 10 o más. Si pasa, agrega pruebas o simplifica; no subas el umbral.
  ```bash
  dotnet test --collect:"XPlat Code Coverage"
  python3 tools/gates/crap.py 5000
  ```
- **Dryer:** `jscpd src --format csharp`, comparando contra `origin/<rama base>` (normalmente `origin/main`). Solo fallan los duplicados que tocan archivos cambiados en la rama; los viejos son deuda y no bloquean.
- **Mutator:** Stryker.NET con la configuración de `tools/gates/`, **siempre** con `dotnet stryker --concurrency 8`. Sin ese límite satura el trabajador y el despachador corta la tarea.
- Mutation score mínimo de 80% en el código nuevo. Justifica cada mutante sobreviviente en el resumen de la tarea: equivalente, o no vale la pena cubrirlo y por qué.
- Dónde Stryker no puede correr, o un módulo con puertas propias, se declara en el `CLAUDE.md` del proyecto.

## Frontend

- Stack base de toda página nueva, que no se reabre: React 19, Vite, TypeScript, antd 6, Tailwind 4, TanStack Query para datos del servidor (nunca estado propio para eso), SignalR para tiempo real, dayjs para fechas, vitest + Testing Library para pruebas, msw para simular la red (nunca espiar `fetch`), ESLint y typecheck.
- Scripts: `dev`, `build` (`tsc -b && vite build`), `test` (`vitest run`), `coverage`, `lint`, `typecheck` (`tsc -b --noEmit`), `doctor` (`react-doctor . --no-telemetry --no-supply-chain --verbose`).
- Definición de terminado: pasan `npm run doctor`, `npm run lint`, `npm run typecheck` y `npm run test`, y el código nuevo tiene al menos 70% de cobertura de líneas con `vitest run --coverage`.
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
- Errores de validación (400): `ValidationProblemDetails`, con los errores agrupados por campo.
- Serilog en todos los proyectos.
- Id de correlación en la cabecera `X-Correlation-Id`: si la petición la trae, respétala; si no, genérala. Devuélvela siempre en la respuesta y inclúyela en cada línea de log de esa petición.

## Ramas y commits

- Empieza toda tarea con `git fetch origin` y parte de `origin/main` (o de la rama base del proyecto).
- Trabaja en la rama que te asigna el trabajador (hoy `agenthub/<id de tarea>`). No crees ni renombres ramas. Nunca trabajes directo en `main`.
- Commits en Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`); asunto de máximo 72 caracteres, en imperativo.
- Nunca fusiones a `main`, nunca hagas force push. La fusión la revisa una persona.

## Banco de conocimiento

- Al terminar una tarea, si aprendiste algo que no estaba documentado, agrégalo en la misma rama del cambio, para que se revise en el mismo pull request.
- El `CLAUDE.md` de cada proyecto es corto y funciona como índice. El detalle va en `docs/`, por módulo, y se abre solo cuando se trabaja en ese módulo.
- Corrige en vez de agregar: si algo ya está escrito y cambió, reemplaza esa línea; no añadas otra al final.
- Cada cierto tiempo (por ejemplo, una vez al mes por proyecto) se hace una tarea de poda que quita lo obsoleto y lo repetido.
- Lo que cruza proyectos no va en `docs/` de un proyecto: va en el contrato del servicio (`INTEGRATION.md`, OpenAPI) o en este repo de reglas.
