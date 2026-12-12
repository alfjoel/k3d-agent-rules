# API, errores y logging

## Verbos y rutas

- Usa solo GET y POST.
- Leer: `GET`.
- Crear: `POST`.
- Modificar: `POST /{id}/update`.
- Desactivar: `POST /{id}/deactivate`.
- Borrar de verdad: `POST /{id}/delete`.
- Si `POST /{id}/delete` encuentra referencias, responde 409 y no desactiva por su cuenta. Desactivar lo decide quien llama.

## De Result a HTTP

- `NotFound` → 404.
- `Conflict` → 409.
- `Validation` → 400.
- `Forbidden` → 403.
- `Unauthorized` → 401.
- `Failure` → 500.

## Respuestas de error

- Todo error responde con `ProblemDetails`.
- En un 500 nunca mandes el detalle interno (mensaje de excepción, stack, SQL) al cliente. Ese detalle va solo al log.
- Los errores de validación (400) responden con `ValidationProblemDetails`, con los errores agrupados por campo.

## Logging

- Usa Serilog en todos los proyectos.
- El id de correlación viaja en la cabecera `X-Correlation-Id`.
- Si la petición trae `X-Correlation-Id`, respétalo. Si no, genera uno.
- Devuelve siempre `X-Correlation-Id` en la respuesta.
- Incluye el id de correlación en cada línea de log de esa petición.
