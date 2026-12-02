# Opprydding i de åpne punktene

## 2026-11-22 kl. 15:21 — Kristine

### Oppgave
Kristine ville bli helt ferdig med prosjektet før refleksjonsrapporten, og ba om å starte med de åpne punktene i `issues.md` mens hun ventet på testpersonen til kriterium 13. Hvert punkt ble forklart enkelt, og hun bestemte hva som skulle gjøres.

### Plan
- Krysse av punkter som alt var gjort, og føre beslutningene i story 8.2 inn i `epics.md`.
- Gå gjennom de sju åpne punktene ett for ett med Kristine.
- Punkt 2: lenke til startsiden når alle KI-kallene er brukt.
- Punkt 4: måle grensen på 5 000 tegn i Korrektur med ekte KI (ca. 3 kr, godkjent av Kristine: «ja gjør det»).
- Kristine prøver lenken i nettleseren.

### Resultat
Branch `opprydding-apne-punkter`, tre commits:
- `a3498a6`: punkter som alt var gjort, er krysset av i `todo.md`, `issues.md` og sprint-statusen (768/1280 px, de gamle risikopunktene, suksesskriteriene, punkter fra retro 2 og 4). Story 8.2 i `epics.md` (begge kopiene) har fått fem «Og»-linjer med beslutningene: ingen nettlesertester / #16, delingen i 8.2.1 og 8.2.2, tidspunktet for første prøve, steget «Hent koden» i README, og kriterium 13 gjort tidligere.
- `742aeb6`: feilboksen for «alle KI-kallene er brukt» har knappen «Lag ny søknad» (lenke til startsiden) på innleggingen og resultatsiden. Den er bevisst ikke på brevsiden, fordi GET / lager en ny søknad, og da ville brevet blitt borte uten spørsmål. Brevet kan lastes ned, og vinduet etter nedlastingen har «Lag ny søknad». Tester i `test_grenser.py` og `test_nytt_forslag.py`. Beslutningen er ført inn i story 4.3.2 i `epics.md`. 1416 tester bestått, ruff rent.
- `d5e95ed`: grensen på 5 000 tegn målt med ekte KI. Et eget brev på 4 954 tegn, med CV og annonse nær 15 000 tegn, ga 18 521 tokens inn og 10 000 ut, tok 68,6 s (`end_turn`), og `kontroller()` besto. Ca. 3,02 kr. Marginen er ca. 21 s og ca. 6 000 tokens. Ført inn i testplanen («Måling av grensen på 5 000 tegn») og i kommentaren i `innstillinger.py`. Skriptet og resultatet ligger i `my-project/testkjoringer/8-2/maling-5000/`.

Beslutninger fra Kristine:
- Punkt 1 (den tomme raden oppe til høyre): plager henne ikke, blir som det er.
- Punkt 3 (gap-analysen og kundekontakt når casene blandes), 5 (innlimt tekst over 500 KB) og 6 (nytt forsøk etter feil i gap): droppet.
- Punkt 7 (`GET /last-ned`): blir stående som kjent begrensning i README.

Nettleserprøven: nettsiden ble startet én gang med grensen satt til 2 KI-kall (et skript i scratchpad satte `okt.MAKS_KI_KALL = 2` før appen ble laget, koden ble ikke endret). Kristine så at «Lag ny søknad» kom i feilboksen og virket: «ser bra ut». Etterpå ble nettsiden stoppet. `MAKS_KI_KALL` er fortsatt 10 i koden.

Lukket i `issues.md`: punktene på linje 59, 118, 129, 159, 168, 179 og 194.

### Åpne punkter
- Flette PR-en for branchen `opprydding-apne-punkter` når CI er grønn.

## 2026-11-22 kl. 15:40 — Kristine

### Oppgave
Pushe branchen, lage PR-en og rydde opp etter at Kristine hadde flettet den.

### Plan
- Pushe `opprydding-apne-punkter` og lage PR-en med en merknad om KI-feil.
- Etter flettingen: oppdatere main, slette branchen og skrive rad 505 i prompt-loggen.

### Resultat
[PR #55](https://github.com/IBE160-2026/G68-grande/pull/55) er laget og flettet (merge-commit `a8c62e2`). Branchen er slettet lokalt og på GitHub. Rad 505 er lagt til i `my-project/prompt-logg.md`. Punktet om å flette PR-en er lukket i `issues.md`.

### Åpne punkter
Ingen.

## 2026-12-02 kl. 20:22 — Kristine

### Oppgave
Kristine spurte hva som gjenstår for hele prosjektet før levering 15. desember, og bestemte at de valgfrie «hvis tid»-punktene skal merkes som valgt bort: «kommer ikke til å ha mer tid til å gjøre mer […], fornøyd med det jeg har nå».

### Plan
- Lese de åpne punktene i `todo.md` og `issues.md` og statusen i sprint-statusen.
- Merke de valgfrie punktene som valgt bort, med dato og grunn, uten å slette linjene.

### Resultat
- Commit `2b1574b` på `main`: i `todo.md` er «Mørk modus» og «Prøve Teal, Rezi og Kickresume selv» krysset av som valgt bort 2026-12-02 (ikke tid før levering). Rad 512 i prompt-loggen.
- I `issues.md` er to punkter lukket som valgt bort: «Hvis tid: prøve Teal, Rezi og Kickresume selv» (2026-10-27) og «Hvis tid: kriterium 13 med én person til» (2026-11-22). Prøven fra 22. november står.
- Commit `9462378` (pushet): planen for story 8.2.2 står i punktet i `todo.md`. Den gjøres fredag 4. desember, i nye, tomme mapper utenfor prosjektet, både med `git clone` og ZIP, uten `.env` (testmodus) og med et eget, tomt mellomlager for uv, og bare etter README.
- Det som gjenstår før levering: story 8.2.2 (andre prøve fra en ny kopi, både `git clone` og ZIP, på egen branch med PR, så epic 8 kan settes til ferdig) og en sluttsjekk av repoet (alt flettet til `main`, grønn CI, ingen hemmeligheter). Story 8.2.2 står alt som åpent punkt.

### Åpne punkter
Ingen nye. Story 8.2.2 står alt i `issues.md` (linje 198 og 207).
