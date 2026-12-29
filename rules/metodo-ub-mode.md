# Método ub-mode (Uncle Bob) en el backend

Adaptado de https://github.com/unclebob/ub-mode. Sus herramientas `crapper`, `dryer` y `mutator` no leen C#: sus equivalentes y umbrales están en `puertas-calidad-csharp.md`.

## Primero que funcione

- Define la forma de los datos antes de escribir la lógica.
- Escribe la prueba que falla antes de cambiar el código, y comprueba que falla por la razón esperada.
- Haz el cambio más pequeño que la pase. Si una prueba honesta no es práctica, no escribas una mala: dilo en el resumen.
- Quita complejidad antes de agregar.
- Valida los datos donde entran; adentro, confía en ellos. Deja la lógica de negocio en funciones puras.
- Repetir una operación, o retomarla tras una caída, debe dejar el mismo estado.

## Luego que quede bien

- Reproduce el error y corrige la causa. Una guarda que solo esconde la falla no es un arreglo.
- Prueba el comportamiento que ve quien llama, no la implementación.
- Pasa las puertas de calidad, cubre lo que no está cubierto y borra el código muerto que tu cambio deje.
- Al refactorizar, fija primero el comportamiento con pruebas y demuestra que no cambió.

## Diferencia con el original

- ub-mode termina empujando a la rama principal. En K3D no: manda `ramas-commits.md`.
- Aplica al código que tocas. El código viejo no se reescribe solo para cumplirlo.
