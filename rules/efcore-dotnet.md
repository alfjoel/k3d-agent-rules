# EF Core y .NET

## Patrón Result

- Usa el patrón Result en vez de excepciones para la lógica de negocio.
- Tipos: `Result<T>` y `Result`, con un enum de error: `None`, `NotFound`, `Conflict`, `Forbidden`, `Unauthorized`, `Validation`, `Failure`.
- Define `Result<T>` y `Result` como `readonly struct`.
- Usa Result solo en la capa de servicio. Ni repositorios ni controladores lo construyen por su cuenta.
- Las excepciones quedan para fallas inesperadas (infraestructura, bugs), no para casos de negocio previstos.

## Repositorios y UnitOfWork

- Un repositorio devuelve `null` si no encuentra el objeto.
- El servicio envuelve ese `null` en un Result con su significado (normalmente `NotFound`).
- Usa UnitOfWork cuando una operación toca varios objetos y debe ser atómica.

## Borrado

- Si el registro no tiene referencias en ninguna otra tabla, bórralo de verdad.
- Si tiene alguna referencia, solo marca `IsActive = false`.
- Comprueba las referencias en la base de datos antes de decidir.

## Consultas, paginación y orden

- Pagina y filtra siempre en la base de datos.
- Nunca hagas `ToListAsync` y luego filtres o pagines en memoria.
- Todo ordenamiento termina con desempate por `Id`: `.OrderBy(...).ThenBy(x => x.Id)`.

## Tracking

- No leas con `AsNoTracking` y luego hagas `Update` sin soltar antes la instancia que el contexto ya rastrea.
- Si vas a modificar, lee con tracking y guarda; o suelta la instancia rastreada (`Entry(x).State = EntityState.Detached`) antes del `Update`.
