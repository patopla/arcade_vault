# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Arcade Vault: plataforma para jugar online y competir por la mayor cantidad de puntos. Está en etapa inicial: `app/page.tsx` y `app/layout.tsx` siguen siendo el boilerplate de Create Next App (metadata y textos por defecto). El README (en español) indica que se trabaja con **Spec Driven Design** (comandos `/spec` y `/spec-impl`) usando las skills de `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`). Mantén el texto nuevo (UI, comentarios, docs) en español.

Es una carpeta dentro de un repo de ejercicios del curso de Claude Code (Devtalles); este subproyecto tiene su propio git, `package.json` y toolchain.

## Comandos

```bash
npm run dev     # servidor de desarrollo (http://localhost:3000)
npm run build   # build de producción
npm run start   # sirve el build
npm run lint    # eslint (flat config, sin argumentos)
npx tsc --noEmit  # chequeo de tipos
```

No hay suite de tests configurada.

## Next.js no estándar — leer antes de escribir código

Stack: Next.js 16.5 (App Router), React 19, Tailwind CSS 4 vía `@tailwindcss/turbopack`, TypeScript estricto, alias `@/*` → raíz del proyecto. `AGENTS.md` advierte que esta versión tiene cambios incompatibles respecto a lo que sabes: consulta la documentación en `node_modules/next/dist/docs/` antes de usar APIs de Next. `AGENTS.md` lo reescribe `next dev` automáticamente (no lo borres; si aparece modificado, es normal).

Particularidades de `next.config.ts` que afectan cómo se escribe el código:

- `cacheComponents: true` y `partialPrefetching: true`: modelo de Cache Components / PPR; el acceso a datos dinámicos y el caching se rigen por estas reglas, no por el modelo clásico de `fetch` cache.
- `turbopack.rules` procesa `*.css` con `@tailwindcss/turbopack` (Tailwind se importa con `@import "tailwindcss"` en `app/globals.css`, sin `tailwind.config`).
- `experimental.agentFeedback: true`: habilita el bloque de feedback en `AGENTS.md`.

Los layouts/páginas usan los tipos globales generados por Next (p. ej. `LayoutProps<"/">` en `app/layout.tsx`, sin importarlos); se generan en `.next/types`, así que corre `next dev` o `next build` si faltan.
