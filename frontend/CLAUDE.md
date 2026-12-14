# frontend/

React 18 + TypeScript (strict) + Vite. One app: `src/capture/` (recorder) and `src/review/` (review/sign).

## Commands
`npm run dev` · `npm run check` (tsc + eslint + prettier) · `npm test` (Vitest) · `npm run e2e` (Playwright) · `npm run gen:types`

## Conventions
- API types are generated from backend contracts (`npm run gen:types`). Never hand-write them.
- Server data: TanStack Query. UI state: `useState`; Zustand only for state shared across pages.
- Widgets: `src/widgets/<Name>.tsx`, controlled, typed by `WidgetProps` in `src/widgets/types.ts`, no network calls.
- Audio buffer: IndexedDB via `idb`, encrypted before write, deleted after server ack.
- Styling: CSS modules. No UI kit unless approved.
- Every action works by keyboard; each page has an axe test.
