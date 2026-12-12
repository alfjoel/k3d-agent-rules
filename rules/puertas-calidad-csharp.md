# Puertas de calidad en C#

Las puertas hacen verificable el trabajo, no solo plausible. Los umbrales son los mismos para todos los proyectos.
Una excepción solo vale si está declarada en el `CLAUDE.md` del proyecto.

## Crapper: complejidad contra cobertura

- Ningún método puede tener CRAP 10 o más.
- Mídelo así:
  ```bash
  dotnet test --collect:"XPlat Code Coverage"
  python3 tools/gates/crap.py 5000
  ```
- Si un método pasa el umbral, agrega pruebas o simplifícalo.
- Nunca subas el umbral para que la puerta pase.

## Dryer: duplicación

- Corre `jscpd src --format csharp`.
- Compara contra la rama base del proyecto en el remoto: `origin/<rama base>`, normalmente `origin/main`. Corre `git fetch origin` antes.
- Solo fallan los duplicados que tocan archivos cambiados en la rama (`git diff --name-only origin/<rama base>...HEAD`).
- Los duplicados viejos en archivos que no tocaste son deuda: no bloquean la tarea.
- Si tu cambio crea un duplicado, extráelo a un método o tipo compartido antes de terminar.

## Mutator: pruebas de mutación

- Usa Stryker.NET con la configuración de `tools/gates/`.
- Córrelo **siempre** con `dotnet stryker --concurrency 8`. Sin ese límite satura el trabajador y el despachador corta la tarea.
- El mutation score del código nuevo debe ser al menos 80%.
- Justifica cada mutante sobreviviente en el resumen de la tarea: es equivalente, o no vale la pena cubrirlo y por qué.
- Si la tarea dice explícitamente que no corras Stryker, no lo corras y dilo en el resumen.

## Excepciones

- Dónde Stryker no puede correr se declara en el `CLAUDE.md` del proyecto.
- Un módulo con puertas propias las declara en el `CLAUDE.md` del proyecto.
- Sin declaración explícita, aplican los umbrales de este archivo.

## Al terminar

- Reporta en el resumen de la tarea el resultado de cada puerta que corriste.
- Si una puerta no se pudo correr, dilo y explica por qué. No la des por pasada.
