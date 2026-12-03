# Comportamenti e dettagli del progetto

Consulta le sezioni pertinenti prima di modificare interfaccia, contenuti,
localizzazione, immagini, caricamento, consenso o navigazione. Questi requisiti
integrano `AGENTS.md` e vanno mantenuti allineati al codice.

## Sistema visivo e gallerie

Il sistema visivo «Monografia contemporanea» usa token condivisi in
`globals.scss`; Progetti, Pubblicazioni, bio e Contatti condividono il margine
iniziale compatto `--space-page-start` (`clamp(1.5rem, 3vw, 3.5rem)`), separato
dalla distanza fra sezioni. I caratteri sono Century Gothic per navigazione e
didascalie e Source Serif 4 locale (con licenza OFL in `src/app/fonts`) per
titoli e testi editoriali. L'elenco progetti usa due colonne uguali allineate,
una sotto 769 px, copertine 3:2 e didascalie con filetto inferiore.

Le gallerie mantengono righe giustificate, gap di 16 px e blocchi indipendenti
di sei immagini; ogni foto dei dettagli, apertura compresa, ha una cornice
grigia interna di 1 px con il token `--color-photo-border`, senza modificare la
geometria. La prima foto di ogni galleria corrisponde alla copertina del
carosello, senza duplicati nella sequenza.

Ogni dettaglio apre con questa stessa foto a tutta larghezza, non cliccabile,
con due chevron sovrapposti che seguono la navigazione ciclica
precedente/successivo in fondo alla pagina, con etichette e nomi sotto le
frecce, entrambi visibili solo su hover o focus da tastiera. Il dettaglio non
mostra breadcrumb né il relativo spazio; la sequenza sottostante conserva tutte
le foto, inclusa la prima, con lightbox. La foto di apertura usa un’altezza
responsive condivisa con l’introduzione tramite `--project-hero-height`, con
minimo 280 px e spazio riservato ai testi; il blocco con titolo, descrizione,
link e crediti completa almeno l’altezza visibile della pagina, con maggiore
respiro sotto i testi, così la galleria inizia dopo la prima schermata; rispetta
`imageFit` e `imagePosition` del progetto e, con `contain`, riempie lo sfondo
con la stessa immagine sfocata e scurita del carosello.

Il ritratto della biografia mantiene il punto focale a sinistra; tutte le
pubblicazioni, monografia compresa, usano colonne 32/68 e riquadri 16:9 con
immagini intere centrate.

## Localizzazione e contenuti

Tutti i testi UI, editoriali, accessibili e SEO sono centralizzati in
`src/locales/it.json` ed `en.json`, con stessa struttura e segnaposto nominati.
`src/locales/index.ts` espone tipi, `formatMessage` e helper dei percorsi. Le
pagine italiane mantengono gli URL originali; quelle inglesi usano `/en`.
`src/proxy.ts` determina la lingua dal percorso e sovrascrive l’header interno;
layout e metadati sono renderizzati per richiesta con `getServerMessages`,
mentre i componenti client usano `LocaleProvider`. I dati editoriali espongono
factory per dizionario e conservano gli export italiani compatibili. Il
selettore `IT / EN`, dopo «Contatti» su desktop e sotto l’ultima voce nel
pannello fino a 1024 px, mostra la lingua corrente sottolineata e non
cliccabile; l’altra apre la stessa pagina con ricaricamento completo e tooltip
«English Version»/«Versione Italiana», disponibile anche da tastiera e su
mobile. Tutti i link interni conservano la lingua; canonical, hreflang e sitemap
includono entrambe le versioni. Nessun cookie o rilevamento automatico della
lingua. I moduli `data.ts` restano adattatori; URL, percorsi, identificatori e
date editoriali restano tecnici. I contatti condivisi sono in
`src/data/contactsData.ts`, i tipi in `src/models/models.ts`. Nella pagina
Contatti i social sono loghi SVG cliccabili con nomi accessibili localizzati.

Preservare le sei immagini Tangex Corp. (copertina condivisa con la prima foto
della galleria), il ritaglio esclusivamente mobile del carousel per Via Asti,
Via Canonico Sanna, Via Venturoli e Viale Regina Margherita, le modifiche Bio
IT/EN (Via Dante, link Harley & Dikkinson, rimozione De Bonis) e la rimozione
degli indici e paragrafi SEO visibili duplicati.

## Logo e metadati

