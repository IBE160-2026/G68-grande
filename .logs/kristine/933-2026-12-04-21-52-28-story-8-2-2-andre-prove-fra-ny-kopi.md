# Story 8.2.2: andre prøve fra en ny kopi

## 2026-12-04 kl. 21:52 — Kristine

### Oppgave
Kristine ville gjøre det som gjenstår av prosjektet: story 8.2.2, den andre prøven av README fra en ny kopi rett før levering, med både `git clone` og ZIP-fila. Den er viktig fordi sensor må kunne kjøre nettsiden. Underveis bestemte hun at hele steg-for-steg-lista hun fulgte, skal stå i README.

### Plan
- Planen fra 2. desember i `my-project/todo.md` (8.2.2) og retro 8 (tiltak 52). Egen branch `story-8-2-2-andre-prove` og PR.
- `git clone`: Claude i PowerShell, en tom mappe, uten `.env`, og uv med tomt mellomlager og tom mappe for Python (`UV_CACHE_DIR`, `UV_PYTHON_INSTALL_DIR`, `UV_PYTHON_PREFERENCE=only-managed`).
- ZIP: Kristine for hånd, etter en liste KI-en laget, og så på nytt etter den nye README-en.
- Rette README for alt hun lurte på, og føre resultatet inn i testplanen.

### Resultat
- **Prøve 2a (`git clone`): bestått.** uv lastet ned Python 3.14.7 selv. `git clone` tok 3 s og `uv sync` 15 s, og nettsiden svarte etter ca. 10 s. Søknaden med case 1 over HTTP ga 50 %, og Word og PDF ble lastet ned. 1 423 tester besto (104 s), og ruff fant ingen feil. Loggen ligger i `my-project/testkjoringer/8-2/ny-kopi-2.txt`.
- **Prøve 2b (ZIP): nettsiden virket, men README forutsatte for mye.** Kristine lurte på dette: at `.zip` og glidelåsen forsvant, at det skjedde forskjellige ting når hun dro og når hun trykket, at terminalen sto stille, hva `WARNING`, `Press CTRL+C to quit` og `Ctrl+C` betyr, og at testmodus vises først etter innloggingen. «Pakk ut alle» med stien som Windows foreslår, ga `G68-grande-main\G68-grande-main`. Andre gang, etter den nye README-en: «det fungerte hvertfall bra nå».
- **README, «Installasjon og oppstart», er skrevet om:**
  - en kort vei for erfarne og «Her er en detaljert gjennomgang steg for steg»
  - at alle kommandoene kan kopieres, og hvordan man ser at en kommando er ferdig
  - uv installeres før koden hentes, så terminalen står i riktig mappe
  - ZIP-fila bare fra Nedlastinger, med begge mappene
  - hva terminalen viser
  - nye steg 4 «Prøv nettsiden» (med «Lim inn tekst» og Notisblokk, og hvor filene havner) og 5 «Stopp nettsiden»
  - «Hvis noe går galt»
  - «Testbruker» før innstillingene
- **Testplanen:** prøve 2a og 2b, kriterium 7 bestått, og en merknad om rettingene i README. Prompt-loggen har fått rad 513.
- **Commits på branchen:** `f5a62e7`, `43c175f`, `9b1470a`, `b3ae23a` og `8984e0a`, pushet. [PR #57](https://github.com/IBE160-2026/G68-grande/pull/57) er laget med «Feil KI-en gjorde» og en kommentar om prøven hennes. CI kjørte da loggen ble skrevet.
- `deferred-work.md` (lokal, ikke i Git): de to 8.2.2-punktene har fått `resolved: 2026-12-04`.
- Prøvemappen `C:\prove-2` slettet Kristine selv. KI-en fikk ikke lov til å slette `C:\prove-3` (verktøyet stopper sletting rett under `C:\`).
- Løste punkter i `issues.md`: 8.2.2 (linje 198) og retro 8 ZIP/`git clone` (linje 207).
- **Etter flettingen:** Kristine flettet PR #57 (`a4e7f9d`), og CI på main var grønn. `8-2`, `epic-8` og retro-8-tiltak 52 er satt til done i sprint-status (begge kopiene), og 8.2.2 er krysset av i `todo.md` (`8259c73`). Branchen er slettet lokalt, og Kristine slettet den på GitHub. Alle epicene er nå ferdige.
- **Spørsmål etterpå:** KI-en forklarte at `git clone` og ZIP er to måter å hente koden på, at nettsiden bare kjører lokalt (Claude Console er for API-nøkkelen og taket på 250 kr, ikke for å legge nettsiden på nett), og at ZIP-veien bare trenger uv. Kristine valgte å legge til en setning i README om Windows 10, der «Åpne i Terminal» ikke finnes: Shift + høyreklikk og «Åpne PowerShell-vindu her» (`7403be8`, rett på main).

- **Sluttsjekk av repoet (Kristine spurte om retro 8 og om alt ligger riktig):**
  - Ingen ekte nøkler i historikken (bare den falske `sk-ant-hemmelig-testnokkel` i en test), ingen `.env`, `venv` eller database i Git, bare fire filer i roten, ingen åpne PR-er, issues eller brancher, og CI er grønn.
  - Ingen brutte lenker i Markdown-filene i Git. Word-filene i `my-project/` er git-ignorert og ligger bare på PC-en.
  - Oversikten i `my-project/README.md` manglet fire dokumenter: `tilbakemelding-prd.md`, `technology.md`, `4-konkurrentanalyse/README.md` og `spec-brev-hilsen-og-regler.md`. Alle har nå en rad.
  - **Retro 8 er lukket:** ny seksjon «Lukket 4. desember 2026» i retroen (begge kopiene). Alle fire tiltakene er gjort, og dommen er nå «accepted». Tiltak 53 er satt til done i sprint-status, og `issues.md` er oppdatert (`0e66e35`).

- **README, steg 1:** Kristine leste README og trodde ikke at uv måtte installeres, fordi README bare sa at Python ikke trengs. Steg 1 sier nå hva uv er, og at det er det eneste som må installeres. Det sier også at `uv --version` skrives i terminalen, og hva man ser når uv finnes og når det mangler (`7023de0`). Etterpå sto det om uv tre ganger før steg 1, og Kristine skjønte ikke hvor setningen hørte hjemme. Hun valgte å si hver ting ett sted: innledningen er kortere, Python-detaljen står under «Forutsetninger», og steg 1 forklarer uv (`a2d3cd7`).

### Åpne punkter
- ~~Flette PR #57 og ordne sprint-status, TO DO og branchen.~~ Gjort.
- ~~Kristine sletter `C:\prove-3` og `G68-grande-main.zip` i Nedlastinger selv.~~ Gjort. Alle prøvemappene er borte.
