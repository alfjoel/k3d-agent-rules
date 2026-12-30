---
paths:
  - "**/*.{ts,tsx,js,jsx,css,scss}"
  - "**/package.json"
  - "**/index.html"
---
# Reglas de frontend web de K3D

## Frontend (detalle: `rules/frontend.md`)

- Stack fijo: React 19, Vite, TypeScript, antd 6, Tailwind 4, TanStack Query para datos del servidor (nunca estado propio), SignalR, dayjs, vitest + Testing Library, msw para la red (nunca espiar `fetch`), ESLint y typecheck.
- Scripts: `dev`, `build` (`tsc -b && vite build`), `test` (`vitest run`), `coverage`, `lint`, `typecheck` (`tsc -b --noEmit`), `doctor` (`react-doctor . --no-telemetry --no-supply-chain --verbose`).
- Terminado: pasan `npm run doctor`, `lint`, `typecheck` y `test`, y el código nuevo tiene al menos 70% de cobertura de líneas.
- antd manda en componentes; sus tokens solo con `ConfigProvider`. Nunca sobrescribas estilos internos de antd con Tailwind.
- Tailwind manda en layout, espaciado y composición. Revisa su preflight: reinicia estilos que antd da por sentados.
- Consulta componentes, props y tokens con el MCP de Ant Design (`mcp__antd__*`) antes de usarlos.
- Criterio web por defecto: https://github.com/GoogleChrome/modern-web-guidance.
