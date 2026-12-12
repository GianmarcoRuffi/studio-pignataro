# Repository Guidelines

## Manutenzione obbligatoria

Leggi questo file prima di intervenire. Ogni modifica deve aggiornare anche
`AGENTS.md`: allinea le indicazioni oppure registra l'intervento in «Ultimo
aggiornamento». Elimina il superato, evita changelog cumulativi e aggiorna
`PROJECT_CONTEXT.md` se cambiano i comportamenti.

## Architettura e contenuti

Portfolio italiano dello Studio Architetto Gianluca Pignataro: Next.js 16 App
Router, React 19.3, TypeScript, Sass, Tailwind CSS 4, contenuti locali.

- Prima di cambiare UI, contenuti, localizzazione, immagini, caricamento,
  consenso o navigazione, leggi le sezioni pertinenti di `PROJECT_CONTEXT.md`;
  preserva requisiti visivi/comportamentali, lightbox, accessibilità, splash e
  consenso.
- `src/data/projectsData.ts` alimenta slider, elenco, `/projects/[slug]`,
  metadati e `generateStaticParams`: conserva gli slug case-sensitive.
  `invisible` filtra l'elenco, non la generazione del dettaglio.
- `src/locales/it.json` e `en.json` contengono UI, editoriale, accessibilità e
  SEO con struttura/segnaposto identici. Mantieni URL italiani, `/en` inglese,
  lingua nei link e alternanze SEO. Lingua/percorsi: `src/locales/index.ts`,
  `src/proxy.ts`, `LocaleProvider`; `data.ts` sono adattatori. Condividi
  contatti da `src/data/contactsData.ts` e tipi da `src/models/models.ts`.
- Asset in `public/`; `src/utils/imageUtils.ts` genera percorsi numerati:
  verifica nomi, quantità e file. Usa `src/constants/index.ts`,
  `src/utils/metadata.ts` e `src/components/StructuredData/` per costanti,
  metadati e JSON-LD.
- Pagine interne: `main.layout-content` + Lenis; usa `src/utils/scroll.ts`,
  rispetta `prefers-reduced-motion` e abilita i figli di
  `src/components/OptionalScripts/` solo con consenso `accepted`.

## Comandi e verifiche

Node.js 26 LTS (`.nvmrc`, `engines.node: "26.x"`), npm e `package-lock.json`:
stessa major nel lockfile e su Vercel, mai `>=26`; tipi Node sulla major 26,
CLI Vercel sulla linea 65.

- Comandi: `npm ci`, `npm run dev`, `npm run build`, `npm start`,
  `npm run lint`, `npm run type-check`, `npm run format:check`;
  `npm run format` riscrive i file formattabili.
- E2E: `npm run playwright:install`, `npm run test:e2e` oppure
  `npm run test:e2e -- -g "homepage keeps the hero slider visible"`.
  Playwright usa build/server sulla porta 3100. Per sole modifiche documentali
  verifica percorsi, comandi e formattazione.
- `staging` genera Preview `noindex`, `master` Production indicizzabile;
  flusso/alias/deploy facoltativo: `DEPLOYMENT.md`.

`tsconfig.json` esclude soltanto `.next/dev/types/validator.ts`, generato da
`next dev` con import e tipi inutilizzati incompatibili con `noUnusedLocals`;
mantieni controlli strict e validatore di produzione.

## Convenzioni e riferimenti

TypeScript strict vieta variabili/parametri inutilizzati. ESLint: Next Core Web
Vitals; Prettier: due spazi, doppi apici, punto e virgola, LF, 80 colonne.
Usa PascalCase, SCSS Modules e import relativi; commit inglesi, di norma
`feat:`, `fix:` o `refactor:`.

Test E2E: `tests/e2e/{review-regressions,review-loading,monograph,gallery-layout,
mobile-lightbox}.spec.ts`. `CODE_REVIEW.md` è storico; `SEO.md` è il piano,
`SEO-AUDIT.md` l'audit storico.

Override `tar`: linea 7, patch >=7.5.22. L'audit del 16 novembre 2026 non
segnalava problemi in produzione ma vulnerabilità transitive dev: ripeti
`npm audit`; non usare `npm audit fix --force` senza verificare le versioni.

## Ultimo aggiornamento

2026-12-12: aggiornato `package-lock.json` con `npm update` e riallineato con
`npm install`; verificati lint, tipi, formattazione, build e 91 test E2E.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
