# Repository Guidelines

## Manutenzione obbligatoria

Leggi questo file prima di intervenire. A ogni modifica del progetto, aggiorna
`AGENTS.md` nello stesso intervento: allinea le indicazioni oppure registra
l'intervento in «Ultimo aggiornamento». Elimina le informazioni superate; evita
un changelog cumulativo. Mantieni allineato anche `PROJECT_CONTEXT.md` quando
cambiano i comportamenti descritti.

## Architettura e contenuti

Portfolio italiano dello Studio Architetto Gianluca Pignataro: Next.js 16 App
Router, React 19.3, TypeScript, Sass e Tailwind CSS 4, con contenuti locali.

- Prima di modificare interfaccia, contenuti, localizzazione, immagini,
  caricamento, consenso o navigazione, leggi le sezioni pertinenti di
  `PROJECT_CONTEXT.md`: contiene i requisiti visivi e di comportamento da
  preservare, comprese lightbox, accessibilità, splash e consenso.
- `src/data/projectsData.ts` alimenta slider, elenco e dettagli
  `/projects/[slug]`, metadati e `generateStaticParams`. Mantieni gli slug
  esistenti, sensibili alle maiuscole; `invisible` filtra l'elenco ma non
  impedisce la generazione del dettaglio.
- Testi UI, editoriali, accessibili e SEO sono in `src/locales/it.json` ed
  `en.json`, con stessa struttura e segnaposto nominati. Gli URL italiani
  restano invariati, gli inglesi usano `/en`: conserva la lingua nei link e
  nelle alternanze SEO. `src/locales/index.ts`, `src/proxy.ts` e
  `LocaleProvider` gestiscono lingua e percorsi; i `data.ts` sono adattatori.
  Contatti condivisi in `src/data/contactsData.ts`, tipi in
  `src/models/models.ts`.
- Immagini in `public/`; `src/utils/imageUtils.ts` genera anche percorsi
  numerati. Verifica nomi, quantità dichiarate e file. Costanti in
  `src/constants/index.ts`, metadati in `src/utils/metadata.ts` e JSON-LD in
  `StructuredData`.
- Le pagine interne scorrono in `main.layout-content` con Lenis; usa
  `src/utils/scroll.ts` e rispetta `prefers-reduced-motion`. `OptionalScripts`
  abilita i figli solo con consenso `accepted`.

## Comandi e verifiche

Usa Node.js 26 LTS (`.nvmrc` e `engines.node: "26.x"`) e npm con
`package-lock.json`. Mantieni la stessa major nel lockfile e su Vercel; non
usare `>=26`. I tipi Node seguono la major 26; la CLI Vercel è sulla linea 65.

- `npm ci`; `npm run dev`; `npm run build`; `npm start`.
- `npm run lint`; `npm run type-check`; `npm run format:check`;
  `npm run format` riscrive i file formattabili.
- `npm run playwright:install`; `npm run test:e2e`; test singolo:
  `npm run test:e2e -- -g "homepage keeps the hero slider visible"`.
  Playwright avvia build e server sulla porta 3100. Per modifiche solo
  documentali verifica percorsi, comandi e formattazione.
- `staging` genera Preview con `noindex`; `master` è Production indicizzabile.
  Flusso, alias e deploy manuale facoltativo: `DEPLOYMENT.md`.

`tsconfig.json` esclude soltanto `.next/dev/types/validator.ts`, generato da
`next dev` con import e tipi inutilizzati incompatibili con `noUnusedLocals`;
i controlli strict e il validatore di produzione restano attivi.

## Convenzioni e riferimenti

TypeScript strict vieta variabili e parametri inutilizzati. ESLint usa Next Core
Web Vitals; Prettier impone due spazi, doppi apici, punto e virgola, LF e
larghezza 80. Segui PascalCase, SCSS Modules e import relativi esistenti. Commit
prevalentemente `feat:`, `fix:` e `refactor:`, in inglese.

Test: `tests/e2e/review-regressions.spec.ts`, `review-loading.spec.ts`,
`monograph.spec.ts`, `gallery-layout.spec.ts` e `mobile-lightbox.spec.ts`
(tutti in `tests/e2e/`). `CODE_REVIEW.md` riporta una review storica;
`SEO.md` contiene il piano SEO e `SEO-AUDIT.md` i risultati storici.

L'override di `tar` mantiene la linea 7 sulla patch 7.5.22 o successiva.
L'audit del 16 novembre 2026 non rilevava segnalazioni in produzione e rilevava
vulnerabilità transitive negli strumenti di sviluppo: ripetere `npm audit` per
dati correnti. Non usare `npm audit fix --force` senza verificarne le versioni.

## Ultimo aggiornamento

2026-12-03: aggiornato il titolo SEO italiano della homepage a «Studio
Architetto Gianluca Pignataro», anche per le condivisioni social.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