`src/constants/index.ts` centralizza URL, loghi, breakpoint e tempi di
caricamento. Il logo principale e il suo sfondo chiaro sono usati da header,
splash e schermata di caricamento indipendentemente dal tema del dispositivo; il
file del logo scuro resta disponibile ma non è selezionato. I layout e
`src/utils/metadata.ts` gestiscono i metadati; `StructuredData` produce JSON-LD.

## Layout, navigazione e caricamento

Il layout radice coordina splash, header, footer e consenso cookie. Lo splash
viene valutato soltanto all’ingresso iniziale dalla homepage, una volta per
sessione: i contenuti restano nascosti fino alla decisione e non viene
riproposto tornando alla home con la navigazione interna. L’header delle pagine
interne passa da 88 a 76 px oltre 64 px di scroll e torna normale sotto 24 px,
sincronizzando logo e spazio della pagina in 250 ms; homepage sempre a 88 px e
movimento ridotto rispettato. Foto di apertura e introduzione dei dettagli
progetto usano l’altezza estesa stabile `--header-height-expanded`, così la
compattazione dell’header non ridimensiona i contenuti durante lo scroll. Le
pagine interne scorrono in `main.layout-content`, con `[data-scroll-content]` e
Lenis; la homepage ospita lo slider senza scorrimento. Usa `src/utils/scroll.ts`
per le operazioni di scroll e rispetta `prefers-reduced-motion`.

Gallerie e schede combinano precaricamento, skeleton e caricamento incrementale;
conserva le durate minime definite in `LOADING`. `OptionalScripts` abilita i
figli solo con consenso `accepted`, usando `cookie-consent` e l'evento
`cookie-consent-change`.

Le preferenze cookie attendono la chiusura di un'altra modale. Bio e Contatti
seguono il caricamento della foto ottimizzata senza scaricare l'originale. I
precaricamenti terminano entro 5 secondi e i completamenti obsoleti vengono
ignorati. Regressioni in `tests/e2e/review-loading.spec.ts`.

## Consenso e footer

`src/utils/consent.ts` e `useCookieConsent` condividono una preferenza valida
per 365 giorni; senza data valida il consenso è assente. Il footer mantiene una
sola riga e omette indirizzo, telefoni, email e partita IVA su tutte le pagine.
Mostra soltanto copyright e «Preferenze cookie»: su desktop rispettivamente a
sinistra e a destra, sotto 769 px centrati. I link Privacy Policy e Cookie
Policy nella modale delle preferenze usano la navigazione interna nella stessa
scheda, in entrambe le lingue: chiudono subito la modale senza modificare il
consenso né ricaricare il documento. I recapiti restano nella pagina Contatti e
nelle informative. La mappa Google passa da `OptionalScripts` e viene rimossa
alla revoca.

## Modali e lightbox

`useModalAccessibility` gestisce focus, Escape, isolamento con `inert` e blocco
dello scroll interno/Lenis per lightbox, menu e banner. La lightbox usa un
portal nel body; finestra, foto, contatore e controlli hanno spigoli retti e
colori coerenti con il carosello. Chevron e X condividono dimensioni e stile,
con bersagli di almeno 44 px su mobile; le foto conservano i colori originali.
La navigazione delle foto progetto conserva l’immagine precedente durante il
caricamento e usa una dissolvenza di 300 ms; il messaggio di caricamento compare
soltanto dopo `UI_TIMINGS.lightbox.loadingIndicatorDelay` (300 ms), rispettando
il movimento ridotto. Su mobile, le foto di progetti e pubblicazioni sfruttano
lo spazio disponibile tra i comandi, mantengono le proporzioni e supportano lo
zoom con tocco o pinch. La foto ingrandita scorre con il trascinamento e il
passaggio a un’altra foto ripristina l’adattamento iniziale. Su desktop le
immagini delle pubblicazioni si ingrandiscono fino alla risoluzione originale
con clic o Invio/Spazio, con scorrimento interno; la X ed Escape chiudono
ripristinando il focus sulla copertina. I collegamenti agli articoli restano
esterni.

Usa `src/utils/storage.ts` per lo storage di sessione, con fallback in
memoria. Le date editoriali delle informative sono esplicite nei rispettivi
`data.ts`.

## Carosello della homepage

Il carosello della homepage non mostra attualmente il nome del progetto né la
freccia diagonale in basso a sinistra; conserva il contatore a destra, i chevron
laterali e il collegamento sulla foto. Lo slider carica soltanto la slide attiva
e le due adiacenti; slider e galleria usano immagini responsive ottimizzate,
preservando il GIF animato. I test mobile misurano anche i byte delle copertine.
