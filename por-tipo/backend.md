---
paths:
  - "**/*.{cs,csproj,sln,slnx,props,targets}"
---
# Reglas de backend de K3D (C# y .NET)

## Método ub-mode de Uncle Bob (detalle: `rules/metodo-ub-mode.md`)

- Primero que funcione: escribe la prueba que falla y haz el cambio más pequeño que la pase. Luego que quede bien: puertas de calidad y refactor sin cambiar el comportamiento.
- Reproduce el error y corrige la causa, no el síntoma.
- Prueba el comportamiento que ve quien llama, no la implementación.
- Valida los datos donde entran. Quita complejidad y código muerto antes de agregar.
- Aplica a lo que tocas; no reescribas código viejo solo por esto.
- En un cambio grande, usa además el skill `/ub-mode` si está instalado, pero sin empujar a `main`.

## Puertas de calidad en C# (detalle: `rules/puertas-calidad-csharp.md`)

- Crapper: ningún método con CRAP 10 o más. Mide con `dotnet test --collect:"XPlat Code Coverage"` y `python3 tools/gates/crap.py 5000`. Si pasa, agrega pruebas o simplifica; nunca subas el umbral.
- Dryer: `jscpd src --format csharp`, comparando contra `origin/<rama base>` (normalmente `origin/main`). Solo fallan los duplicados que tocan archivos cambiados en la rama; los viejos son deuda y no bloquean.
- Mutator: Stryker.NET con la configuración de `tools/gates/`, **siempre** con `dotnet stryker --concurrency 8`.
- Mutation score mínimo de 80% en el código nuevo. Justifica cada mutante sobreviviente en el resumen de la tarea.
- Dónde Stryker no puede correr, o un módulo con puertas propias, se declara en el `CLAUDE.md` del proyecto.
- Reporta el resultado de cada puerta. Si no se pudo correr, dilo; no la des por pasada.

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
