# Frontend

## Stack base

El stack de toda página nueva es fijo y no se reabre en cada tarea:

- React 19, Vite y TypeScript.
- antd 6 para componentes.
- Tailwind 4 para layout, espaciado y composición.
- TanStack Query para todo dato que viene del servidor. Nunca guardes datos del servidor en estado propio (`useState`, contexto, store).
- SignalR para tiempo real.
- dayjs para fechas.
- vitest + Testing Library para pruebas.
- msw para simular la red. Nunca espíes ni sustituyas `fetch` a mano.
- ESLint y typecheck.

## Scripts obligatorios en `package.json`

- `dev`
- `build`: `tsc -b && vite build`
- `test`: `vitest run`
- `coverage`
- `lint`
- `typecheck`: `tsc -b --noEmit`
- `doctor`: `react-doctor . --no-telemetry --no-supply-chain --verbose`

## Definición de terminado

Una tarea de frontend está terminada solo si:

- Pasa `npm run doctor`.
- Pasa `npm run lint`.
- Pasa `npm run typecheck`.
- Pasa `npm run test`.
- El código nuevo tiene al menos 70% de cobertura de líneas con `vitest run --coverage`.

## antd y Tailwind

- antd manda en los componentes. Cambia sus tokens solo con `ConfigProvider`.
- Nunca sobrescribas estilos internos de antd con clases de Tailwind.
- Tailwind manda en el layout, el espaciado y la composición.
- Revisa el preflight de Tailwind: reinicia estilos base que antd da por sentados. Si algo de antd se ve roto, revisa el preflight primero.
- Consulta componentes, props y tokens con el MCP de Ant Design (`mcp__antd__*`) antes de usarlos. No los supongas de memoria.

## Criterio web

- El criterio por defecto para decisiones web es https://github.com/GoogleChrome/modern-web-guidance.
