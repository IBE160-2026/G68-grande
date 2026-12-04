# Prompt-logg

De viktigste forespørslene jeg har gitt KI-en (Claude Code) i prosjektet, og hva de førte til. Prompts er gjengitt slik jeg skrev dem. Nye økter legges til nederst.

En kort utgave med de viktigste valgene for hele prosjektet står i [prompt-logg-kort.md](prompt-logg-kort.md).

Promptene fra den første økten med product brief (16. september 2026) er ikke med, fordi jeg ikke visste da at de skulle logges. Avgjørelsene fra den økten står i [beslutningsloggen for første utkast](1-product-brief/forste-utkast-memlog.md).

## 2026-10-07/08 – Revisjon av product brief etter faglærers tilbakemelding

Verktøy: Claude Code med BMAD-skillen `bmad-product-brief` (oppdatering). Alle beslutninger er logget i `brief-memlog.md`.

| # | Min prompt | Resultat |
|---|---|---|
| 1 | «hei, jeg har fått en tilbakmelding på productbriefen min, kan du hente ut denne fra GitHUb» | Hentet `tilbakemelding-product-brief.md` fra GitHub og oppsummerte den |
| 2 | «ser du hvilke problemer vi må endre på og løse før vi går videre på oppgaven. Ser jo nå at dette er et krevene prosjekt kun for meg og deg, så vi må gjøre det mer spesifikt og versjon 1 må ha mindre applikajsoner» | Liste over problemer og forslag til hva som kunne kuttes i versjon 1 |
| 3 | «vi tar kun norsk for å gjøre det enkelt, videre så vil jeg ha en enkel innloging […] versjon 1 lager kun søknad. Enig at vi må ha både PDF og tekst inn, og ut vil jeg ha word, samt PDF […]» | Beslutninger om språk, innlogging, input og output |
| 4 | «[…] var ikke klar over at disse tallene sto der […] Det fjerner vi også får det foreløpig stå litt mer generelt om statestikken. Foretrekker B på innlogging» | Udokumentert statistikk fjernet; registrering med e-post/passord valgt |
| 5 | «Ser nå at vi har 10 kriterier for versjon 1 som er enda mer enn det vi hadde og læreren sa det var for mye» | KI-en forklarte forskjellen og foreslo flere kutt; jeg valgte de endelige punktene selv |
| 6 | «jeg forstår ikke helt dette for å være ærlig, hvorfor har vi med nøkkelordtreff i utgangspunktet» / «men må jeg ha med gap analyse da?» | Forklaring og alternativer; jeg valgte å beholde begge, fordi nøkkelordtreff er testbart |
| 7 | «1) tror vi gjør det enklest mulig i versjon 1 […] 3) også vil jeg ha et eget punkt som tar for seg tone og språk» | Ingen lagring i versjon 1; eget punkt for tone og språk |
| 8 | «tror du kan gå over alle punktene å fjerne litt for ser ut som mye av det samme står både under løsning og under versjon 1» | Fjernet dobbeltbeskrivelser |
| 9 | «jeg legger også merke til at hvem dette er for og visjon blir stadig mindre» | KI-en hadde forkortet teksten min uten å spørre; originalteksten ble satt tilbake |
| 10 | «vent litt, jeg glemte jo å spørre om vi hadde gått over alle punktene som læreren hadde bedt oss om å se på» | Gjennomgang av tilbakemeldingen punkt for punkt; README, prompt-logg og begrunnelse for Word lagt til |

**Hva jeg lærte om å styre KI-en:** Det lønner seg å sjekke at KI-en ikke endrer mer enn jeg har bedt om, og å spørre når jeg ikke forstår et forslag i stedet for å godta det.

## 2026-10-09 – PRD (første utkast)

Verktøy: Claude Code med BMAD-skillen `bmad-prd` (veiledet vei, inngang: visjon + funksjoner). Alle beslutninger er logget i `prd-memlog.md`.

| # | Min prompt | Resultat |
|---|---|---|
| 1 | «Bruk Brief-en» | Visjonen ble hentet fra product brief, med min ordlyd |
| 2 | «dette er jo omtrent som produkt briefen, hva er forskjellen?» | Forklaring på forskjellen mellom brief og PRD; jeg valgte å beholde visjonen som den var |
| 3 | «en kjapp ting vi må få på plass, dette er en nettside ikke en app» | «appen» byttet til «nettsiden» i hele PRD-en |
| 4 | «i forhold til gruppe 3, kan du ta med dette i tankene når vi skal utforme denne delen?» (limte inn tilbakemelding om nøkkelordlisten) | Nøkkelordlisten lagres i økten og vises; KI-en pekte på at «rette nøkkelordlisten» var kuttet i briefen, og jeg valgte å beholde kuttet |
| 5 | «da velger i A) så får det være en del av neste versjon å ha med ordstamme-regel.» | Enkel telleregel i FR-17; ordstamme-regel satt på kuttlisten |
| 6 | «Nå begynte jeg å tenke litt, […] det stemmer jo at vi tillatter å legge inn brukerens egen søknad også. dette må oj komme som et alternativ tidligere i prosessen» | Modus velges tidlig (FR-20); jeg valgte at CV alltid er med, og «kun søknad» ble satt på kuttlisten |
| 7 | «spørsmål til gruppe 4, mener du det er bedre om de kan endre i nettleseren?» | Fordeler og ulemper; redigering i nettleseren satt på kuttlisten |
| 8 | «C) ingen topp eller bunnlinje i versjon 1, dette kommer senere» | Ingen topp- eller bunntekst i nedlastet fil (FR-30) |
| 9 | «jeg er ikke helt ferdig ennå ser jeg, vi må få inn at allerede på startsiden så i et hjørne så kan man switche til testmodus […]» | Bytte til testmodus på startsiden (FR-32) og samtykke til KI med avkrysningsboks (FR-36) |
| 10 | «Ja det er viktig, KI-en i nettleseren skal ikke komme med antagelser på vegne av brukeren» | Nytt krav FR-37 og suksesskriterium 11 |
| 11 | «du sier hvis tiden blir kanpp så fjerner vi fra kuttlisten. Men kuttlisten er jo en liste over ting vi allerede har kuttet?» | KI-en hadde formulert risikotiltaket feil; teksten ble rettet |
| 12 | «min forståelse er at det ikke vil havne i GitHub hvis den ligger i output?» | PRD-en kopiert til `my-project/prd.md`, slik at den committes underveis og sensor kan se historikken |

### 2026-10-09 – Opprydding i repoet (etter PRD-økten)

| # | Min prompt | Resultat |
|---|---|---|
| 13 | «vi kan endre app til nettside i briefen» | «appen» byttet til «nettsiden» i product brief, slik at brief og PRD bruker samme begrep |
| 14 | «hva er forskjell på en memlog og en prompt log, for finner inen memlogg for i dag» | Forklaring; beslutningsloggen for PRD-en lagt i repoet, og loggen for briefen fikk navnet `brief-memlog.md` |
| 15 | «er det sånn at jeg kan rydde mer opp i github repoet mitt? for eksempel samle alle memloggene en plass alle promtloggene en plass eller hva ser du som hensiktsmessig?» | KI-en foreslo mapper etter filtype |
| 16 | «ja det så veldig bra ut, men burde ikke første utkastet av briefen ligge sammen med den gjeldende?» | Jeg valgte i stedet én mappe per dokument (`1-product-brief/`, `2-prd/`) |
| 17 | «hva tenker du, bør sensorveiledningen være med så sensor ser jeg har brukt den gjennom oppgaven?» | Sensorveiledningen holdes utenfor repoet (lagt i `.gitignore`), fordi den er kursmateriell |
| 18 | «jeg fikk en mail fra github om at siste push feilet? står et rødt kryss ved sjekk prosjketet» | KI-en hadde flyttet briefen uten å oppdatere CI-sjekken; stien ble rettet og sjekken ble grønn igjen |
| 19 | «den research mappen ser jeg egt på som unødvendog» | Tom research-mappe fjernet |
| 20 | «kan de bli kaldt Productbrief og PRD uten tallene foran?» / «aha det var derfor du hadde tallene, ja vel da må nesten de tallene være der» | Mappene ble omdøpt, men endringen ble angret før push for å beholde rekkefølgen |
| 21 | «I dag har vi hatt det problemet at når vi jobber her så lagres alt i en mappe, bmadoutput er det vel på PC, men det vil aldri komme over på github, det er jo tungvindt, kan vi gjøre noe med det?» | `_bmad-output/` forblir lokal kladdebok; KI-en kopierer dokumenter og logger til `my-project/` underveis |
| 22 | «er det noe mer vi har produsert men som ikke har kommet med til github?» | `addendum.md` og loggen fra første brief-økt lagt i repoet |
| 23 | «jeg tenker A, men at det kan være greit å legge ved en forklaring på hvorfor jeg skrev som jeg skrev […]» | Merknad om bakgrunnen for formuleringen «egeninitiert idé» lagt øverst i loggen fra første utkast |
| 24 | «alt det som vi har gjort nå, er dette logget noe sted og lagt inn i github? sånn med tanke på oppryddingen?» | Denne delen av prompt-loggen |

### 2026-10-10 – Ferdigstilling av PRD, steg 1: gjennomgang av beslutningsloggen

| # | Min prompt | Resultat |
|---|---|---|
| 25 | «ja fortsett med steg 1» | KI-en sjekket hver linje i beslutningsloggen mot PRD-en og fant tre tekster som ikke stemte med flytendringen fra i går |
| 26 | «jeg må si jeg ikke henger med på noen av de» | KI-en forklarte flyten på nytt, enklere, og tok ett funn om gangen |
| 27 | «ja» / «ja» | FR-5 og første avsnitt i visjonen rettet, slik at valget mellom «Skriv nytt brev» og «Forbedre mitt brev» kommer først |
| 28 | «har du et annet ord for portal?» | KI-en foreslo «felt», «opplastingsfelt» og «boks» |
| 29 | «opplastingsfelt er bra, videre så vil jeg bytte jobbutlysningen med jobbannonsen og brukeren eget brev med brukerens eget søknadsbrev» | Addendumet bruker nå mine ord, og har med feltet for eget søknadsbrev |
| 30 | «vi kan bruke stillingsannonse» | Addendumet og PRD-en bruker samme ord |
| 31 | «push» / «to commits?» | Rettingene pushet; KI-en forklarte hvorfor det ble to commits |
| 32 | «burde jeg cleare det vinduet her og deretter ta opp arbeidet på nytt?» / «hvordan blir memlog og promt log lagret hvis jeg clearer» | Beslutningsloggen er en fil og overlever `/clear`, men prompt-loggen må skrives inn for hånd. Derfor ble denne delen skrevet før `/clear` |

### 2026-10-10 – Ferdigstilling av PRD, steg 2: kildesjekk

KI-en sendte fire hjelpere (underagenter) som hver sjekket én kilde mot PRD-en: product brief, faglærers tilbakemelding, sensorveiledningen og beslutningsloggen fra briefen. Funnene ble gått gjennom ett om gangen.

| # | Min prompt | Resultat |
|---|---|---|
| 33 | «begynn på steg 2» | Fire kilder sjekket mot PRD-en; 2 viktige funn, rundt 10 middels og noen små |
| 34 | «hva er det du egentlig lurer på under viktig 1 og 2» | KI-en forklarte de to viktigste funnene enklere, med eksempel |
| 35 | «ja på 1, til nummer to, hva anbefaler du?» | FR-37 sier nå at KI-en får omformulere det som står i CV-en, men ikke legge til noe nytt. KI-en anbefalte ekte KI-svar som testsvar og skjermbilder i README |
| 36 | «viktig å få med at KI ikke kan finne opp ting, håper det står skrevet.» | KI-en viste de tre stedene i PRD-en der det står |
| 37 | «viktig 2, vi gjør din anbefaling» | Ny FR-38: testmodus bruker ekte KI-svar, og README har skjermbilder |
| 38 | «ja, men kan vel være greit at det står i PRD at jeg har tenkt å bruke claude også, bare for å understreke det?» | Ny NFR-11 om Claude i PRD-en, og detaljene i addendumet |
| 39 | «ja, forslaget ditt var bra» | FR-24 sier nå at tonen skal være formell og akademisk og ikke høres ut som generisk KI-tekst |
| 40 | «[…] er det riktig at det står CV der? for ATS systemet er vel noe som arbeidsgiverne sender søknadene gjennom?» | KI-en forklarte at ATS leser hele søknaden, men at nøkkelordtreffet bare teller CV-en; ordlyden ble presisert |
| 41 | «jeg lurer fortsatt på noe angående forrige punkt. for er ATS, gap analyse og nøkkelordtreff tre forskjellige ting?» | KI-en forklarte forskjellen i en tabell. «ATS-delen» fjernet fra risiko 1, fordi nettsiden ikke har en egen ATS-del |
| 42 | «ja til første, punkt 28 må du spesifisere» | FR-28 lister nå fire tilfeller der et KI-svar ikke kan brukes |
| 43 | «jeg får ikke dette helt til å stemme» / «skal vi ha med på nettsiden en forklaring på de tre begrepene tenker du?» | FR-18 skrevet om: resultatsiden forklarer kort ATS, nøkkelordtreff og gap-analyse |
| 44 | «ja ta det med» | Kriterium 1, 3 og 11 testes med ekte KI, ikke i testmodus. Feilmeldingene virker også i testmodus (FR-34) |
| 45 | «skal det ikke stå i readme hvordan sensor skal gjøre det?» / «automatisk, kan vi skrie i addundet at vi skal oppdatere readme kontinuerlig gjennom hele prosjektet?» | Database og testbruker lages automatisk (NFR-8). Ny del «Arbeidsmåte» i addendumet |
| 46 | «tror vi må tenke tid her, men at det står til kravene gitt av faglærer i sensorveiledning» / «ut ifra krav 3, skal jeg ha manuell eller automatisk test av flyten? ende til ende?» | KI-en sjekket kriterium 3: én testtype holder. Automatiske tester for telleregel og innlogging, skrevet testplan (NFR-12), automatisk flyttest på kuttlisten |
| 47 | «har du forslag til hva vi kan kutte ved dårlig tid?» / «jeg trodde det som står under kuttes først allerede var på kuttlisten?» | KI-en foreslo en nødliste og forklarte forskjellen fra kuttlisten. Nødlisten lagt inn under risiko |
| 48 | «kan vi ta stegene hver for seg?» | De små funnene gått gjennom ett om gangen: OAuth på kuttlisten, begrunnelse i FR-23, fasit ved testdataene |
| 49 | «mener du det er bra dersom alt ligger i en mappe?» | Eksempel på mappestruktur for testdata lagt i addendumet |
| 50 | «ja jeg vil ha den med, men står det da også de titngene som PRD allerede dekker?» / «[…] mener at readme allerede nå har lenker til filene?» | NFR-8 gjort om til en samlet sjekkliste for README |
| 51 | «jeg har ingen proposal så vidt jeg vet» | Ingen endring i PRD-en; åpent punkt: spørre faglærer om product brief regnes som proposal |
| 52 | «kan vi sette dette på en liste som kan være med hvis vi har tid?» | WCAG AA og alternativtekst på kuttlisten som «gjøres hvis det blir tid», begrunnet med tid |
| 53 | «kan du sende en litt mer detaljert liste på endringene vi har gjort» / «[…] vil det da si at den er skrevet men bare ikke gjort noe med» | Oversikt over alle endringer i steg 2; KI-en forklarte at gjentatte trykk står som en antakelse i FR-27, som gås gjennom i steg 4 |
| 54 | «jeg kom på en ting, i produktbriefen står det nevnt noen navn eller selskap som bruker ATS […]» / «[…] jeg trenger kanskje kilder for disse verktøyene som lærer poengterte om prosentene jeg hadde tidligere» | KI-en sjekket Jobscan, Rezi, Teal og Kickresume på nett: alle tilbyr både nøkkelordsjekk og KI-søknadsbrev, så påstanden i briefen og PRD-en stemte ikke |
| 55 | «skiller egentlig søknadsassistenten seg fra noen av de andre, for hvis ikke er det ikke noe vits å ha det med?» | KI-en vurderte hvilke forskjeller som holder; den sterkeste er den åpne telleregelen |
| 56 | «jeg vil ha den originale overskriften, og at teksten under deretter skal forklare at dette ikke nødvendigvis er annereledes» / «jeg likte ikke introduksjonssetningen […]» / «1» | «Hva gjør dette annerledes» skrevet om i PRD-en med kilder nederst |
| 57 | «ja rett opp produktbrief også» | Samme retting og kildeliste i product brief |
| 58 | «[…] lurer på om det er ting vi har merket oss som vi skal gjøre senere men som ikke står noe sted?» / «jeg ønsker vi opretter en TO DO liste som vi kan sjekke av […]» | TO DO-liste opprettet (`todo.md`); brief-memlog oppdatert med endringene i briefen fra PRD-arbeidet |

**Dette har jeg blitt oppmerksom på under arbeidet med PRD:**

1. **Spør når du ikke forstår, i stedet for å si ja.** Flere av de viktigste endringene kom fordi jeg sa at jeg ikke skjønte noe. Forskjellen på ATS, gap-analyse og nøkkelordtreff (prompt 40–43) endte med at nettsiden skal forklare begrepene for brukeren. Det hjalp også å be KI-en ta ett funn om gangen (26, 48).
2. **KI-en tar feil, og jeg må sjekke det.** KI-en formulerte kuttlisten feil (11), flyttet briefen uten å rette CI-sjekken (18) og hadde en påstand om konkurrentene som ikke stemte (54). Alle tre ble oppdaget fordi jeg stilte spørsmål.
3. **Påstander trenger kilder.** Faglærer påpekte at prosentene i briefen manglet kilder, og det samme gjaldt navnene på verktøyene. Da vi sjekket, viste påstanden seg å være feil.
4. **Krav må kunne testes og passe til tiden.** Jeg kuttet bevisst ting som ordstamme-regel, redigering i nettleseren og automatisk flyttest, la til en nødliste og koblet kravene til sensorveiledningen (46, 47).
5. **Forskjellen på product brief og PRD.** Har lært at Produktbrief er en kort beskrivelse av hva som skal bli produktet, mens det er i PRD man utdyper hva produktet skal inneholde og gjøre.
6. **Arbeidsmåte og sporbarhet.** Beslutningslogg og prompt-logg er to forskjellige ting, arbeidet må inn i GitHub underveis, og en TO DO-liste hindrer at ting blir glemt.

### 2026-10-11 – Status for PRD og «Hva jeg lærte» (egen terminal, mens steg 3 pågikk)

| # | Min prompt | Resultat |
|---|---|---|
| 59 | «hei, nå jobber vi med PRD i naboterminalen, hvor mye er igjen av PRD før denne er ferdig?» | Oversikt over ferdigstillingen: steg 1–2 ferdig, steg 3 i gang, steg 4–7 gjenstår |
| 60 | «jeg har spurt om dette med proposal, ikke fått svar så ikke huk av ennå. Vi kan skrive hva vi har lært. Men lurer på hva jeg skal dekke, altså hva jeg lærte under skrivingen av PRD?» | Proposal-punktet står åpent; KI-en foreslo seks temaer hentet fra prompt-loggen |
| 61 | «nei det er ikke vits, jeg liker punktene du har satt opp […] Bruk dette som overskrift: dette har jeg blitt oppmerksom på uner arbeidet med PRD. for punkt 5: Har lært at Produktbrief er en kort beskrivelse av hva som skal bli produktet, mens det er i PRD man utdyer hva produktet skal inneholde og gjøre.» | Delen «Dette har jeg blitt oppmerksom på under arbeidet med PRD» lagt inn over, med min tekst i punkt 5 |
| 62 | «push» | Pushet til GitHub |
| 63 | «ligger det prompts og memlog også?» | Alt til og med steg 2 ligger på GitHub; endringene fra steg 3 kopieres når steget er ferdig |
| 64 | «ja takk» | Denne delen av prompt-loggen |

### 2026-10-11 – Finalize steg 3: gjennomgang av PRD-en

| # | Min prompt | Resultat |
|---|---|---|
| 65 | «1 og 2» | To hjelpere leste PRD-en kritisk: én mot BMADs kvalitetssjekkliste og én som «sensor» mot sensorveiledningen. 6 høye, 11 middels og 7 lave funn |
| 66 | «ja enig med du, for vi skal ikke overlagre noe data, hvis du logger ut er alt som ble gjort forrige gang glemt» / «supert» | FR-15 og suksesskriterium 8: samme prosent gjelder innenfor samme søknad |
| 67 | «jeg ser dette kan bli vanskelig å kode, men vi kan ikke ha sånn at hver enkeltbokstav skal sammenliknes det blir for dumt» / «men det er jo en god del forkortelser som bare er på to bokstaver og» | KI-en viste med eksempler at «AI» fortsatt er treff i «AI-modeller», men ikke i «mail». FR-17: nøkkelord på 1–3 tegn må stå som eget ord |
| 68 | «hmm, ja ser problemene. Jeg antar at folk vil skrive en akademisk søknad fordi det høres mer troverdig ut, så jeg ønsker at den skal være akademisk fortsatt. har du et forslag til hvordan vi kan gjøre det mindre motsigende?» | FR-24 beholder akademisk tone, men fikk tre sjekkbare regler. Korrektur retter språket, men beholder innhold, eksempler og rekkefølge (egen stemme). Lista over KI-fraser er et åpent punkt |
| 69 | «jeg skal levere hele prosjektet innen 15 desember, regner med å bli ferdig med PRD i dag» / «vi kan ha det som et utgangspunkt også kan vi revurdere den ila neste uke når jeg får kontroll på resterende fag» | Ny tabell med milepæler fram til 15. desember, og regel: mer enn tre dager forsinket betyr at neste punkt på nødlisten kuttes |
| 70 | «jeg har hørt om dette, men skjønner ikke hvordan det fungerer. […] hva mener du med PR?» / «alt dette med main og branch kommer kun inn når vi jobber med koding?» | KI-en forklarte branch og pull request med en tegning. Fra første story: én branch og én PR per story, med en kort kommentar om feil KI-en gjorde |
| 71 | «så story er koding?» / «okei så du kommer til å huske at vi skal gjøre a til e når vi kommer så langt i prosjektet?» | KI-en forklarte forskjellen på epic, story og koding, og lagret arbeidsmåten i addendum, TO DO-lista og sin egen hukommelse |
| 72 | «kan du utdype s3?» / «ja» | NFR-9: automatiske tester også for kontroll av KI-svar, input, gjenbruk av nøkkelordlisten, innloggingskrav og nedlastet fil |
| 73 | «jeg vil gjerne ta punkt for punkt» | De middels og lave funnene ble gått gjennom ett og ett |
| 74 | «ja altså når du har registrert deg kan du logge inn. Du skal ikke logge inn for så å registrere, det blir feil» | FR-7: registreringen og innloggingen krever ikke innlogging |
| 75 | «jeg skjønner ikke helt hensikten her?» / «1» | KI-en forklarte hvorfor åpne spørsmål hører hjemme i PRD-en. Ny del «7. Åpne spørsmål» |
| 76 | «søknad gir ikke mening men de andre er br» / «analyse kanskje» / «ja da beholder vi søknad og tar det ut av listen» | Ordliste lagt inn. KI-en påpekte at «analyse» kunne blandes med gap-analyse, og at knappen heter «Begynn å lage søknad», så «søknad» ble beholdt |
| 77 | «JA det virker greit, jeg vil ha Din ferdigstilte søknad! istedenfor brevsiden» | Oversikt over flyten øverst i del 2. Siden med brevet heter «Din ferdigstilte søknad!» |
| 78 | «enig i det du sier» / «ja vi kan flytte dem inn» | Testdataene får en skannet PDF og en fil av feil type. Alternativtekst og WCAG-kontrast flyttet fra kuttlisten inn i NFR-6 |
| 79 | «1 ingen grense, 2 setning» / «tilbake til B8 var det en god avgjørelse» / «hmm ja det kan bli et problem, suksesskriteriet er bra, men blir tungt å skulle lese en søknad dobbelt opp fordi alt kommer på nytt» / «jeg liker anbefaling 2, men er nok lurt å ta det i UX steget» | Jeg spurte om valget mitt var lurt, og KI-en pekte på at brevet kunne bli vist dobbelt. FR-23: brukeren ser endringene uten å lese brevet to ganger, og UX bestemmer hvordan. Nytt suksesskriterium 12 |
| 80 | «for B8, dette står det vel noe om i breifen også, om det gjør det så må det endres på må det ikke?» / «ja det er greit» | Briefen rettet tilsvarende (rødt og grønt fjernet) |
| 81 | «vet ikke» / «kanskje 10-15, for er vel satt at sensor skal bruke 15-20?» / «ja det kan være lurt» | NFR-8: 10–15 minutter. NFR-12: README prøves fra en ny, tom kopi før funksjonsstopp og før levering |
| 82 | «hvorfor skal man blande inn en medstudent her? gjennom gapanalsyen får de vite hva de mangler» / «åja da skjønte jeg hva du mente, ja vi kan ta det med» | Nytt suksesskriterium 13: en medstudent kan forklare resultatsiden med egne ord |
| 83 | «ja, og ja 3 er bra» / «ja det er greit» (x2) | Kriterium 1 sjekker begge sider av gap-analysen, og KI-testene kjøres tre ganger. Punkter om oppdatering av PRD-en under kodingen og om linter og språk lagt i addendum |
| 84 | «ja push alt nå» / «så da er alt av logger og tabeller og huskeliste osv pushet» / «ja takk» | Pushet. Gjennomgangene og kildesjekkene kopiert til `2-prd/gjennomganger/`. KI-en oppdaget at prompt-loggen manglet steg 3 og la den inn |

### 2026-10-11 – Finalize steg 4: antakelsene i PRD-en

| # | Min prompt | Resultat |
|---|---|---|
| 85 | «vi kan ta de steg for setg» | KI-en foreslo å avgjøre alle 9 antakelsene samtidig, men vi gikk gjennom dem én og én |
| 86 | «utsett» / «vi utsetter» | FR-12: grensen for filstørrelse bestemmes i arkitekturen. FR-29: filnavnet bestemmes i UX, og det ble lagt et punkt i addendum |
| 87 | «ja» (x6) | FR-17 (hvert nøkkelord telles én gang, og prosenten rundes av), FR-22, FR-23 (ikke bare farge), FR-27, FR-28 og FR-36 (ikke samtykke i testmodus) ble vanlige krav |
| 88 | «jeg tenker vi tar A+B» | FR-31: en ny søknad starter med tomme felt. «Beholde CV-en ved ny søknad» ligger på kuttlisten |
| 89 | «er det tydelig skrevet hvilke ting som avgjøres i senere deler av prosjektet som f.eks UX? og en begrunnelse på hvorfor?» / «detser bra ut legg det inn» | KI-en svarte at det bare var delvis tydelig: det var spredt og manglet begrunnelse. Ny del «Avgjøres i UX og arkitektur» med en tabell over hva, hvor og hvorfor ikke nå |
| 90 | «du kan pushe alt, memlog og prompts også» | Denne delen av prompt-loggen. Alt er pushet |

### 2026-10-11/12 – Finalize steg 5: struktur og språk i PRD-en og addendumet (pågår)

| # | Min prompt | Resultat |
|---|---|---|
| 91 | «ja fortsett med steg 5» | KI-en kjørte en strukturgjennomgang av PRD-en og addendumet (to hjelpere samtidig). Språket ventet til etterpå, så tekst som skulle flyttes, ikke ble vasket først |
| 92 | «jeg må ta de en og en» | KI-en foreslo å godkjenne alle anbefalingene samtidig, men vi gikk gjennom dem én og én |
| 93 | «ja» (x5) | PRD: FR-28 delt i tre deler, nødlisten flyttet til del 4, egen tabell for «Gjøres hvis det blir tid», Milepæler som eget kapittel, FR-32 og FR-34 delt i underpunkter. Ordlyden uendret |
| 94 | «ja» / «beholde begge» / «behold» | Fulgte KI-ens råd om å beholde: setningen om utgangspunktet i FR-23, skjermbildene både i FR-38 og NFR-8, og hele punktet «KI-tjeneste» i addendumet |
| 95 | «jeg skjønte ikke helt» / «ja» | KI-en forklarte enklere at addendumet er delt etter hvem som skal bruke det. KI-frasene fikk egen seksjon, «Til prompten for brevet» |
| 96 | «ja» (x3) / «ja til a) , skjønte ikke b» / «ha det likt» | Addendumet: punktene gruppert, skissene øverst i «Til UX», kodestil flyttet til Arbeidsmåte, like mellomrom, og kilden skrevet likt («fra product brief») |
| 97 | «ja hvis lista med 10 først» / «ja til alle» | Språkgjennomgang: 11 skrive- og kommafeil rettet samlet (KI-en hadde først telt feil og sagt 10) |
| 98 | «kan du comitte og pushe endringene nå, må gå» | Pushet. Gjennomgangene lagt i `2-prd/gjennomganger/` |
| 99 | «ja det høres bra ut, men hva mener du med C i python det er ikke c i python» / «så du mener at dersom noen har nummerert etter bokstaver også bare C skal skjønne at C: Python er en greie?» / «ja begge» | FR-17: «kort nøkkelord» ble «4 tegn eller mer», og eksempelet ble «Kan C og Python». Jeg fant en svakhet i telleregelen: «C» i en liste nummerert med bokstaver gir feil treff. Den er lagt inn som kjent begrensning |
| 100 | «ja» (x3) | FR-34: «Full generering og Korrektur» i stedet for «begge modusene». Ordlisten: ingenting lagres etter at brukeren logger ut. Tre steder fikk «Korrektur» i stedet for knappenavnet |
| 101 | «kan vi gå over 4 en gang til så jeg får det helt klart for meg» / «synes egt det ble litt rotete» / «jeg synes det var vanskelig å skille dem to fra hverandre modus og knapp» / «korrektur og full generering» | Forskjellen på knapp og modus var vanskelig å holde styr på. Nå har hver modus ett navn overalt: Korrektur og Full generering |
| 102 | «på knappene ønsker jeg at det skal stå begge deler så det ikke går an å misforstås» / «A» / «ja» | FR-20: knappene på nettsiden viser begge navnene, for eksempel «Korrektur – Forbedre mitt brev». En endring i nettsiden, ikke bare i teksten |
| 103 | «jeg må gå igjen, kan du lagre de nye endringene» / «vi kan pushe, push alt av memlog, promptlog og alle dokumemtene vi har endret på» | Committet, og senere pushet sammen med denne delen av prompt-loggen. 12 av 16 språkfunn gjenstår |
| 104 | «/bmad-prd» / «ja» / «ja» | Fortsatte språkgjennomgangen fra funn 5. FR-36: «på startsiden» flyttet fram, så det er klart at samtykket gis der. Del 1: «regnes ut» i stedet for «regnes med» |
| 105 | «A» / «A» | FR-19: eget søknadsbrev er også fortsatt fylt ut når brukeren går tilbake. FR-32: «bryter» i stedet for «knapp» for testmodus, som i addendumet |
| 106 | «jeg mener jo at dette produktet ikke nødvendigvis har så mye nytt eller annerledes, det mener jeg vi ryddet på at det er kun denne telleregelen som gir en spesifikk pprosent, pluss forklaringer på begrepene som skiller seg ut» / «ja begge» | Tre steder sa ulike ting om hva som skiller nettsiden fra andre. «Den ærlige begrensningen» og nødlisten punkt 6 sier nå det samme som resten av del 1: telleregelen og forklaringene |
| 107 | «ja» / «ja» | «Sofistikering» i stedet for «sofistikasjon», og punktlisten i FR-24 uten komma og punktum. Ferdig med funnene i PRD-en |
| 108 | «jeg husker ikke» / «det han skriver er at det er krevende, nevner han at jeg må ha det med?» / «vi kan prøve B, men dersom det blir vanskelig settes det på kuttlisten» | KI-en sjekket faglærers tilbakemelding: tabeller er nevnt som krevende, ikke som krav. Addendumet sier nå at jeg prøver å støtte tabeller, og at det settes på kuttlisten hvis det blir vanskelig |
| 109 | «ja» / «ja» / «b» | Addendumet: «KI-verktøyet jeg koder med (for eksempel Claude Code)» i PR-regelen, «Programmeringsspråk» i stedet for «Språk», og FR-3 i stedet for FR-7 ved røde felt |
| 110 | «jeg skkjlønner ikke» / «ja» | KI-en forklarte enklere hva henvisninger er. FR-8 lagt til der PDF-lesing nevnes. Språkgjennomgangen er ferdig |
| 111 | «ja til 1 og 2, vent med å sette final, da ønsker jeg på ny push av begge loggene også og evt andre dokumenter som er endret på» | Product brief rettet så den sier det samme som PRD-en om fortrinnet. Committet og pushet med begge loggene. PRD-en er ikke satt til ferdig ennå |
| 112 | «det eneste jeg lurer på før vi gjør det er, er det noe som ikke stemmer overens med hverandre nå i briefen og PRD, og har det skjedd noen endringer jeg ikke har bedt om?» / «A, og siden det ikke hat gått tre dager siden milepæl datoen går det fint, den er mest for min egen del» | KI-en gikk gjennom alle endringene ord for ord. Ingen endringer i innholdet var gjort uten at jeg hadde sagt ja. Brief-en hadde en annen rekkefølge i flyten enn PRD-en (modus valgt etter analysen). Den er nå rettet, så modus velges først, som i PRD-en |
| 113 | «ja, og om det er noe mer som skal med i readme så må det med også» | PRD-en satt til ferdig (`status: final`). «(under arbeid)» fjernet i README-ene. README-en i my-project fikk en rad for `gjennomganger/`, som manglet, og README-en i roten fikk en lenke til addendumet. Committet og pushet |
| 114 | «tusen takk,, briefen tilsvarer proposal» | Det åpne spørsmålet om proposal er avklart i PRD-en (del 8) og krysset av i TO DO-listen. Kuttlisten trenger ikke endres |

## 2026-10-20 – UX, del 1: utseende og Ingrids brukerreise (pågår)

Verktøy: Claude Code med BMAD-skillen `bmad-ux` (grundig vei, med visuelle forslag). Alle beslutninger er logget i `3-ux/ux-memlog.md`, og forslagene jeg valgte mellom ligger i `3-ux/skisser/`.

| # | Min prompt | Resultat |
|---|---|---|
| 115 | «1 og 2, skoleprosjekt, grundig vei, da forstår jeg bedre» | Kildene er PRD-en og addendumet. KI-en hentet ut alt om skjermer, krav og åpne UX-spørsmål |
| 116 | «1) enkel, effektiv, levende 2) ikke en statisk og kjedelig nettside 3) ingen skisser» / «1) en kombinasjon av farger, bevegelse, mindre illustrasjoner og vennlig tekst» | Stemningen for nettsiden. KI-en spurte hva «levende» betyr, i stedet for å gjette |
| 117 | «2) er det vanskelig å ha begge deler» / «A» | KI-en forklarte at mørk modus dobler kontrastsjekk og testing. Bare lys modus. Mørk modus står under «Hvis tid» i TO DO-lista |
| 118 | «ok, husk dette er en nettside, ikke app» | Jeg rettet KI-en, som hadde kalt den «appen». Forslagene vises som nettside |
| 119 | «jeg er veldig glad i lilla så likte nummer 5 best, men usikker på om den er like appelerende for alle dersom den er rosa/lilla» / «jeg må si det er den samme som i sta som appelerer best til meg, den er så lun» | KI-en laget fem lilla varianter for å teste tvilen min. Jeg valgte likevel fargetemaet «Myk fersken» |
| 120 | «jeg liker teksten slik den er nå, enkel og grei» / «1) Baloo 2, så lenge man får hele overskriften på en linje på PC og telefon» | Systemskrift på hele siden. Bare logoen «Søknadsassistenten» har en egen skrift (Baloo 2) |
| 121 | «først, er dette en slik story som det er snakk om? som vi skal lage sammen med epics?» | KI-en forklarte forskjellen på brukerreise (UX) og user story (koding) |
| 122 | «2) jeg ville blitt usikker, da det er personalia hennes som sendes av gårde med CV» / «teksten kan anbefale at man fjerner personalia, men må ikke det er en hvers valg» | Samtykket forklarer at ingenting lagres, og anbefaler å fjerne personopplysninger. Det er brukerens eget valg. Ingen PRD-endring |
| 123 | «legger bare pilen over også popper det opp en boks» / «enig i forslaget ditt, sånn at det fungerer for alle tre tilfellene» | KI-en pekte på at bare hover ikke virker på mobil og med tastatur (NFR-6, NFR-7). «i»-boksen åpnes med hover, trykk og tastatur |
| 124 | «kjapt spørsmål, må vi ikke ha med testmodus her? tenkte å ha det oppe i hjørnet» / «1) kun på startsiden» | Testmodus oppe til høyre, logg ut nede til høyre og KI-merknaden nede til venstre. Det skal lages en egen reise for sensor |
| 125 | «mener vi skrev i PRD at man må samtykke når man velger modus» / «A, det er jeg som surrer, jeg glemte startsiden» | KI-en sjekket PRD-en: samtykket står på startsiden (FR-36). Vi følger PRD-en |
| 126 | «Dette kan du jobbe videre med er hyggeligere å se» | Lista over det CV-en mangler, heter «Dette kan du jobbe videre med» på skjermen. I PRD og tester heter den fortsatt «mangler» |
| 127 | «Mulig å få noe fyrverkeri?» / «hver gang ett nytt forslag er skrevet, fyrverkeri» | Fyrverkeri rundt «Din ferdigstilte søknad!» i 2–3 sekunder, men ikke for dem som har valgt redusert bevegelse |
| 128 | «tenker man skal ha mulighet til å både laste ned som PDF og word, så en bli her knapp er fint» | Vinduet etter nedlasting har tre valg: ny søknad, logg ut og bli her. Ingrids reise er ferdig i ni steg |
| 129 | «jeg gir meg for i dag, kan du commite det vi har gjort i dag under UX» | Beslutningslogg og forslag kopiert til `3-ux/`, og committet |

## 2026-10-21 – UX, del 2: Eiriks og Henriks brukerreiser, skisser av alle sidene og ferdigstilling (pågår)

Verktøy: Claude Code med BMAD-skillen `bmad-ux`. Alle beslutninger er logget i `3-ux/ux-memlog.md`, og skissene ligger i `3-ux/skisser/`. Utkastene til `DESIGN.md` og `EXPERIENCE.md` ligger i `3-ux/`.

| # | Min prompt | Resultat |
|---|---|---|
| 130 | «1) med tanke på steg 8 og 9, hvordan løser vi dette må å kunne laste ned både pdf og word?» / «ja takk» | KI-en laget en skisse med tre måter å laste ned både Word og PDF på |
| 131 | «Jeg likte A best, men likte at det ble grønt på B når brevet er lastet ned, videre så mangler A en logg ut knapp. Usikker på om jeg har skrvet at det skal være en logg ut knapp hele tiden stemmer ikke det?» | Jeg oppdaget at KI-en hadde glemt logg ut-knappen og KI-merknaden i skissen, selv om de var bestemt. Vinduet etter nedlasting beholdes, og knappen blir grønn med hake |
| 132 | «1) ser riktig ut, 2) tror vi skal endre til steg 8 når fyrverkeriet kommer» | Ingrids reise er bekreftet. Høydepunktet er når brevet kommer med fyrverkeri |
| 133 | «Eirik, 22, finans, han har allerede skrevet en søknad som han ønsker å forbedre, søkt på jobber før, på telefon, ønsker kun å forbedre fordi han har jobbet mye med sitt eget» / «ja han har en bruker fra før» / «a i størst grad, men har jo skrevet i PRD at man skal lime inn tekst også så det må gå an det også» | Brukerreise 2 med Eirik, Korrektur på mobil. Både opplasting og innliming må virke på mobil |
| 134 | «Oppdater søknadsbrevet mitt» / «"Din oppdaterte søknad er ferdig!" 2at brevet er ferdig, men fortsatt hans» | Knappen og overskriften i Korrektur. Høydepunktet er at brevet er ferdig, men fortsatt Eiriks eget |
| 135 | «jeg foretrakk nummer 1, mindre rotete og du får likevel sammenliknet det nye mot det gamle ved å trykke på teksten 2) fyrverkeri ved overskrift, og ja testmodus skal ikke vises med mindre man er i testmodus» | Endringer i Korrektur markeres per setning, og et trykk viser det gamle. Jeg rettet KI-en, som hadde vist «Testmodus» i en skisse der den ikke skulle stå |
| 136 | «6, er det ingen tilbakeknapp? mener vi har tatt med det i PRD både for full generering og korrigering?» / «1) b. 2) tilbake er bra det» / «ja vi bør jo ha en tilbakeknapp der også, dee» | Jeg fant at tilbakeknappen fra FR-19 manglet. «Tilbake» står nå ved siden av hovedknappen på resultatsiden og på innleggingssiden |
| 137 | «Henrik, har 10-15 minutter, ettersom at han er sensor i faget må jeg anta at han har vært borti dette før, 2) vil sjekke at moduser og feilmeldinger fungerer 3) vet ikke» / «b» / «1) alt er gjort innen 15 minutter, 2) b» / «1) trodde det sto i sensorveiledningen at alt skulle ta 15-20 minutter? 2) enig» / «a» | Brukerreise 3 med Henrik, sensor i testmodus. KI-en sjekket sensorveiledningen: 15–20 minutter gjelder installering og oppstart. Hjelpetekst om testdata i testmodus, og feilmeldinger i en boks øverst |
| 138 | «vi kan fortsette nå» / «a absolutt best! tilbakeknapp her også i tilfelle sensor går videre uten å trykke testmodus» | Modusvalget: to store kort med ikon, og «Tilbake» til startsiden |
| 139 | «1) supert, veldig bra! 2) liker det! 3) Likte B best, mer oversiktlig, 4) bra det» | Resultatsiden: merket «Laget av KI», en prosentlinje og nøkkelordene i to lister |
| 140 | «har vi tatt for oss hvordan registreringssiden ser ut?» / «1) ja samme, 2) b, 3) fra start 4) ja en mulighet til å gå tilbake om du hat bruker» | Jeg fant at registreringssiden ikke var tegnet. Den har nå «Gjenta passord», regelen «Minst 8 tegn» under feltet og en lenke tilbake til innloggingen |
| 141 | «kan vi gå over å se hvilke vi har laget for nå? usikker om vi har laget for mobil og PC for alle stegene i de ulike modusene» / «burde vi ikke ha noen skisser av alle?» | Oversikten viste at tre viktige sider manglet skisse. Jeg ville ha skisser av alle sidene, og det er laget |
| 142 | «1) vedlig bra, eneste er at på PC ønsker jeg hele setningen på en linje, på telefon må det bli flere linjer for at det ikke skal bli for smått […] 2) ønsker ikke at AI teksten skal stå som en del av startsiden, kun en sånn samtykker til bruk av KI med boks ved siden av samt denne i'en som man kan trykke på som da gjør at teksten popper frem. 3) likte det du har gjort med testmodus» / «[…] angående denne ekstern KI så er B et bra alternativ» / «supert, eneste er at på PC så kan denne begynn å lage søknad være enda større» | Startsiden. KI-en pekte på at ønsket mitt brøt med FR-36. Jeg valgte å følge PRD-en med én kort linje over avkrysningsboksen |
| 143 | «storfornøyd med det jeg ser! 1) supert, 2) supert 3) ja det er greit, 4) supert» / «1 og 2 er bra» | Innleggingssiden og brevsiden er godkjent |
| 144 | «kan du vise meg oversikten du viste i sta på nytt nå så jeg ser om vi mangler noe?» / «vi legger dem inn i skissene» / «supert, og ja enig at det blir beholdt dersom noe går galt» | Tre feilmeldinger fra PRD-en manglet skisse (KI-feil, for stor fil, «Du må logge inn først»). De er lagt inn. Feiler «Nytt forslag», beholdes det gamle brevet |
| 145 | «push» | Pushet til GitHub |
| 146 | «vi kan ferdigstille nå» | En hjelper skrev DESIGN.md og EXPERIENCE.md ut fra loggen og skissene. Hjelperen kunne ikke se samtalen, så KI-en rettet brukerreisene etterpå til stegene jeg hadde bekreftet |
| 147 | «b» / «hull 2) vil du vise meg fargen det er snakk om? hull 3) enig» / «foretrekker hovedfargen» | FR-18-forklaringen står mellom gap-analysen og nøkkelordtreffet. Rammen rundt skrivefelt hadde for svak kontrast, og jeg valgte hovedfargen etter å ha sett en sammenligning. Bruddpunkt på 700 px |
| 148 | «om testmodusknappen, ja det er greit, hull 4) b , 5) a» / «hull 6) kan du ha byttet om de to nederste? hull 7) b» / «ja det gir mening» | Samtykket krysses av på nytt hver gang, og man får en advarsel ved utlogging før nedlasting. Tekster for tomme lister. KI-en forklarte hvorfor tekstene ikke var byttet om |
| 149 | «1b, 2b, 3a, 4b, 5b» / «ok på alle» | Fem motsigelser mellom loggen og skissene er løst, og sju antakelser er bekreftet |
| 150 | «jeg synes vi skal gjøre det, men det blir i morgen, jeg ønsker at du legger inn punktet med baloo2 skriften på to do listen, deretter comitte alt vi har gjort i dag, og push alt til github med de loggene vi skal ha med» | Baloo 2 og nettleserens tilbakeknapp står på TO DO-lista under Arkitektur. Committet og pushet med beslutningslogg, prompt-logg, utkast og skisser. Den kritiske gjennomgangen tas i morgen |

## 2026-10-22 – UX, del 3: kritisk gjennomgang (runde 3) (pågår)

Verktøy: Claude Code med BMAD-skillen `bmad-ux`. Tre hjelpere leste dokumentene hver for seg: A sjekkliste, B tilgjengelighet og C sensor-blikk. Rapportene og den samlede rapporten ligger i `3-ux/gjennomganger/`. Alle beslutningene er logget i `3-ux/ux-memlog.md`.

| # | Min prompt | Resultat |
|---|---|---|
| 151 | «A+B+C» | Tre hjelpere gikk gjennom DESIGN.md og EXPERIENCE.md. Ingen kritiske funn, 9 høye, 21 middels og 33 lave. Rundt ti av dem var det samme funnet sett av flere |
| 152 | «A» / «jeg skjønner ikke hva alle disse tingene er» / «enig» | Jeg ba om forklaring på hver ting før jeg bestemte meg. Pynten fikk en kutteliste i tre nivåer, og bygges etter kjerneflyten |
| 153 | «1» / «1) ja, 2) a» | Korrektur: KI-en svarer med par av ny og gammel setning. Fjernede setninger nevnes under brevet. Alt det man legger inn, sjekkes når man trykker «Sjekk CV-en min» |
| 154 | «ja» / «ja er enig, men hvordan åpner jeg den linken i chrome?» / «det funker både med tab og med å legge musa over» / «funker det og» | Vinduene, den faste raden, ventetegnet og «i»-boksen virker med tastatur og skjermleser. Jeg testet «i»-boksen selv i Chrome, og den virket, selv om to hjelpere mente at den hadde en feil |
| 155 | «ja det funker for meg så lenge det ser likt ut som nå i vanlig størrelse så er jeg fornøyd» | Siden skal virke ved 320 px og 200 % zoom, men se lik ut ved vanlig størrelse |
| 156 | «Vi lager brevet ditt - det kan ta en liten stund» / «Vil se dem først» / «alle er fine» / «E-posten er ikke gyldig» | Jeg skrev min egen ventetekst og valgte den korte e-postteksten. Jeg ville se de seks fargene fra skissene før jeg godkjente dem. Startsiden starter alltid en ny søknad, og feltene står side om side først fra 1000 px |
| 157 | «ja den husker at du var i testmodus når du kommer tilbake til startsiden» / «etter innlogging kommer du alltid til startsiden» | Testmodus-bryteren husker valget så lenge man er logget inn. Etter innlogging kommer man til startsiden |
| 158 | «ja den er fin, men den inneholder jo kun info fra i dag» / «A» | `3-ux/mine-valg-og-ki-feil.md` er laget for UX. En samlet fil for hele prosjektet lages før innlevering |
| 159 | «jeg vil se dem før jeg godkjenner dem» / «jeg må si jeg ikke helt skjønner hva jeg leser på her» / «ja til alt» | Jeg ville se presiseringene før jeg godkjente dem. KI-en skilte ut de to som endrer det man ser, og jeg godtok alle |
| 160 | «kan vi ta det et og ett steg» / «ja» | Skissene ble oppdatert med endringene fra runde 2, én side om gangen, og jeg så på hver skisse i nettleseren før vi gikk videre. Skissene av modusvalget og resultatsiden viser nå bare forslagene jeg valgte |
| 161 | «ja» (om vinduet ved utlogging etter «Nytt forslag») / «ser bra ut, commit» | Etter «Nytt forslag» er brevet nytt og ikke lastet ned, så vinduet om utlogging kommer igjen |
| 162 | «push» / «fortsett» / «ja» | Skissene ble oppdatert med endringene fra runde 3, én side om gangen. Alle sidene fikk en knapp for nettbrett (768 px) og følger nå den ekte bredden. Jeg sjekket hver skisse i nettleseren før vi gikk videre |
| 163 | «ja» (om Eiriks krav og nøkkelord) | Resultatsiden fikk en Korrektur-variant med Eirik og Fjordbanken. Kravene og nøkkelordene var KI-ens forslag, og jeg godtok dem |
| 164 | «fortsette» / «jA» | Skissene ble flyttet til `mockups/`. Fire hjelpere leste dokumentene, én for struktur og én for språk per dokument |
| 165 | «OK» / «GODTA» / «EN OG EN» | Jeg godtok de rene feilene og flyttingen samlet, men ville ta forslagene som rørte ved mine tekster, ett og ett |
| 166 | «PRØV PÅ NYTT OVER ALT» | KI-en foreslo «Prøv igjen» overalt, men jeg valgte «Prøv på nytt» overalt |
| 167 | «SÅ LENGE JEG HAR EN SIDE SOM SENSOR KAN SE PÅ NÅR JEG GODKJENTE OG KODEREN FINNER HVA FARGENE BRUKES TIL ER JEG FORNØYD» | Fargene fra skissene ble flettet inn i hovedlista etter bruk, og godkjenningen står i `mine-valg-og-ki-feil.md` |
| 168 | «BEHOLDE» (to ganger) / «JA SETT SOM FERDIG» | Jeg beholdt to ting slik de var. DESIGN.md og EXPERIENCE.md er satt til ferdig (`status: final`) |

## 2026-10-27 – Faglærers sesjonslogg og konkurrentanalyse

Verktøy: Claude Code med faglærers skill `sesjonslogg` og BMAD-skillen `bmad-deep-recon` (typen «competitive»). Beslutningene for konkurrentanalysen er logget i `4-konkurrentanalyse/konkurrentanalyse-memlog.md`.

| # | Min prompt | Resultat |
|---|---|---|
| 169 | «git pull» | KI-en hentet `CLAUDE.md` og skillen `sesjonslogg`, som faglærer hadde lagt rett i repoet |
| 170 | «supert, jeg ønsker egentlig å fortsette å logge slik jeg gjør i dag, dajeg ønsker en kontinuitet gjennom hele prosjektet, men at jeg kan ha med sesjonsloggen også siden læreren har kommet med den som en anbefaling. […] Kanskje issues er er hoved også legger vi inn to do der?» / «ja ser bra ut, ønsker også en readme for to do og issues!» | Jeg fortsetter med mine egne logger og bruker sesjonsloggen i tillegg. Jeg foreslo `issues.md` som hovedliste, men KI-en anbefalte `todo.md` fordi den har vært med fra starten, og jeg godtok det. En README i `.logs/kristine/` forklarer begge deler |
| 171 | «ja det ser bra ut, men logs/kristine er det i repoet mitt?» | KI-en forklarte at mappa ligger i repoet, men kan være skjult fordi navnet begynner med punktum |
| 172 | «jeg ønsker også at du kjører en bmad-deep-recon og competetive research om det er en egen ting, dette er noe læreren anbefalte oss å gjøre, skulle helst vært gjort før PRD, men tenker vi kan gjøre det nå og legge inn funnene i en egen mappe så jeg kan vise til dette eventuelt» | Jeg valgte at KI-en skulle gjøre søket selv, sjekke både posisjoneringen og hva vi kan lære, og bare se på de fire konkurrentene fra briefen |
| 173 | «så lenge resultatet ikke endrer på noe vi allerede har laget er det bare å kjøre» | Fem hjelpere søkte i to runder. Differensieringen i briefen holder: ingen av de fire forklarer hvordan poengsummen regnes ut, ingen har KI-korrektur av eget brev med markerte endringer, og ingen støtter norsk. Brief, PRD og UX er ikke endret. Funnene ligger i `4-konkurrentanalyse/` |
| 174 | «COMMIT» / «JA» | Committet, og denne delen av prompt-loggen er skrevet |

## 2026-11-03 – Suksesskriterier, sjekk mot sensorveiledningen og første pull request

Verktøy: Claude Code. Ingen BMAD-skill, bare samtale, nettsøk og GitHub.

| # | Min prompt | Resultat |
|---|---|---|
| 175 | «git pull» | Ingenting nytt fra faglærer |
| 176 | «hvilke mål har vi satt for prosjektet som vi må nå for å lykkes med prosjektet?» | KI-en viste visjonen, de 13 suksesskriteriene og det som aldri kuttes, og sa at jeg lå bak milepælene |
| 177 | «akkurat den tidsplanen er det bare å se bort i fra, men okei så vi har suksesskriterier, det er det viktigste for meg» | KI-en måler nå fremdriften mot suksesskriteriene, ikke mot milepældatoene |
| 178 | «ikke helt ennå, er synes du produkt briefen min og prd min er bra?» | Ærlig vurdering: suksesskriteriene kan testes, differensieringen er ærlig og nødlisten er god. Fem bekymringer: stort omfang, strengt «tre av tre» med ekte KI, fasit som skjønnsvurdering, medstudent til kriterium 13 og ingen kilde på ATS |
| 179 | «kan du lagre disse bekymringene?» | Lagt inn i `todo.md` |
| 180 | «takk, videre kan du se om det jeg har gjort passer til sensorveiledningen?» | Planleggingen og prosessen passer godt. Fem hull: arkitektur og stories mangler, ingen branch eller PR ennå, README lenket ikke til alt, milepælene var ikke forklart, og NFR-8 manglet «hvem den er for» |
| 181 | «4) hvor ligger denne listen? skal den være synlig for læreren?» / «okei, A ikke hatt tid og ventet på at læreren skal begynne med sitt prosjekt så jeg kan følge undervisningen» | Jeg valgte å beholde milepælene og legge til en merknad med min forklaring, i stedet for å slette dem |
| 182 | «readme må også oppdateres så den viser til alt» | README lenker nå til UX, konkurrentanalysen, sesjonsloggene og TO DO, i en ny seksjon om prosess og KI-bruk |
| 183 | «ja vi må jo ha med en hvem den er for, trodde dette sto både i brief og prd?» | Målgruppen sto der, men NFR-8 sa ikke at README skal fortelle det. **KI-feil:** KI-en laget en branch uten å spørre meg først |
| 184 | «jeg skjønner ikke dette med main og branch, trodde dette ikke kom før kodingen?» / «A» / «ferdig, git pull» | KI-en forklarte main, branch og pull request. Jeg valgte å prøve det nå. Første pull request (PR #1), som jeg merget selv på GitHub |
| 185 | «står det beskrevet hvorfro vi gjorde denne mergen? det er jo en litt rar merge» | Grunnen står i PR #1 og i commit-meldingen. Merge-commiten viser bare til PR-en |
| 186 | «få se bekymringene på nytt» / «nei, men jeg ønsker å løse dem» | Vi gikk gjennom de fem bekymringene én og én |
| 187 | «1) er forsåvidt enig, min forståelse på læreren er at denne uken blir vi ferdig han ferdig med UX og arkitektur […] er 22 november mulig da?» / «ja det er bedre» | KI-en foreslo at hele flyten skulle virke 22. november. Jeg spurte om det var mulig, og etter å ha regnet på helgene sa KI-en at det var for tidlig. Nå er det to sjekkpunkter i risikotabellen i PRD-en: 22. og 29. november |
| 188 | «videre til 2) hva er sannsynligheten for at vi ikke får det til? og er det bedre å være føre-var?» / «ja» | Gap-analysen har størst risiko. Plan B ligger i del 5 i PRD-en. Promptene testes tidlig når de ekte KI-svarene til testmodus lages (FR-38) |
| 189 | «ok» | NFR-3: fasiten skal ha en kort begrunnelse for hvert krav |
| 190 | «kan hvem som helst gjøre dette? ettersom at jeg studerer på nett kjenner jeg ingen andre på studie» / «ja det er bra, det blir en kollega» | Kriterium 13 sier nå «en person som ikke kjenner prosjektet» i stedet for «en medstudent» |
| 191 | «det er greit, beholde nøkkelord» | Kilde på ATS fra Harvard Business School lagt til i brief og PRD. **KI-feil:** KI-en sa først «over 90 % av arbeidsgiverne», men da kilden ble sjekket, var det 63 %, og over 90 % av dem. Tallet 88 % fra omtalene fantes ikke i kilden |
| 192 | «videre så lurer jeg på om det analysen vi gjorde deep recon som havnet under konkurrentanalyse kræsjer med noe vi har laget så langt» / «1) hva mener du med dette? […]» / «okei men hvis vi kjører en ny analyse, og det har kommet endringer vil dette få konsekvenser for oss?» / «okei da er jeg enig i endringene» | Ingen motsigelser. PRD-en fikk en forsiktig formulert setning om norsk og KI-korrektur som fortrinn, og et krav om kjente begrensninger i README (NFR-8). Konkurrentanalysen sier nå hva den førte til |
| 193 | «jeg skjønte ikke helt dette med NRF-8» / «vi kan oppdaterer readme nå da, sånn at den har alt som den skal inneholde» / «supert» | README fikk det som er sant nå (hva nettsiden gjør, hvem den er for og kjente begrensninger), og overskrifter merket «kommer» for resten, slik at den ikke beskriver kode som ikke finnes |

**Hva jeg lærte om å styre KI-en:** Under PRD-arbeidet oppdaget jeg at jeg er veldig nøye og vil se alt KI-en gjør til punkt og prikke. Det gir kontroll, men tar mye tid. For å bli ferdig i tide må jeg stole mer på KI-ens avgjørelser i det som er lett å rette, og heller bruke tiden på det som er viktig.

**3. november:** Lært hvordan man gjennomfører en PR, med branch og main. Ble også påminnet at det er viktig å sjekke kildene ordentlig før man tar dem i bruk.

## 2026-11-04 – Arkitektur

Verktøy: Claude Code med BMAD-skillen `bmad-architecture` (veiledet). Alle beslutninger er logget i [`arkitektur-memlog.md`](5-arkitektur/arkitektur-memlog.md).

| # | Min prompt | Resultat |
|---|---|---|
| 194 | `/bmad-architecture` | KI-en leste PRD, addendum, UX og TO DO, og spurte om arbeidsmåte og hvem som skal lese dokumentet |
| 195 | «1) Veiledet 2) altså dette skal også inn i github og skal være synlig for lærer og sensor også» | Veiledet arbeidsmåte. Kopi i `my-project/5-arkitektur/` |
| 196 | «jeg har aldri kodet før så alt dette er nytt, det som er viktigst for meg er hva som er enklest, men som kan levere ett godt resultat» | Python + Flask, ett språk for hele nettsiden |
| 197 | «1) jeg vet ikke, jeg har laget en bruker slik at jeg kan bruke claude code […] Jeg ønsker ikke bruke mer enn 250kr. 2) kan bruke opus. 3) hva betyr .env? og 4) hvordan vet jeg når jeg trekkes […]» | Claude Opus 5.5. Tak på 250 kr med forhåndsbetalt kreditt og auto-reload slått av. Pris per KI-kall vises i terminalen. KI-en forklarte `.env` |
| 198 | «Ja pypdf høres bra ut» | pypdf for å lese PDF. Kolonner og tabeller prøves først, ellers blir det en kjent begrensning |
| 199 | «1) ser bra ut 2) stusser litt over denne med formatet på KI-svaret i korrektur […] stusser også over neste med arbeidsgiver i filnavnet? Kan du ta meg kjapt gjennom FR-34 igjen […] 3) da mener du at det skal være en begrunnelse for hvilke endringer som er gjort i CV'en […]» | Lagdelingen godkjent. KI-en forklarte at formatet er dataene bak UX-visningen, at filnavnet allerede var bestemt i UX, og hvordan testmodus vasker teksten |
| 200 | «2a og 2b da skjønner jeg, 3) ja det hørtes veldig bra ut, men enig at det legges til dersom tid» | «Kort grunn ved hver endring» settes under «Gjøres hvis det blir tid» i PRD-en |
| 201 | «ja du kan gjøre alt sammen, du trenger ikke lage word kopi […] feil nummer to om økt, hva mener du med det og dette med å runde opp osv med 12,5% er dette for designet?» | KI-en forklarte økten og avrundingen. Arkitekturen satt til ferdig, PRD og UX fikk 5 MB, og alt ble kopiert hit. **KI-feil:** se [mine valg og KI-feil](5-arkitektur/mine-valg-og-ki-feil.md) |
| 202 | «fått dette av læreren min, jeg begynte med å logge inn på vercel, men når jeg skal sjekke innstillingene finner jeg ikke alle innstillingene» / «okei så vercel skal jeg egentlig ikke bry meg om?» | KI-en viste hvor innstillingene er skjult, men rådet meg til å vente, fordi det ikke finnes kode ennå, og fordi Vercel passer dårlig med øktene, databasen og API-nøkkelen. GitHub CLI var allerede installert og innlogget |
| 203 | «kan du formulere en kort melding til læreren angående vercel» / «kortere og mindre teknisk» / læreren svarte at det «IKKE er et krav» | Vercel er ikke et krav, og nettsiden kjøres lokalt etter README. Svaret er ført inn i beslutningsloggen for arkitekturen |
| 204 | «kan du nå da sjekke at vi ligger i stand til å svare på sensorveiledningen på en god måte?» / «1) A til de andre) supert» | Godt dekket, men KI-en fant at lærerens CI bare kjører testene i `backend/`. Arkitekturen fikk mappa `backend/`, regel AD-15 (sporbarhet fra plan til kode) og konvensjoner for ryddig kode, testplan og README |

## 2026-11-07 – Epics og stories

Verktøy: Claude Code med BMAD-skillen `bmad-create-epics-and-stories`. Planen ligger i [`6-epics-og-stories/`](6-epics-og-stories/).

| # | Min prompt | Resultat |
|---|---|---|
| 205 | `/bmad-create-epics-and-stories` / «hva er steg 1?» | KI-en forklarte steg 1: kravene fra PRD, UX og arkitekturen samlet i fire lister (38 FR, 12 NFR, tilleggskrav fra arkitekturen og 24 UX-krav) |
| 206 | «jeg har ikke godkjent den» / «c» | **KI-feil:** KI-en sa at steg 1 var godkjent fordi det sto i fila, men jeg hadde ikke godkjent det. Kravlistene ble lagt fram på nytt, og jeg godkjente dem |
| 207 | «hvis jeg forstår rett nå så er epics og stories kodingen?» | KI-en forklarte at epics og stories er planen for kodingen, ikke selve kodingen |
| 208 | «sånn jeg ser det er det jo fler av sidene som mangler i epicsen, typ startsiden?» / «dette ser bra ut, C» | Epicene var skrevet ut fra kravnumrene, så sidene var vanskelige å se. Hver epic fikk en linje «Sider:», og jeg godkjente de 8 epicene |
| 209 | «JA» / «Det er enkelte ting her jeg ikke henger med på, mye linker osv så for meg blir det rotetem men det ser jo for så vidt greit ut» / «har du en enkel epic 1» / «epic 1 ser bra ut, det som er bestemt av deg ser også bra ut» | Storiene ble vist med mange koder og filnavn. Nå får jeg en enkel utgave i chatten, og detaljene står bare i fila for den som skal kode |
| 210 | «ja, eneste jeg lurer på er hvor startsiden er, for nå går vi rett fra innlogging til modusvalg ser det ut som (full generering/ forbedre)» / «ja gjør det» | KI-en viste at startsiden bygges i tre runder (Epic 1, 2 og 4). Tittelen på story 2.4 ble tydeligere |
| 211 | «hva mente du med koden mot claude» / «ja» | KI-en forklarte delen av nettsiden som sender teksten til Claude og tar imot svaret, og hvorfor den kommer før bryteren |
| 212 | «ja» / «nei det er fint» / «ja» | Epic 3–8 godkjent. Pynten kommer etter punktene på nødlisten |
| 213 | «synes du jeg skal la flere agenter se på det?» / «C» | KI-en rådet meg til å gå rett til sluttsjekken i stedet for Party Mode, fordi grunnlaget allerede var gjennomgått. Sjekken fant og rettet tre stories som ventet på en senere story |
| 214 | `/code-review` / `/effort max` / «nå som vi har satt max, kan du ta en ny sjekk?» | **KI-feil:** Den første sluttsjekken så bare etter kravnumre. Den grundige sjekken leste kravteksten og fant 8 feil (se [mine valg og KI-feil](6-epics-og-stories/mine-valg-og-ki-feil.md)). `/code-review` fant feil i loggen fra forrige økt |
| 215 | «1) ok 2) ok 3) hva mener du med feil type? 4) ok 5) ok 6) ok 7) ok 8) ok og ok til de små tilleggene» / «c» | Alt rettet, og planen har 31 stories. KI-en forklarte at «feil type» er en fil som ikke er PDF, og at `.gitignore` ville skjult Word-filen |
| 216 | `/bmad-sprint-planning` | KI-en sjekket at planen er klar til koding (PRD, UX, arkitektur og epics henger sammen) og laget `sprint-status.yaml` med alle 31 stories. Den fant ett lite hull: kriterium 5 trenger PDF ut, som står på nødlisten |
| 217 | «kan du sjekke at vi ligger riktig an med tanke på sensorveiledning, og om det står noe om refleskjonsrapporten i denne sensorveiledningen?» / «ja» | KI-en sjekket repoet mot de sju kriteriene og fant at vi ligger godt an. Refleksjonsrapporten (30 %) nevnes bare kort og manglet i planen, så den kom inn i TO DO. README fikk lenker til epics, sprint-status og mine valg i epics |
| 218 | «Her får du den slik at du kan lagre den, og ta med deg ting på veien mens vi jobber» (limte inn malen for refleksjonsrapporten) | Malen ble lagret, sammen med en notatfil der KI-en samler stoff underveis (KI-feil, utfordringer og lærdommer), sortert etter delene i malen |
| 219 | «usikker på om dette skal inn på github ettersom at det ikke er en del av del 1» / «ja» | KI-en anbefalte å holde malen og notatene utenfor GitHub, fordi de hører til del 2 og malen er faglærers dokument. Mappen ble lagt i `.gitignore` før den ble pushet, og ligger bare på min PC |

## 2026-11-08 – Story 1.1: Nettsiden starter fra en ny kopi av repoet

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/), og koden i [PR #2](https://github.com/IBE160-2026/G68-grande/pull/2).

| # | Min prompt | Resultat |
|---|---|---|
| 220 | `/bmad-build` / «Ja, story 1.1» / «Ja, bruk dem» (hjelpeagenter) | KI-en laget en egen branch og et sammendrag av planene for epic 1, og skrev planen (spec) for story 1.1 |
| 221 | «Behold samlet» / «Godkjenn og fortsett» | Planen var lengre enn anbefalt, men jeg valgte å holde den samlet fordi alt er grunnmuren. En hjelpeagent kodet storyen, og tre andre leste koden kritisk. **KI-feil:** 8 av 25 funn var ekte og ble rettet, blant annet port 5000 på Mac og en test som manglet for tomme verdier i `.env` (se [spec-en](8-koding/spec-1-1-nettsiden-starter-fra-en-ny-kopi-av-repoet.md)) |
| 222 | «jeg skjønte ikke hva jeg skulle gjøre i den andre terminalen» | KI-en startet nettsiden for meg i stedet, så jeg bare trengte å åpne adressen i nettleseren |
| 223 | «jeg får opp verktøyvinduet, men får ikke den til mobilstørrelse» / «jeg fikk det til nå, hadde ikke åpnet verktøysiden helt» | KI-en forklarte mobil-ikonet i verktøyvinduet (F12). Jeg sjekket siden ved 375 px |
| 224 | «ja det ser veldig bra ut! regner med at startsiden ikke er ferdig, da det i de neste stegene kommer mer om begynn søknad og KI-samtykke osv?» | KI-en bekreftet at startsiden bygges videre i story 1.2–1.4, 2.4 og 4.3 |
| 225 | «push» / «jeg har flettet nå» | Branchen ble pushet og PR #2 laget. CI var grønn på Linux og Windows, og jeg flettet PR-en. Story 1.1 er satt til ferdig |
| 226 | «du kan pushe, husk å ha med promptlog og memlog også om det er nødvendig […] skulle gjerne hatt at PR #2 heter Story 1.1 ferdig eller noe i den duren der. Skal jeg trykke på den knappen som heter delete branch nå?» | Prompt-loggen ble oppdatert, og planen og kodegjennomgangen ble kopiert til `8-koding/`. PR #2 fikk nytt navn |

## 2026-11-08 – Story 1.2: Logge inn med testbrukeren

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-1-2-logge-inn-med-testbrukeren.md), og koden i [PR #3](https://github.com/IBE160-2026/G68-grande/pull/3).

| # | Min prompt | Resultat |
|---|---|---|
| 227 | `/bmad-build` / «1.2» | KI-en laget en egen branch og skrev planen (spec) for story 1.2: database med testbrukeren, innloggingssiden og innlogging som krav for startsiden |
| 228 | «Behold hele» / «Godkjenn og fortsett» / «Ja, bruk agenter» | Planen var lengre enn anbefalt, men jeg holdt den samlet. En hjelpeagent kodet storyen, og tre andre leste koden kritisk. **KI-feil:** 9 av 19 funn var ekte og ble rettet, blant annet en test som aldri kunne feile (sjekk av at passordet ikke logges), at knappen fortsatt hoppet ved redusert bevegelse, og at «testmodus på» sto to steder (se [spec-en](8-koding/spec-1-2-logge-inn-med-testbrukeren.md)) |
| 229 | «du kan starte den for meg» / «det det ser bra ut, alt funker, push!» | KI-en startet nettsiden, og jeg prøvde testbrukeren, tomme felt og feil passord i nettleseren. Branchen ble pushet og PR #3 laget |
| 230 | «jegg har flettet nå» | CI var grønn på Linux og Windows, og jeg flettet PR #3. Story 1.2 er satt til ferdig, og sprint-statusen og TO DO er oppdatert |
## 2026-11-08 – Story 1.3: Registrere seg som ny bruker

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-1-3-registrere-seg-som-ny-bruker.md), og koden i [PR #4](https://github.com/IBE160-2026/G68-grande/pull/4).

| # | Min prompt | Resultat |
|---|---|---|
| 231 | `/bmad-build` / «1.3» | KI-en laget en egen branch og skrev planen (spec) for story 1.3: registreringssiden, alle feilmeldingene og lenkene mellom innlogging og registrering |
| 232 | «Behold hele» / «Godkjenn og fortsett» / «Ja» (hjelpeagenter) | Planen var lengre enn anbefalt, men jeg holdt den samlet. En hjelpeagent kodet storyen, og tre andre leste koden kritisk. **KI-feil:** 3 av 16 funn var ekte og ble rettet, alle i testene: sjekken av at ingenting hentes utenfra, så ikke på den nye siden, testen av escaping kunne bestått selv om e-posten forsvant, og koblingen av «Minst 8 tegn» og feilteksten ble ikke testet ved for kort passord (se [spec-en](8-koding/spec-1-3-registrere-seg-som-ny-bruker.md)) |
| 233 | «ja start siden for meg» / «det funket utmerket, push» | KI-en startet nettsiden, og jeg prøvde ny bruker, alle feilene og innlogging med den nye brukeren i nettleseren. Branchen ble pushet og PR #4 laget |
| 234 | «flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #4. Story 1.3 er satt til ferdig, og sprint-statusen og TO DO er oppdatert |

## 2026-11-08 – Story 1.4: Logge ut, og bare innloggede kommer inn

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-1-4-logge-ut-og-bare-innloggede-kommer-inn.md), og koden i [PR #5](https://github.com/IBE160-2026/G68-grande/pull/5).

| # | Min prompt | Resultat |
|---|---|---|
| 235 | `/bmad-build` / «1.4» | KI-en laget en egen branch og skrev planen (spec) for story 1.4: «Logg ut» i hjørneraden, «Du må logge inn først» når man ikke er logget inn, og en test som går gjennom alle sidene |
| 236 | «Beholde hele» / «Godkjenn og fortsett» | Planen var lengre enn anbefalt, men jeg holdt den samlet. En hjelpeagent kodet storyen, og tre andre leste koden kritisk. **KI-feil:** 6 av 19 funn ble rettet. Den viktigste: trykket man tilbake rett etter innlogging, sto «Du må logge inn først» og «Logg ut» på samme side. Meldingen kom også for alle verdier i adressen, og en test for gammel cookie på innloggingssiden manglet. Ett funn er utsatt til README (se [spec-en](8-koding/spec-1-4-logge-ut-og-bare-innloggede-kommer-inn.md)) |
| 237 | «denne siden fungerer ikke» | Nettsiden kjørte ikke. KI-en startet den, og jeg prøvde innlogging, «Logg ut» og «Du må logge inn først». Alt virket |
| 238 | «det virket ikke, jeg kommer tilbake til velkommen» / «det fungerer ikke nå heller» / «Lite skript» | **KI-feil:** tilbakeknappen etter utlogging viste fortsatt «Velkommen». Beskjeden til nettleseren om ikke å lagre sidene holder ikke i nyere Chrome og Edge, og det andre forsøket (å be nettleseren slette lagrede sider) hjalp heller ikke. Jeg valgte et lite skript som laster siden på nytt, og da sender serveren til innloggingen |
| 239 | «ja nå stemmer det, push» | Tilbakeknappen virket med skriptet. Branchen ble pushet og PR #5 laget |
| 240 | «flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #5. Story 1.4 og hele epic 1 er satt til ferdig, og sprint-statusen og TO DO er oppdatert |

## 2026-11-08 – Retrospektiv for epic 1

Verktøy: Claude Code med BMAD-skillen `bmad-retrospective`. Dokumentet ligger i [`8-koding/`](8-koding/epic-1-retro-2026-11-08.md).

| # | Min prompt | Resultat |
|---|---|---|
| 241 | «du kan lukke den nå, og ja vi kjører en retrospectiv» | KI-en stoppet nettsiden, samlet commitene, PR-ene, spec-ene og sesjonsloggene for epic 1, prøvde hele flyten med en ekte server, og lot tre hjelpere gå gjennom all koden i epicen samlet. Ingen feil for brukeren, men 4 småting i koden bør ordnes før epic 2, og bredde og zoom er bare delvis prøvd |
| 242 | «Hva mente du med punkt 1?» / «ok til startsiden» | KI-en forklarte at økten ryddes to steder i koden, og hva som skjer når man er innlogget og åpner innloggingen. Jeg valgte at man da sendes til startsiden |
| 243 | «vil dette med startsiden dersom du er logget inn fra før stride imot PRD?» | KI-en sjekket PRD-en, UX og arkitekturen: det strider ikke imot noe, det fyller et hull i planen |
| 244 | «Godkjent med punkter» / «jeg ønsker at du gjør rettingene nå» | Epic 1 er godkjent med 7 åpne punkter i sprint-statusen. De fire småtingene i koden rettes nå i en egen PR |
| 245 | «Samlet i én PR» / «Godkjenn og fortsett» | KI-en laget en egen branch og plan for de fire rettingene. En hjelpeagent kodet dem, og tre andre gikk gjennom koden. **KI-feil:** to tester sjekket noe som alltid var sant (testen slettet selv det den skulle sjekke at ble slettet), og sjekken av lagene i koden forbød ikke biblioteker som leser filer eller går på nett, selv om arkitekturen sier det. Begge er rettet. 152 tester |
| 246 | «jeg kommer ikke til velkommen når jeg skriver inn 127.0.0.1:5000/logg-inn …» / «da skjønner jeg, det funket nå» | Serverloggen viste at jeg ikke var logget inn: nettsiden var startet på nytt, og da glemmer den alle innlogginger. Etter ny innlogging virket det |
| 247 | «det funker med bredden også» / «ja fikk også prøvd zoom, push» | Jeg prøvde 320 px, 768 px og 200 % zoom, og alt så riktig ut. Branchen ble pushet, og PR-en ble laget |
| 248 | «flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #6. Punkt 1–5 fra retrospektiven er krysset av i sprint-statusen og TO DO. Punkt 6 og 7 (arbeidsmåten) gjelder fra story 2.1 |

## 2026-11-08 – Story 2.1: Telleregelen for nøkkelordtreff

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-1-telleregelen-for-nokkelordtreff.md), og koden i [PR #7](https://github.com/IBE160-2026/G68-grande/pull/7).

| # | Min prompt | Resultat |
|---|---|---|
| 249 | `/bmad-build` / «2.1» / «Ja, bruk hjelpeagenter» | KI-en laget en egen branch, en hjelpeagent samlet det viktigste for epic 2 i [`epic-2-context.md`](8-koding/epic-2-context.md), og KI-en skrev planen (spec) for telleregelen |
| 250 | «er du ferdig eller skjedde det en feil nå» | **KI-feil:** KI-en stoppet midt i arbeidet uten å si fra, rett før den skulle skrive planen. Ingenting var feil, og den fortsatte |
| 251 | «Behold hele» / «Godkjenn og fortsett» | En hjelpeagent kodet telleregelen, og tre andre leste koden kritisk. **KI-feil:** alle testene var grønne, men de ville ikke oppdaget tre feil i selve regelen: om grensen på 4 tegn ble flyttet, om «SQL» ga treff i «MySQL», eller om «C++» ga treff i en CV med bare «C». 21 funn: 6 rettelser i testene, 2 punkter utsatt (tekst fra PDF i story 6.1 og en ny linje i README i story 8.1), resten avvist med begrunnelse. 175 tester |
| 252 | «ja» | Branchen ble pushet, og PR #7 ble laget med merknad om KI-feilene |
| 253 | «hvorfor lager vi ikke alt bare på main da?» / «ja ta det med til refleksonsrapport» | KI-en forklarte at branch og PR gir en CI-sjekk før koden kommer inn i main og et spor sensor kan følge (kriterium 1 og 3), selv når jeg jobber alene. Jeg beholdt arbeidsmåten, og forklaringen er lagt inn i notatene til refleksjonsrapporten |
| 254 | «Pull request successfully merged and closed» / «pleier også å få en sånn delete knapp» | CI var grønn på Linux og Windows, og jeg flettet PR #7. Branchen ble ikke slettet automatisk, og knappen for å slette den manglet, fordi jeg hadde pushet to commits (rad 253 og loggen) etter at PR-en var flettet. GitHub viser ikke knappen når branchen har noe som ikke er flettet. KI-en la de to endringene inn i main for hånd. Story 2.1 er satt til ferdig, og sprint-statusen og TO DO er oppdatert |
| 255 | «hvorfor skal du slette dem? eller er det fordi de allerede er i main?» / «du kan pushe og slette branchene» | KI-en forklarte at en flettet branch bare er en kopi av noe som alt er i main, og at PR-ene og historikken blir liggende. Branchene ligger under organisasjonen, på github.com/IBE160-2026/G68-grande/branches. Main ble pushet, og de flettede branchene for story 1.3, 1.4 og 2.1 ble slettet på GitHub og lokalt |

## 2026-11-08 – Story 2.2: Fiktive testdata og fasit for første testcase

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-2-fiktive-testdata-og-fasit-for-forste-testcase.md), og koden i [PR #8](https://github.com/IBE160-2026/G68-grande/pull/8).

| # | Min prompt | Resultat |
|---|---|---|
| 256 | `/bmad-build` / «2.2» / «Ja, hele økta» | KI-en laget en egen branch og skrev planen (spec) for testdataene: en fiktiv student-CV og en annonse for junior utvikler med tydelige hull (blant annet SQL og førerkort), en fasit, to håndlagde KI-svar og en test som sjekker at fasiten og telleregelen gir samme prosent |
| 257 | «Godkjenn og fortsett» | En hjelpeagent laget utkastet (7 av 11 nøkkelord = 64 %), og tre andre gikk gjennom det. **KI-feil:** testen sjekket bare nøkkelordene som er treff, så «MySQL» i CV-en kunne gitt «SQL = Nei» uten at noe feilet. Tabellen med kravene ble aldri lest, en tom arbeidsgiver ble godtatt, og README beskrev innliming i testmodus som om den alt fantes. KI-en tømte også fasiten ved en feil da den prøvde om testen virket, men la den tilbake fra en kopi. 14 funn: 6 rettet, 8 avvist med begrunnelse. 182 tester |
| 258 | «kan du åpne alle for meg» / «push» | KI-en åpnet CV-en, annonsen og fasiten i Notisblokk, og jeg leste dem og godkjente innholdet. Branchen ble pushet, og PR #8 ble laget med merknad om KI-feilene |
| 259 | «da var den flettet, ser vi kun har 5 prosent igjen til vi når 100 så venter med 2.3» | CI var grønn, og jeg flettet PR #8. Story 2.2 er satt til ferdig, og sprint-statusen og TO DO er oppdatert. Story 2.3 venter til neste økt, fordi bruksgrensen hos Claude snart var nådd |

## 2026-11-09 – Story 2.3: Testmodus kjenner igjen testdataene

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-3-testmodus-kjenner-igjen-testdataene.md), og koden i [PR #9](https://github.com/IBE160-2026/G68-grande/pull/9).

| # | Min prompt | Resultat |
|---|---|---|
| 260 | `/bmad-build` «2.3, åpne spec-en når den er klar så jeg kan lese den» | KI-en skrev planen (spec) og åpnet den i Notisblokk: testmodus vasker teksten (mellomrom, linjeskift og store bokstaver betyr ikke noe) og kjenner igjen testdataene, CV-en avgjør testcaset, feilen havner på riktig felt, og de ferdige KI-svarene sjekkes før de brukes. KI-en valgte selv at begge feltene får feil når både CV og annonse er feil |
| 261 | «Behold samlet» / «Godkjenn og fortsett» | KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. **KI-feil:** et KI-svar der alle nøkkelordene var tomme tekster, ble godtatt og ville krasjet senere i tellingen, selv om testen for testdataene hadde en strengere regel. Akseptansekriteriet «ingen advarsel om `TestKI`» var bare sjekket én gang for hånd, og ingenting ville stoppet det hvis det ble brutt. 15 funn: 6 rettet, 9 avvist med begrunnelse. 231 tester |
| 262 | «ja supert» | Branchen ble pushet, og PR #9 ble laget med merknad om KI-feilene |
| 263 | «da var det flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #9. Story 2.3 er satt til ferdig, og sprint-statusen og TO DO er oppdatert. Branchen ble slettet på GitHub da PR-en ble flettet, og de flettede branchene for story 2.2 og 2.3 er slettet på PC-en |

## 2026-11-09 – Story 2.4.1: Flyten fra startsiden til innleggingen

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-4-1-flyten-fra-startsiden-til-innleggingen.md), og koden i [PR #10](https://github.com/IBE160-2026/G68-grande/pull/10).

| # | Min prompt | Resultat |
|---|---|---|
| 264 | `/bmad-build` «2.4 legg ved spec-en så jeg kan lese den først» / «kan du åpne specen» | KI-en skrev planen (spec) for hele story 2.4 og åpnet den. Den var på ca. 2500 tokens, over grensen på 1600. KI-en tok selv tre valg jeg ville se i nettleseren: innleggingssiden har bare overskriften til story 2.5, bryteren er låst på også med API-nøkkel fram til Epic 4, og «Tilbake» står til venstre slik epics-fila sier (i skissen står den i midten) |
| 265 | «går det an å dele den i to?» / «okei blir det 2.4.1 og 2.4.2 da typ?» | KI-en foreslo å dele mellom flyten (søknaden i økten, stegene, «Begynn å lage søknad», modusvalget og innleggingssiden) og det som viser testmodus (bryteren, teksten og merkelappen). 2.4.2 er skrevet ned i lista over utsatt arbeid, og story 2.4 er ferdig når begge er flettet |
| 266 | «supert, da kan du begynne når du er klar» | KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. **KI-feil:** noen testbeskrivelser lovet mer enn testen sjekket (for eksempel «ingen annen knapp har større skrift»), og to tester ville feilet på framtidig tekst som inneholder «Velg» eller «Korrektur». 13 funn: 3 rettet, 9 avvist med begrunnelse og 1 utsatt (CSRF, som gjelder hele nettsiden). 272 tester |
| 267 | «start nettsiden så jeg får prøvd» / «det ser veldig bra ut, stopp nettsiden» | KI-en startet nettsiden og åpnet den i nettleseren. Jeg prøvde startsiden, modusvalget, innleggingen, «Tilbake» og smal skjerm, og alt så bra ut |
| 268 | «push» / «flettet» | Branchen ble pushet, og PR #10 ble laget med merknad om KI-feilene. CI var grønn på Linux og Windows, og jeg flettet PR-en. Story 2.4.1 er satt til ferdig i TO DO. Story 2.4 står fortsatt som påbegynt i sprint-statusen, fordi 2.4.2 gjenstår |

## 2026-11-09 – Story 2.4.2: Testmodus på startsiden og merkelappen

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-4-2-testmodus-pa-startsiden-og-merkelappen.md), og koden i [PR #11](https://github.com/IBE160-2026/G68-grande/pull/11).

| # | Min prompt | Resultat |
|---|---|---|
| 269 | `/bmad-build` «2.4.2» | KI-en skrev planen (spec) for andre halvdel av story 2.4: bryteren «Testmodus» på startsiden, «Mangler API-nøkkel, se README», teksten om testmodus og merkelappen «Testmodus» på de andre sidene. Den var på ca. 1900 tokens, litt over grensen på 1600, men med bare ett mål. KI-en tok selv to valg: bare sporet på bryteren er blekt (ordet «Testmodus» har full farge), og teksten om testmodus står over den store knappen, som i skissen |
| 270 | «Godkjenn og fortsett» | KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. **KI-feil:** KI-en brukte først en fast høyde på bryteren, som en test fra før ikke tillater. Bryteren var usynlig i Windows' høykontrastmodus, en kommentar lovet at skjermlesere leser teksten opp når den kommer (den kommer med siden), og en test skrev rett i øktlageret, samme type feil som i 2.4.1. 14 funn: 8 rettet og 6 avvist med begrunnelse. 288 tester |
| 271 | «kan du åpne siden for meg» / «det ser bra ut!» | KI-en startet nettsiden og åpnet den i nettleseren. Jeg prøvde bryteren, Tab til bryteren, merkelappen på modusvalget og innleggingen og smal skjerm, og alt så bra ut |
| 272 | «push» / «flettet» | Branchen ble pushet, og PR #11 ble laget med merknad om KI-feilene. CI var grønn på Linux og Windows, og jeg flettet PR-en. Story 2.4 (både 2.4.1 og 2.4.2) er satt til ferdig i TO DO og i sprint-statusen |

## 2026-11-09 – Story 2.5.1: Innleggingssiden

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-5-1-innleggingssiden.md).

| # | Min prompt | Resultat |
|---|---|---|
| 273 | `/bmad-build` «2.5 åpne spec-en sånn ta jeg kan lese den først» | KI-en skrev planen (spec) for hele story 2.5 og åpnet den i Notisblokk. Den var på ca. 2800 tokens, langt over grensen på 1600, og KI-en foreslo å dele den i to, som med 2.4 |
| 274 | «1» (dele) | KI-en skrev en ny spec for 2.5.1 (innleggingssiden: feltene, «Lim inn tekst», søppelbøtta, feilboksen og «Tilbake») og la 2.5.2 (analysen og resultatsiden) i lista over utsatt arbeid |
| 275 | «1» (Godkjenn og fortsett) / «hva skjedde?» | KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. Jeg spurte hva som skjedde da ruff fant feil: det var bare linjeskift og rekkefølgen på importer, som ruff rettet selv. **KI-feil:** to skjermlesertekster ble feil første gang («Tøm cV-feltet»), en test slo av testmodus uten å se at søknaden da forsvant, en test sjekket `hidden` på feil element og kunne aldri feile, og en CSS-regel for innleggingen gjaldt alle knapperader. 20 funn: 5 rettet, 14 avvist med begrunnelse og 1 utsatt (ingen nettlesertester av skriptet). 332 tester |
| 276 | «åpne nettsiden» / «… trykker på lenken … så skjer det ingenting» | KI-en startet nettsiden. Jeg prøvde alt, og fant at en lenke i feilboksen så ut til å ikke gjøre noe. **KI-feil:** fokus gikk til riktig knapp, men nettleseren viser ikke fokusringen etter et museklikk. KI-en la til en synlig ring og en test. Etterpå virket alt. 333 tester |
| 277 | «… forrige PR … det ikke gikk helt som det skulle» / «ja» / «flettet» | KI-en fant at PR #11 var grønn, men at to kjøringer på `main` etterpå manglet jobber. Det var en midlertidig feil hos GitHub, og alle jobbene som kjørte, var grønne. KI-en kjørte CI på `main` på nytt (grønn), pushet branchen og laget PR #12 med merknad om KI-feilene. CI var grønn på Linux og Windows, og jeg flettet PR-en. Story 2.5.1 er satt til ferdig i TO DO. Story 2.5 står fortsatt som påbegynt i sprint-statusen, fordi 2.5.2 gjenstår |

## 2026-11-09 – Story 2.5.2: Analysen og første resultatside

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-5-2-analysen-og-forste-resultatside.md).

| # | Min prompt | Resultat |
|---|---|---|
| 278 | `/bmad-build` «2.5.2» | KI-en fant planen for 2.5.2 i lista over utsatt arbeid og skrev spec-en. Den var på ca. 1550 tokens, under grensen på 1600, og hadde ingen åpne spørsmål |
| 279 | «… 7 av 11 =64% kun gjelder for test. og at vi senere skal kode for at man kan legge inn sin egen tekst og KI går over?» | KI-en bekreftet at tallet kommer fra testcase 1. Egen tekst og ekte KI kommer i Epic 4, og prosenten regnes alltid med telleregelen fra listen KI-en gir |
| 280 | «1» (Godkjenn og fortsett) | KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. **KI-feil:** testen for fasiten var låst til «7 av 11 = 64 %» selv om tallene skulle leses fra `fasit.md` (den ville feilet når fasiten endres i Epic 4), noen tester sammenlignet HTML med vanlig tekst, og en kommentar sa at søknaden ikke endres før KI-svaret, selv om feltene alt var lagret. 14 funn: 9 rettet, 3 avvist med begrunnelse og 2 utsatt til Epic 4. 361 tester |
| 281 | «åpne siden er du snill» / «dette ventetegnet også kommer vel etter hvert …» / «jeg er ferdig det så bra ut» | KI-en startet nettsiden og åpnet den i nettleseren. Ventetegnet kommer i story 2.7. Jeg prøvde resultatsiden, F5, `/resultat` rett etter innlogging og smal skjerm, og alt så bra ut |
| 282 | «ja push og ja 2.7 fikser det» / «flettet» | KI-en pushet branchen og laget PR #13 med merknad om KI-feilene. Jeg bestemte at låsingen av knappen i story 2.7 løser «to trykk samtidig», som var avvist i både 2.5.1 og 2.5.2 (retro-punkt 7). CI var grønn på Linux og Windows, og jeg flettet PR-en. Story 2.5 (både 2.5.1 og 2.5.2) er satt til ferdig i TO DO og i sprint-statusen |

## 2026-11-10 – Story 2.6: Hele resultatsiden med forklaringer og «Tilbake»

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-6-hele-resultatsiden-med-forklaringer-og-tilbake.md).

| # | Min prompt | Resultat |
|---|---|---|
| 283 | `/bmad-build` «2.6» | KI-en skrev planen (spec) for story 2.6. Den hadde ingen åpne spørsmål, men var på ca. 2200 tokens, over grensen på 1600, og KI-en spurte om den skulle deles |
| 284 | «vi delte jo 2.5 i to forskjellige, men vi har hatt flere stories på 2200» / «Godkjenn og fortsett» | Storyen ble beholdt hel. KI-en laget en egen branch og skrev koden |
| 285 | «hva skjedde» | KI-en forklarte at ingenting var galt: koden var skrevet, og et skript hadde feilet fordi `python` bare finnes via `uv`. **KI-feil:** prosentlinjen ble først laget med `style=` i malen og en fast høyde i CSS, som prosjektets egne tester forbyr. Testene stoppet det, og linjen ble en liten SVG. Tre hjelpeagenter gikk gjennom koden: 15 funn, 7 rettet (blant annet lange ord på mobil, at et trykk utenfor lukker «i»-boksen, og ATS-pila ▾ til høyre som i DESIGN), 2 utsatt og 6 avvist med begrunnelse. 388 tester |
| 286 | «det skjer jo ingenting her» | KI-en hadde jobbet lenge uten å si fra. Den oppsummerte at storyen var ferdig og hva jeg skulle sjekke i nettleseren |
| 287 | «åpne nettsiden» / «… det eneste jeg la merke til var at denne prosentlinjen var veldig stor» | KI-en startet nettsiden. Jeg prøvde alt, og alt så fint ut bortsett fra prosentlinjen. **KI-feil:** den var ca. 120 px høy i stedet for 12 px, fordi en felles regel i CSS-en (`svg { height: auto }`) overstyrte høyden. Alle testene og de tre hjelpeagentene gikk glipp av det, fordi ingen av dem tegner siden. KI-en rettet det og la til en test. 389 tester |
| 288 | «lagre feilen til refleksjonsrapport …» / «nå så det veldig bra ut! du kan stoppe nettsiden og pushe alt» | KI-en skrev feilen inn i `notater.md` for refleksjonsrapporten og startet nettsiden på nytt. Jeg så at prosentlinjen var riktig. KI-en stoppet nettsiden, pushet branchen og laget PR-en med merknad om KI-feilene |
| 289 | «da er den flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #14. KI-en satte story 2.6 til ferdig i sprint-statusen, oversikten og TO DO. Neste steg er story 2.7 (ventetegnet og feil fra KI-en) |

## 2026-11-10 – Story 2.7.1: Ventetegn og «opptatt»

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-7-1-ventetegn-og-opptatt.md).

| # | Min prompt | Resultat |
|---|---|---|
| 290 | `/bmad-build` «2.7» | KI-en skrev planen (spec) for hele story 2.7. Den hadde ingen åpne spørsmål, men var på ca. 2300 tokens, over grensen på 1600, og KI-en spurte om den skulle deles |
| 291 | «Del opp» / «Godkjenn og fortsett» | Storyen ble delt: 2.7.1 (ventetegnet og «opptatt» på serveren) nå, 2.7.2 (feilboksen med «Prøv på nytt») senere. KI-en laget en egen branch og skrev koden, og tre hjelpeagenter gikk gjennom den. **KI-feil:** når KI-kallet lyktes, ble søknaden lagret to ganger, og mellom lagringene var den verken låst eller ferdig. 15 funn: 3 rettet, 1 utsatt (ingen test kjører skriptet for ventetegnet) og 11 avvist med begrunnelse. 421 tester |
| 292 | «åpne nettsiden» / «kan du åpne nettisden» | KI-en startet nettsiden. Første gang ble den stoppet av Claude Code fordi PC-en hadde for lite minne, så KI-en startet den på nytt |
| 293 | «hvorfor skal overskriften få en blå ring?» / «jeg vil fjerne den blå ringen» | KI-en forklarte at overskriften på resultatsiden får fokus for skjermlesere og tastatur, og at nettleseren da kan tegne fokusringen. Jeg bestemte at ringen skulle bort. KI-en fjernet den og la til en test. 422 tester |
| 294 | «du kan stoppe den nå, sjekket og det funket» | Jeg prøvde ventetegnet og resultatsiden i nettleseren, og alt virket. KI-en stoppet nettsiden og laget kopien av spec-en, oversikten, TO DO og prompt-loggen |
| 295 | «hvilken dobbel lagring?» / «supert, ja lag og push» | KI-en forklarte KI-feilen: når KI-kallet lyktes, ble søknaden lagret to ganger, og i øyeblikket mellom var den verken låst eller ferdig. KI-en pushet branchen og laget PR #15 med merknad om feilen |
| 296 | «den er flettet» | CI var grønn på Linux og Windows, og jeg flettet PR #15. KI-en satte story 2.7.1 til ferdig i oversikten og TO DO. Story 2.7 står fortsatt som påbegynt i sprint-statusen til 2.7.2 er ferdig |

## 2026-11-10 – Sjekk mot sensorveiledningen, README og GitHub

Verktøy: Claude Code. Ingen BMAD-skill, bare samtale og GitHub. Sjekken og det som ble rettet, står i [sesjonsloggen](../.logs/kristine/979-2026-11-10-20-56-54-sjekk-mot-sensorveiledningen.md).

| # | Min prompt | Resultat |
|---|---|---|
| 297 | «læreren snakker om svg og impeccable når det kommer til design osv, brukte vi en annen skill eller gikk vi rett på bmad sin ux skill» / «tror ikke vi må bruke det […] Og jeg vil påstå at vi har fått det til veldig fint uten» | KI-en sjekket prompt-loggen: UX ble laget bare med `bmad-ux`, og SVG er bare brukt i prosentlinjen. Jeg bestemte at Impeccable ikke trengs |
| 298 | «kan du gå igjennom å se om det er noe som fraviker fra sensorveiledningen nå?» | KI-en sjekket repoet mot de sju kriteriene. Testene, ruff, historikken, hemmeligheter og lenkene var i orden. To avvik: README var utdatert, og ferdige branches var ikke slettet |
| 299 | «mtp readme så ønsker jeg at vi oppdaterer den nå, videre så sletter vi branchene på PC […] jeg trodde vi la ved en kommentar på hver PR. mtp github issues? hvordan kan jeg bruke det?» | Branchene ble slettet på PC-en, og README fikk ny status, mappestruktur og lenke til `8-koding/`. KI-en forklarte at merknaden om KI-feil står i beskrivelsen av PR-ene, ikke som kommentar, og at `todo.md` og `issues.md` teller som «tilsvarende» issues. **KI-feil:** KI-en sa at to gamle branches lå på GitHub, men den hadde lest en avkuttet liste, og de var alt slettet |
| 300 | «nei vi lager ikke en issue for hver ting fremover, men vi kan teste ut konseptet!» / «under branches får jeg opp en default som det står main på, hva er dette?» | [Issue #16](https://github.com/IBE160-2026/G68-grande/issues/16) om nettlesertester for JavaScript-filene, som lukkes i story 8.2. KI-en forklarte at `main` er hovedbranchen, som ikke skal slettes |
| 301 | «Ja planen med PR-ene er bra! og ja readme er bare å commite» / «vi gjennomfører jo en PR først, så merger jeg, sletter branchen, deretter pusher vi loggene» | README ble pushet. Sju PR-er (#5, #7, #11–#15) fikk en kommentar om det som skjedde etter at de ble laget. Fremover får hver PR en kort kommentar etter at jeg har prøvd siden |
| 302 | «Videre så lurer jeg på hv disse innlegging.js osv er?» | KI-en forklarte forskjellen på HTML, CSS og JavaScript, og hva hver av de fire JavaScript-filene gjør |
| 303 | «nå skal jeg ha slettet den også» / «alt av sesjonslogg også?» | KI-en sjekket at bare `main` er igjen på GitHub, og la radene fra i dag inn i prompt-loggen |

## 2026-11-10 – Story 2.7.2: KI-feilboksen med «Prøv på nytt»

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-2-7-2-ki-feilboksen-med-prov-pa-nytt.md).

| # | Min prompt | Resultat |
|---|---|---|
| 304 | `/bmad-build` «2.7.2» | Storyen var liten og hadde ingen åpne spørsmål, så KI-en tok den korte veien (oneshot): rett til koding, uten egen godkjenning av planen, og én hjelpeagent i stedet for tre i gjennomgangen. Feilboksen fikk «Det du har lagt inn, er ikke borte.» og knappen «Prøv på nytt», som sender skjemaet på nytt og viser ventetegnet. **KI-feil:** testen som skulle vise at «Prøv på nytt» virker, sendte samme forespørsel som «Sjekk CV-en min» og ville vært grønn selv om knappen var feil. 10 funn: 5 rettet, 1 utsatt (ingen nettlesertest) og 4 avvist med begrunnelse. 429 tester |
| 305 | «start nettsiden» | KI-en startet nettsiden for å prøve story 2.7.2 i nettleseren |
| 306 | «jeg skjønner ikke hva du mener med disse klammene?» | KI-en forklarte at `{}` betyr et tomt svar, og at et tomt testsvar får «KI-en» til å feile med vilje. Den tømte `gap.json` selv, så jeg slapp. **KI-feil:** forklaringen av hvordan jeg skulle få fram feilboksen var for teknisk |
| 307 | «kan du åpne den filen du mener jeg skal legge inn?» / «så du ville bare at jeg skulle legge inn cv og annonse?» | KI-en åpnet CV-en og annonsen fra testdataene i Notisblokk og forklarte at jeg bare skulle legge dem inn som vanlig |
| 308 | «aha da skjønner jeg, ja fikk feilmeldingen» / «supert, det fungerte» / «det ser bra ut!» | Feilboksen kom. KI-en satte testsvaret tilbake, og «Prøv på nytt» ga ventetegnet og resultatsiden. Smal skjerm og 200 % zoom så bra ut |
| 309 | «push» | Branchen ble pushet, og KI-en laget [PR #17](https://github.com/IBE160-2026/G68-grande/pull/17) med merknad om KI-feil og en kommentar om nettlesertesten |
| 310 | «her kan du legge ved en kommentar om at AI gikk rett på kodingen denne gangen, fordi du ikke lurte på noe» / «det går fint å bruke KI» | PR #17 fikk en kommentar om at KI-en gikk rett på kodingen og at jeg derfor ikke godkjente planen først |
| 311 | «er alt klart til å pushes» / «den er flettet og slettet, du kan pushe resterende nå» | CI var grønn på Linux og Windows, og jeg flettet PR #17. KI-en satte story 2.7 til ferdig i sprint-statusen, oversikten og TO DO, og pushet loggene |

## 2026-11-10 – Retrospektiv for epic 2

Verktøy: Claude Code med BMAD-skillen `bmad-retrospective`. Dokumentet ligger i [`8-koding/`](8-koding/epic-2-retro-2026-11-10.md).

| # | Min prompt | Resultat |
|---|---|---|
| 312 | «/bmad-retrospective for epic 2» | KI-en samlet commitene, PR-ene, spec-ene og sesjonsloggene for epic 2, prøvde hele flyten og KI-feilboksen med en ekte server, og lot tre hjelpere gå gjennom all koden i epicen samlet. Alt virker, men det viktigste funnet er at startsiden i en annen fane kan bli skrevet over av et KI-svar som kommer etterpå. To småting til, og bredden 768/1280 px på resultatsiden er ikke prøvd |
| 313 | Svar på fire spørsmål: «godkjenn begge», «den nye søknaden vinner», «rette det nå», «ja, til backend/testdata/» | Epic 2 er godkjent med 11 åpne punkter i sprint-statusen, og de to prosesspunktene fra epic 1 er ferdige. Fire ting rettes i en egen PR før story 3.1 |
| 314 | «vi må også endre readme slik at den stemmer overens med det vi nå skrev om hvor vi finner testdataene» | README tas med i samme PR: den sier alt `backend/testdata/` to steder, og «Kjente begrensninger» får det også |
| 315 | «tror jeg misforstod når det kom til utlogging midt i kallet, trodde du mente logget inn, men hvis dette er det enkleste så kan vi ha det slik» | KI-en forklarte at det gjelder utlogging i en annen fane mens «Sjekk CV-en min» kjører. Beslutningen står |
| 316 | «ja» (pushe og begynne på PR-en) | `main` ble pushet, og KI-en laget planen for de fire rettingene med `bmad-build` |
| 317 | «lurer på hva vi lager en spec og branch for nå» / «Godkjenn og fortsett» | KI-en forklarte at det er rettingene fra retrospektiven, på samme måte som PR #6 etter epic 1. En hjelper kodet dem på branchen `retro-2-rettinger`, og kodegjennomgangen ga 14 funn: 5 rettet, 1 utsatt og 8 avvist. 441 tester grønne |
| 318 | «ja ser ventetegnet i ett lite millisekund» / «1 ja, 2 si det samme» | KI-en forklarte at testsvarene kommer med en gang. Hjelpeteksten var riktig, og jeg bestemte at feilmeldingen også skal si `backend/testdata/`. KI-en endret den i koden, testene, UX, skissen og epics |
| 319 | «det ser riktig ut, push» | Branchen ble pushet, og KI-en laget [PR #18](https://github.com/IBE160-2026/G68-grande/pull/18) med merknad om KI-feil og en kommentar om prøvingen i nettleseren. CI var grønn på Linux og Windows |
| 320 | «vi sjekker det i morgen, flettet og slettet branch» | Jeg flettet PR #18. KI-en satte retro-punkt 1–4 til ferdig i sprint-statusen, krysset av i TO DO og la PR-lenken i oversikten. Bredden 768 og 1280 px sjekkes i morgen |

## 2026-11-11 – Story 3.1: Se søknadsbrevet

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-3-1-se-soknadsbrevet.md).

| # | Min prompt | Resultat |
|---|---|---|
| 321 | `/bmad-build` «3.1» / «Ja, bruk dem» (hjelpeagenter) | En hjelper samlet planene for epic 3 i `epic-3-context.md`. KI-en leste koden, UX og testdataene og skrev planen for story 3.1, med et utkast til testbrevet til Sara uten påstander fra sjekklisten i `fasit.md` og uten KI-frasene fra listen min |
| 322 | «Behold samlet» / «Godkjenn og fortsett» | En hjelper kodet storyen på branchen `story/3-1-se-soknadsbrevet`: knappen «Lag søknadsbrevet mitt», brevsiden «Din ferdigstilte søknad!» og KI-feilboksen på resultatsiden. Tre hjelpere gikk gjennom koden og fant 15 ting: 5 rettet, ingen utsatt og 10 avvist med begrunnelse. **KI-feil:** et brev med noen tomme avsnitt ville gitt tomme hull i brevet. Nå fjernes de. 512 tester |
| 323 | «kan du åpne siden for meg» / «ser veldig bra ut dette» | KI-en startet nettsiden og åpnet den i nettleseren. Jeg prøvde brevsiden og var fornøyd |
| 324 | «kan du åpne kun denne teksten» / «den er grei nok, men synes kanskje den var litt simpel» / «1» | KI-en åpnet testbrevet som vanlig tekst i Notisblokk. Brevet er litt enkelt, men jeg godkjente det som det er, fordi det byttes ut med et ekte KI-svar i epic 4 |
| 325 | «hvordan gjør jeg ki feilen?» / «får bare at jeg må enten fylle inn …» / «nå kom den opp» | KI-en tok en kopi av testbrevet og gjorde det tomt. Feilboksen kom først etter at jeg hadde fylt inn feltene på nytt og trykket «Lag søknadsbrevet mitt». Feilboksen med «Resultatet og det du har lagt inn, er ikke borte.» og «Prøv på nytt» kom, og KI-en satte brevet tilbake fra kopien |
| 326 | «breddene er fine» | Brevsiden er prøvd ved 320, 768 og 1280 px |
| 327 | «ja push, stopp nettsiden» | KI-en stoppet nettsiden, pushet branchen og laget [PR #19](https://github.com/IBE160-2026/G68-grande/pull/19) med merknad om KI-feil og hva jeg har prøvd i nettleseren |
| 328 | «flettet og slettet bransch» | KI-en hentet `main`, satte story 3.1 til ferdig i sprint-statusen, krysset av i TO DO, la PR-lenken i oversikten og pushet loggene |

## 2026-11-11 – Story 3.2: Laste ned brevet som Word

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-3-2-laste-ned-brevet-som-word.md).

| # | Min prompt | Resultat |
|---|---|---|
| 329 | `/bmad-build` «3.2» | KI-en leste konteksten for epic 3, planen for 3.1, arkitekturen, UX og skissen av brevsiden, og skrev planen for story 3.2: knappen «Last ned som Word», filnavnet `Soknad_<dato>.docx`, den grønne knappen og feilboksen når fila ikke kan lages |
| 330 | «1 trenger ikke ha med "teksten din er ikke borte" 2 godkjenn og fortsett» | Feilboksen fikk bare feilteksten og «Prøv på nytt». KI-en kodet storyen på branchen `story/3-2-laste-ned-brevet-som-word` og la til python-docx. Tre hjelpere gikk gjennom koden og fant 17 ting: 2 rettet, 1 utsatt (skriptet testes bare ved å lese teksten, se issue #16) og 14 avvist med begrunnelse. **KI-feil:** Word-fila fikk amerikansk papirstørrelse (Letter) og engelsk språk fra malen i python-docx, så Word ville markert hele brevet som stavefeil. Nå er den A4 og norsk bokmål. 549 tester |
| 331 | «åpne nettsiden» / «kan du åpne annonsen» / «det er ikke annonsen det er cv-en til sara» | KI-en startet nettsiden og åpnet annonsen i Notisblokk. Notisblokk viste CV-en fra et vindu som var åpent fra før. KI-en kopierte annonseteksten til utklippstavlen, og etter at jeg lukket det gamle vinduet, åpnet den annonsen på nytt |
| 332 | «alt er testet og ser bra ut» | Jeg prøvde nedlastingen i nettleseren og åpnet fila i Word: knappen ble grønn med filnavnet, og fila var riktig. KI-en stoppet nettsiden |
| 333 | «push» | KI-en pushet branchen og laget [PR #20](https://github.com/IBE160-2026/G68-grande/pull/20) med merknad om KI-feil (Letter-papir og engelsk språk i Word-fila) og en kommentar om hva jeg har prøvd i nettleseren |
| 334 | «da er den flettet og branch slettet fra github» | KI-en hentet `main`, slettet branchen på PC-en, satte story 3.2 til ferdig i sprint-statusen, krysset av i TO DO, la PR-lenken i oversikten og pushet loggene. CI sto fortsatt i kø da PR-en ble flettet |

## 2026-11-12 – Tilbakemeldingen på PRD-en

Verktøy: Claude Code. Tilbakemeldingen fra faglærer ligger i [`2-prd/tilbakemelding-prd.md`](2-prd/tilbakemelding-prd.md).

| # | Min prompt | Resultat |
|---|---|---|
| 335 | «kan du lese tilbakemeldingen … men det med milepæl osv syntes jeg var rart» | KI-en forklarte at merknaden og de nye sjekkpunktene alt sto i PRD-en, men at tabellen, det åpne spørsmålet og datoen øverst fortsatt viste den gamle planen. KI-en viste også at brukerreisene alt finnes i UX, og at taket på 250 kr står i arkitekturen |
| 336 | «ja endingene om milepælene er bra … kostnader også i tokens … en komplett brukerreise» | KI-en merket tabellen i §7 som den opprinnelige planen, lukket spørsmålet i §8 og satte ny dato. Den skrev en kort brukerreise i §2 med henvisning til de tre reisene i UX |
| 337 | «ja du kan legge det inn i PRD, tenker du disse tallene er rasjonelle?» / «ja» | KI-en la kostnad i tokens, et overslag (omtrent 2 kr per søknad med Opus 5.5) og grensene (15 000 tegn per felt, 10 KI-kall per søknad) inn i NFR-11. Jeg valgte «per søknad» i stedet for «per økt», så en student kan lage flere søknader i samme innlogging. Grensene står i TO DO for epic 4 |
| 338 | «supert, kan du se på de andre tilbakemeldingene?» / «alt, hva mener du med eier» | KI-en tok resten av tilbakemeldingen inn i PRD-en: nøkkelordlisten (8–20 nøkkelord, ubrukelig når den er tom eller over 30) i FR-15, nytt suksesskriterium 14, «C#», «C++» og «.NET» i FR-17, minstekrav for markeringene i FR-23, «Søknad», «Stillingsannonse» og «Søknadsbrev» i ordlisten, avklart filstørrelse og modell i §8 og en lenke til arkitekturen. Refleksjonsspørsmålene ligger i notatene til refleksjonsrapporten |
| 339 | «bytt til jeg o push» | KI-en byttet «Kristine» til «jeg» i PRD-en (kolonnen «Eier» i §8) og i addendumet, og pushet alt |

## 2026-11-12 – Story 3.3: Vinduet etter nedlasting

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-3-3-vinduet-etter-nedlasting.md).

| # | Min prompt | Resultat |
|---|---|---|
| 340 | `/bmad-build` «3.3» | KI-en leste konteksten for epic 3, planen for 3.2, UX og skissen av vinduet, og skrev planen for story 3.3: et vindu hver gang brevet lastes ned, med «Brevet er lastet ned!», filnavnet og knappene «Lag ny søknad», «Logg ut» og «Bli her» |
| 341 | «Behold samlet», «Godkjenn og fortsett» og «Ja» til hjelpeagenter | En hjelpeagent kodet storyen på branchen `story/3-3-vinduet-etter-nedlasting`. Tre hjelpere gikk gjennom koden og fant 15 ting: 2 rettet i testene, 1 utsatt (skriptet testes bare ved å lese teksten, se issue #16) og 12 avvist med begrunnelse. 560 tester |
| 342 | «kan du åpne nettsiden» / «kan du åpne en ny side av annonsen, jeg klarte å slette den» | KI-en startet nettsiden og åpnet testannonsen i Notisblokk. Fila var ikke slettet, bare teksten jeg hadde limt inn |
| 343 | «det virker som at første gang jeg får opp vinduet er ikke fokus på bli her, neste gang … så blir fokus på bli her» | **KI-feil:** fokus sto på «Bli her», men nettleseren viser ikke fokusringen når vinduet åpnes med et museklikk. Samme feil som i story 2.5.1, og løsningen fra da («Lim inn tekst») lå alt i koden. KI-en brukte den samme løsningen og la til en test |
| 344 | «nå funket det, og alt annet fungerte også, lagre til refleksjonsrapporten» | Story 3.3 er lagt inn i notatene til refleksjonsrapporten under 4.2 |
| 345 | «ja gjør det» | KI-en stoppet nettsiden, kopierte planen hit, oppdaterte oversikten, TO DO og sprint-statusen, pushet branchen og laget [PR #21](https://github.com/IBE160-2026/G68-grande/pull/21) med merknad om KI-feil og en kommentar om hva jeg har prøvd i nettleseren |
| 346 | «alle sjekkene var grønne, så jeg gjennomførte pull request» | KI-en hentet `main`, satte story 3.3 og epic 3 til ferdig i sprint-statusen, krysset av i TO DO og pushet loggene. Hele flyten i testmodus (epic 1–3) er ferdig |

## 2026-11-12 – Retrospektiv for epic 3

Verktøy: Claude Code med BMAD-skillen `bmad-retrospective`. Dokumentet ligger i [`8-koding/`](8-koding/epic-3-retro-2026-11-12.md).

| # | Min prompt | Resultat |
|---|---|---|
| 347 | `/bmad-retrospective` «3» / «kjør» | KI-en samlet commits, spec-er, sesjonslogger og retrospektiven for epic 2, kjørte hele flyten mot nettsiden og lot tre hjelpere gå gjennom koden for hele epicen. De fant blant annet at testen for «Logg ut» på brevsiden ble grønn uansett etter story 3.3, og at testhjelperne var spredt igjen. **KI-feil:** i story 3.3 avviste KI-en et funn med feil begrunnelse (et retro-punkt som alt var gjort), og fokusring-feilen fra story 2.5.1 kom igjen |
| 348 | Svar på fem beslutninger og «Ja, oppdater» | Brevteksten renses i epic 4, filnavnet over midnatt og vinduet ved trykket godtas for godt, «Nytt forslag» spør også på resultatsiden i epic 7, og Word-fila får 2,5 cm marger. Retrospektiven ble godkjent med åpne punkter, 7 nye punkter står i sprint-statusen, og 4 punkter fra epic 2 fikk ny status |

## 2026-11-12 – Rettinger etter retrospektiven for epic 3

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-retro-3-rettinger.md).

| # | Min prompt | Resultat |
|---|---|---|
| 349 | «hva er de tre rettingene» / «okei, har du rettet dem?» | KI-en forklarte de tre rettingene og sa at ingen av dem var gjort ennå. Retrospektiven skriver bare ned hva som skal gjøres |
| 350 | «ja vi retter dem nå», «Alle tre i én PR» og «Godkjenn og fortsett» | En hjelpeagent kodet på branchen `retro-3-rettinger`: testen for «Logg ut» ser bare på hjørneraden, testhjelperne er samlet, Word-fila har 2,5 cm marger, og README er à jour. Tre hjelpere fant 11 ting: 4 rettet (blant annet en ny test som stopper importer fra en annen testfil, så samme feil ikke kommer en tredje gang) og 7 avvist med begrunnelse. 562 tester |
| 351 | «start nettsiden» / «den står på vanlig som er 2.5 hele veien» | KI-en startet nettsiden, og jeg sjekket i Word at margene er 2,5 cm på alle sider |
| 352 | (svar etter sjekken i Word) | KI-en stoppet nettsiden, kopierte planen hit, oppdaterte oversikten og TO DO, pushet branchen og laget [PR #22](https://github.com/IBE160-2026/G68-grande/pull/22) med merknad om KI-feil og en kommentar om sjekken i Word |
| 353 | «den er flettet» | KI-en hentet `main`, satte retro-punkt 19–21 for epic 3 til ferdige i sprint-statusen, krysset av i TO DO og pushet loggene |

## 2026-11-13 – Story 4.1: Koble til Claude for nøkkelord og gap-analyse

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-4-1-koble-til-claude-for-nokkelord-og-gap-analyse.md).

| # | Min prompt | Resultat |
|---|---|---|
| 354 | `/bmad-build` «4» og «Ja, hele økta» til hjelpeagenter | KI-en valgte story 4.1. En hjelpeagent samlet planene for epic 4 i [`epic-4-context.md`](8-koding/epic-4-context.md), også de kjente fallgruvene fra retrospektivene. KI-en sjekket parameternavnene mot dokumentasjonen for anthropic 2.4.0 og skrev planen for 4.1 |
| 355 | «Nei, «Prøv på nytt»» og «Behold samlet» | Jeg valgte at nettsiden ikke skal be om en reservemodell når Claude avviser et kall, og å beholde planen samlet (ca. 2500 tokens) |
| 356 | «må jeg fikse sånn claude console først?» | KI-en forklarte at 4.1 ikke trenger nøkkel, fordi testene bruker en falsk Claude-klient. Konto, kreditt og nøkkel trengs før story 4.3 |
| 357 | «godkjenn og fortsett» | En hjelpeagent kodet `EkteKI`, promptene for nøkkelord og gap-analyse, feilene og loggingen av tokens og pris på branchen `story/4-1-koble-til-claude-for-nokkelord-og-gap-analyse`. Den stoppet på bruksgrensen rett før slutten, og KI-en sjekket arbeidet etterpå. Tre hjelpere fant 16 ting: 4 rettet, 3 utsatt og resten avvist med begrunnelse |
| 358 | «Legg det inn i 4.1 nå» | **KI-feil:** planen manglet endringen i FR-15 fra 12. november (8–20 nøkkelord, høyst 30), fordi PRD-kopien KI-en leser fra og epics ikke var oppdatert. KI-en fant det da den oppdaterte TO DO. Regelen ble lagt inn i 4.1, og en ny runde med tre hjelpere fant 17 ting: 1 rettet, 2 utsatt og resten avvist eller ført videre fra første runde. KI-en oppdaterte PRD-kopien, epics og konteksten for epic 4 med resten av endringene. 614 tester |
| 359 | «push» | KI-en pushet branchen og laget [PR #23](https://github.com/IBE160-2026/G68-grande/pull/23) med merknad om KI-feilen (nøkkelordregelen som manglet i planen). Ingen kommentar om nettleseren, fordi nettsiden fortsatt bruker testmodus |
| 360 | «flettet» | KI-en sjekket at PR #23 var flettet med grønne sjekker, hentet `main`, satte story 4.1 til ferdig i sprint-statusen, krysset av i TO DO og pushet loggene |

## 2026-11-13 – Story 4.2: Brevet fra Claude

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-4-2-brevet-fra-claude.md).

| # | Min prompt | Resultat |
|---|---|---|
| 361 | `/bmad-build` «4.2» | KI-en sjekket GitHub, leste konteksten for epic 4, planen for 4.1, FR-24, FR-37 og listen med de 17 KI-frasene, og skrev planen for 4.2 |
| 362 | «Som testbrevet i dag», «Høyst én A4-side», «Behold samlet» og «Ja, bruk dem» | Jeg bestemte at brevet begynner rett på teksten og slutter med «Med vennlig hilsen» og navnet, at det er høyst én A4-side (250–400 ord), at planen beholdes samlet (ca. 2400 tokens), og at KI-en kan bruke hjelpeagenter |
| 363 | «1» (godkjenn og fortsett) | En hjelpeagent kodet prompten for brevet, `EkteKI.brev` og rensingen av KI-svar på branchen `story/4-2-brevet-fra-claude`. Tre hjelpere fant 15 ting: 4 rettet (blant annet at Claude ikke skal gjette arbeidsgiverens navn eller strekke CV-en for å nå to krav), 3 utsatt og resten avvist med begrunnelse. 655 tester |
| 364 | «burde det ikke vært en overskrift på søknaden?» og «ja vi endrer sånn at vi har med overskrift vanlig tekst» | Jeg ombestemte meg: brevet begynner nå med overskriften «Søknad på stillingen som …» som vanlig tekst, fordi det er vanlig i norske søknadsbrev. KI-en endret prompten, testbrevet `brev-1.json`, to tester og beslutningen i planen. 655 tester |
| 365 | «ja åpne» og «det ser bra ut» | KI-en startet nettsiden, og jeg så at overskriften står over brevet på siden og i Word-fila. KI-en stoppet nettsiden, pushet branchen og laget [PR #24](https://github.com/IBE160-2026/G68-grande/pull/24) med merknad om KI-feil og en kommentar om sjekken i nettleseren |
| 366 | «den er flettet» | KI-en sjekket at PR #24 var flettet med grønne sjekker, hentet `main`, satte story 4.2 til ferdig i sprint-statusen, krysset av i TO DO og pushet loggene |

## 2026-11-13 – Story 4.3.1: Slå av testmodus, med samtykke og KI-merknad

Verktøy: Claude Code med BMAD-skillen `bmad-build`. Planen og kodegjennomgangen ligger i [`8-koding/`](8-koding/spec-4-3-1-sla-av-testmodus-med-samtykke-og-ki-merknad.md).

| # | Min prompt | Resultat |
|---|---|---|
| 367 | `/bmad-build` «4.3», «Dele i 4.3.1 og 4.3.2» og «Ja, som i 4.2» | KI-en sjekket GitHub og leste konteksten for epic 4, planen for 4.2 og UX-tekstene for samtykket. Den foreslo å dele story 4.3, fordi grensene (15 000 tegn og 10 KI-kall) kan lages for seg. Jeg valgte å dele og at KI-en kan bruke hjelpeagenter. Grensene er nå story 4.3.2 |
| 368 | «Beholde samlet» og «Godkjenn og fortsett» | KI-en skrev planen for 4.3.1. Den valgte at bryteren laster siden på nytt (ikke JavaScript som i skissen), og jeg godtok det. Jeg valgte å beholde planen samlet (ca. 2500 tokens) |
| 369 | (ingen ny prompt) | En hjelpeagent kodet bryteren, valget mellom ekte KI og testsvar, samtykket med «i»-boksen og KI-merknaden på branchen `story/4-3-1-sla-av-testmodus-med-samtykke-og-ki-merknad`. Tre hjelpere fant 16 ting: 7 rettet (blant annet at en annen fane kunne slå av testmodus midt i analysen, slik at CV-en ble sendt til Claude uten samtykke), 1 utsatt og resten avvist med begrunnelse. 708 tester |
| 370 | «kan du åpne nettsiden» | KI-en startet nettsiden med API-nøkkelen, og jeg prøvde hele flyten med ekte KI på case 1. Loggen viste ca. 3 s for nøkkelordene, ca. 3 s for gap-analysen og under 42 s for brevet, og omtrent 0,74 kr for hele søknaden |
| 371 | «det eneste jeg savnet … et avsnitt hvor man introduserer seg selv som person også» og «Mot slutten» | Jeg savnet et avsnitt om meg som person, fordi hele brevet handlet om erfaring. KI-en foreslo en regel i prompten for brevet: mot slutten kommer ett avsnitt som presenterer studenten som person, bygd bare på det CV-en sier (for eksempel «Om meg»), og uten noe slikt i CV-en skrives ikke avsnittet. Jeg valgte plasseringen. 709 tester |
| 372 | «om meg eller person generelt?» og «tenkte egt mer sånn, jeg er så og så gammel, glad i å gjøre dette osv» | KI-en forklarte at Claude kan bruke alt CV-en sier om meg som person, men at CV-en i case 1 bare har «Om meg» og verken alder eller hobbyer |
| 373 | «ja ønsker at claude skal se etter dette, da det er fint å introdusere deg som person først …» | Jeg ombestemte meg: avsnittet om studenten som person kommer nå først, rett etter overskriften, så arbeidsgiveren blir kjent med personen før ferdighetene. Claude ser etter alder, «Om meg», hobbyer, interesser og frivillig arbeid i hele CV-en, men dikter ikke opp noe. KI-en endret regelen i prompten, testen og beslutningen i planen. 709 tester |
| 374 | «trenger ikke gjøre det» og «stopp, push» | Jeg prøvde ikke med min egen CV. KI-en stoppet nettsiden, pushet branchen og laget [PR #25](https://github.com/IBE160-2026/G68-grande/pull/25) med merknad om KI-feilen (`ki()` ble kalt to ganger, så CV-en kunne sendes uten samtykke) og en kommentar med tidene og kostnaden fra prøven med ekte KI |
| 375 | «jo jeg har testet alle de andre tingene også» | Jeg hadde også prøvd bryteren med tastatur, samtykkefeilen, «i»-boksen, KI-merknaden ved 320 px og i høykontrast, og brevet mot sjekklisten i `fasit.md`, uten å finne feil. KI-en la det inn som en kommentar i PR #25 |
| 376 | «samtykketesten, har du en anbefaling til denne?» | KI-en sjekket dokumentasjonen til Anthropic og foreslo at punkt 1 nevner Claude fra Anthropic, og at punkt 3 sier at Anthropic kan lagre teksten i opptil 30 dager, men ikke bruker den til trening |
| 377 | «jeg mener fortsattt at det ikke skal lagres etter at du er logget ut» | Jeg var uenig i tilføyelsen om Anthropic. KI-en forklarte at nettsiden ikke lagrer noe, men at Anthropic kan gjøre det, og ga tre forslag til ordlyd |
| 378 | «tror du sensor kommer til å stusse? for punkt 1 … kan vi legge ved hvilken tjeneste det er» | KI-en fant ingen kriterier om personvern i sensorveiledningen, men mente «Ingenting … lagres» kan leses som et løfte vi ikke kan holde. Den anbefalte «Nettsiden lagrer ingenting …» |
| 379 | «ja det blir bra» | Jeg valgte: punkt 1 sier at teksten sendes til «KI-tjenesten Claude fra selskapet Anthropic», og punkt 3 sier «Nei. Nettsiden lagrer ingenting du legger inn etter at du logger ut.». KI-en endret EXPERIENCE, `tekster.py` og testen. Skissen er ikke endret. 709 tester |
| 380 | «er alt pushet sånn at det er en del av pull requesten?» og «flettet» | KI-en sjekket at den siste commiten var med i PR #25 og at sjekkene var grønne. Etter flettingen hentet den `main` og krysset av story 4.3.1 i TO DO. Story 4.3 står fortsatt som i gang i sprint-statusen, fordi 4.3.2 (grensene) gjenstår |
| 381 | «/bmad-build 4.3.2» | KI-en laget planen for grensene: høyst 15 000 tegn per felt og høyst 10 KI-kall per søknad. Den spurte meg om feilteksten, meldingen når kallene er brukt opp, om grensen skal gjelde i testmodus, og om planen (ca. 1800 tokens) skulle deles |
| 382 | «Forslaget», «Forslaget», «Bare med ekte KI», «Behold samlet» | Jeg valgte teksten «CV: Teksten er for lang. Den kan være på høyst 15 000 tegn.» og meldingen «Du har brukt alle KI-kallene for denne søknaden. Begynn på en ny søknad fra startsiden.». Grensen på 10 KI-kall gjelder bare med ekte KI, og planen holdes samlet |
| 383 | «godkjenn og fortsett» | KI-en laget en egen gren, og en hjelpeagent kodet ut fra planen. Tre gjennomgangsagenter fant ingen alvorlige feil. Sju små rettinger (kommentarer, README og to tester) ble gjort, og ett punkt som fantes fra før, ble utsatt. 744 tester |
| 384 | «ja push» | KI-en pushet grenen og laget [PR #26](https://github.com/IBE160-2026/G68-grande/pull/26) med merknad om KI-feilene (en kommentar, en docstring og README sa noe som ikke stemte, rettet i gjennomgangen) |
| 385 | «kan du åpne siden?» og «ja det funket» | KI-en startet nettsiden og åpnet den. Jeg limte inn en CV på over 15 000 tegn og fikk feilen ved feltet og i feilboksen, med teksten igjen. KI-en la det inn som en kommentar i PR #26 |
| 386 | «flettet» | KI-en sjekket at PR #26 var flettet og at sjekkene var grønne på Linux og Windows. Den hentet `main`, krysset av story 4.3.2 i TO DO og satte story 4.3 til ferdig i sprint-statusen |
| 387 | «/bmad-build 4.4» | KI-en laget planen for ekte KI-svar i testmodus: et skript som spør Claude og lagrer svarene, tre kjøringer mot fasiten og en ny testplan. Den spurte meg hvilke nøkkelord som er viktige, hvem som skulle kjøre ekte KI, hva testplanen skal si om kriterium 3 og 12, og om planen (ca. 1900 tokens) skulle deles |
| 388 | «8 krav», «Claude kjører», «Merk som kommer», «Hold samlet» og «godkjenn og fortsett» | Jeg valgte de åtte viktige nøkkelordene (Python, HTML, CSS, SQL, Git, Linux, Docker, førerkort), at KI-en kjører skriptet, at kriterium 3 og 12 merkes «kommer», og at planen holdes samlet. KI-en kodet selv og kjørte skriptet tre ganger med ekte KI (ca. 4 kr). Gap-analysen og de viktige nøkkelordene stemte med fasiten alle tre gangene, og brevene påsto ingenting fra sjekklisten, men hadde små utbroderinger. En søknad kostet 0,67–0,86 kr |
| 389 | «Ja, start dem» og «hva skjer» | Tre gjennomgangsagenter fant 20 ting. KI-en rettet 15 (mest testplanen: alle merknadene om brevene, prosent per kjøring, kjøring 1 og loggene som bevis, og at ingen personopplysninger fra min CV skal i repoet), avviste 4 og utsatte 1. 756 tester |
| 390 | «når skal vi se på punkt 1 og 2?» og «okei da tar vi punkt 1 nå» | KI-en anbefalte å vurdere merknadene om brevene før push, fordi plan B endrer svarene i PR-en, og Canva-CV-en sammen med nettlesertesten |
| 391 | «Brudd», «Greit», «Ikke lov», «Ja, liten bokstav» | Jeg bestemte at fakta som ikke står i CV-en (Linux «fra studiet», «til daglig») er brudd på kriterium 11, at egenskaper lest ut av en jobb er greit, at brevet ikke skal nevne krav CV-en ikke dekker, og at stillingen skrives med liten bokstav i overskriften. KI-en la tre regler inn i brev-prompten (plan B) og kjørte alle tre på nytt (ca. 4 kr). Kriterium 1, 11 og 14 besto alle tre gangene. Ett brev manglet hilsenen og navnet. 757 tester |
| 392 | «push» | KI-en pushet grenen og laget [PR #27](https://github.com/IBE160-2026/G68-grande/pull/27) med merknad om KI-feilene (brevene la til fakta som ikke sto i CV-en, rettet med plan B) |
| 393 | «kan du åpne for meg», «skal jeg bare ta samme annonse?» og «men jeg har jo den cv-en fra canva er jo pdf?» | KI-en startet nettsiden og åpnet den. Den anbefalte annonsen fra case 1, fordi det er CV-en som testes, og forklarte hvordan teksten kopieres ut av PDF-en |
| 394 | Brevet fra KI-en og «1 ja det står i CV, 2 det la jeg ikke merke til» | Jeg prøvde Canva-CV-en med ekte KI. KI-en skilte riktig mellom utdanning, jobb, oppsummering og kurs, og alt i brevet sto i CV-en. KI-en fylte inn testplanen |
| 395 | «jeg sjekket dette først og det fungerte» | Jeg prøvde testmodus med case 1 i nettleseren, og resultatsiden og brevet med de nye KI-svarene virket. KI-en la det inn som en kommentar i PR #27 |
| 396 | «merged» | KI-en sjekket at PR #27 var flettet og at sjekkene var grønne på Linux og Windows. Den hentet `main`, krysset av story 4.4 i TO DO og satte story 4.4 til ferdig i sprint-statusen |
| 397 | «/bmad-build 4.5» | KI-en laget planen for et testcase til (case 2), kriterium 3 og rettingene fra retrospektiven for epic 2 (testmodus med flere caser). Den spurte meg om fagfeltet i case 2, feilteksten når CV og annonse er fra ulike caser, kostnaden og om planen (ca. 2500 tokens) skulle deles |
| 398 | «Økonomi med overlapp», «Bruk forslaget», «Ja, kjør» og «Behold samlet» | Jeg valgte økonomi med litt overlapp mot case 1, KI-ens forslag til feiltekst («Stillingsannonse: I testmodus må CV-en og annonsen være fra samme mappe i backend/testdata/.»), at KI-en kjører ekte KI (ca. 8–9 kr pluss plan B), og at planen holdes samlet |
| 399 | «godkjenn og fortsett» | KI-en laget grenen, skrev utkastet til case 2 (CV, annonse og fasit) og koden for testmodus med flere caser, og stoppet før noe ble sendt til KI |
| 400 | «hva skjedde» | KI-en forklarte hvor langt den var kommet, og at en kommando hadde ødelagt æøå i en fil, som den oppdaget og gjorde på en annen måte |
| 401 | «kan du åpne filene til case 2 da de ikke er i github ennå» | KI-en åpnet CV-en, annonsen og fasiten for case 2 i Notisblokk og viste innholdet i chatten |
| 402 | «godkjent» | Jeg godkjente testdataene for case 2. KI-en kjørte skriptet med ekte KI: case 2 tre ganger og CV-en fra case 1 mot annonsen fra case 2 tre ganger. Case 2 besto kriterium 1, 11 og 14 |
| 403 | «Ja, brudd: plan B» | Jeg bestemte at «Python er språket jeg har jobbet mest med» og «min første faste jobb» er brudd på kriterium 11. KI-en la en ny regel inn i brev-prompten (plan B) og kjørte case 1, case 2 og kriterium 3 tre ganger hver på nytt. Alt besto i runde 2. Ca. 24 kr i alt, mer enn anslaget |
| 404 | «så ikke ferdig nå» | KI-en sjekket hvor langt kjøringene var kommet, og at case 1 og 2 alt så riktige ut |
| 405 | «hvor finner jeg de nye setningene?» | KI-en viste meg hvor i testplanen de fire setningene står, og hva CV-en sier for hver av dem |
| 406 | «godkjent» | Jeg godkjente de fire setningene («over et helt år», «har laget en nettside», «webtjeneste», «forklare ting på en forståelig måte») som omformuleringer, ikke brudd. KI-en skrev det i testplanen |
| 407 | «kan du lage en punkt til punkt liste for hva som skal limes inn hvor osv» | KI-en startet nettsiden, åpnet testfilene i Notisblokk og skrev en liste steg for steg for de to prøvene i nettleseren |
| 408 | «alt ser ut til å stemme» | Jeg prøvde case 2 i nettleseren (44 %, gap-analysen og brevet), og CV fra case 1 med annonse fra case 2 (den nye feilteksten). KI-en stoppet nettsiden og noterte det i loggen |
| 409 | «ja push og lag PR» | KI-en pushet grenen og laget [PR #28](https://github.com/IBE160-2026/G68-grande/pull/28) med merknad om KI-feilene. CI ble grønn på Linux og Windows |
| 410 | «da er den flettet» | KI-en hentet `main`, la nettlesertesten inn som kommentar i PR #28, satte story 4.5 og epic 4 til ferdig i sprint-statusen, krysset av i TO DO og skrev et notat til refleksjonsrapporten |
| 411 | «/bmad-retrospective 4» | KI-en gikk gjennom hele epic 4: spec-ene, commitene, loggene og koden, med tre gjennomgangsagenter. Den kjørte flyten mot nettsiden i testmodus (ingen kall til Claude) og fant blant annet at samtykket og valget av KI fortsatt leser innloggingen hver for seg, at ingen test går gjennom det ekte Anthropic-SDK-et, og at testhjelpere er kopiert for tredje gang |
| 412 | «Godta begge for godt», «La teksten stå», «Ja, alle 8» og «Ja, alle tre done» | Jeg godtok «</cv>» i teksten og traceback i skriptet for godt, lot samtykketeksten stå, godtok de 8 punktene og bekreftet at tre punkter fra tidligere retrospektiver er gjort. KI-en satte retrospektiven til ferdig i sprint-statusen |
| 413 | «hva skal rettes» | KI-en forklarte de fire rettingene fra retrospektiven for epic 4 med enkle ord |
| 414 | «ja begynn rettingen», «Del opp», «Godkjenn og fortsett» og «Ja, push main først» | KI-en laget planen for rettingene (ca. 2700 tokens). Jeg valgte å dele den opp, så runde 1 bare samler KI-kallet på ett sted, og resten står i `deferred-work.md`. KI-en pushet `main` med retrospektiven og laget branchen `retro-4-rettinger` |
| 415 | (ingen ny forespørsel) | En hjelpeagent kodet hjelperen `_med_ki`, og tre gjennomgangsagenter fant 16 ting. Fem små ting ble rettet (blant annet en ny test som sikrer at analysen bruker samme innlogging hele veien), og resten ble avvist med begrunnelse. 793 tester |
| 416 | «push» | KI-en pushet branchen og laget [PR #29](https://github.com/IBE160-2026/G68-grande/pull/29) med merknad om KI-feilene (for stor plan, og feil i docstringer og telleren, rettet i gjennomgangen) |
| 417 | «kan du åpne nettsiden», «ekte KI har kun 10 av 19 nøkkelord» og «nå har jeg gjort det også!» | KI-en startet nettsiden og ga meg en liste. Jeg prøvde testmodus, samtykkefeilen og analysen og brevet med ekte KI (ca. 0,83 kr). KI-en forklarte at 10 av 19 er som i testplanen, fordi listen varierer med ekte KI. Den så i terminalen at brevet først ikke var laget, og la prøven inn som kommentar i PR #29 |
| 418 | «vi merget PR29 i sta» | KI-en hentet `main`, satte punktet om KI-kallet til ferdig i sprint-statusen og krysset det av i TO DO |
| 419 | «fortsett på de tre siste rundene av retrospective 4», «Én PR per runde» og «Ja, som før» | KI-en fant ut at de tre rundene er punkt 2–4 fra retrospektiven for epic 4: tester mot Claude, småtingene og målingen. Jeg valgte én branch og PR per runde, og at hjelpeagenter koder og går gjennom koden som før |
| 420 | «jeg har slettet de branchene som er inne på github», «hvor kan jeg se den branchen om retrospective 4 rettinger?» og «kan du slette dem på pc'en» | KI-en viste meg hvor branchene står på GitHub og på PC-en. Jeg slettet de gamle branchene på GitHub, og KI-en slettet de sju kopiene på PC-en. Den sjekket først at `retro-4-rettinger` bare hadde en eldre utgave av loggen |
| 421 | «godkjenn og fortsett» | KI-en laget planen for runde 2 (ca. 1900 tokens) og branchen `retro-4-rettinger-2`. En hjelpeagent laget en test gjennom det ekte Anthropic-SDK-et med falskt nettverk, en test av hele flyten og en sperre mot nettverk i testene. Tre gjennomgangsagenter fant 18 ting (11 ulike). Seks små ting ble rettet, blant annet teksten i README om ventetiden, og resten ble avvist med begrunnelse. 798 tester |
| 422 | «ja du kan pushe, trodde vi tok alle de tre siste rundene med retting nå?» | KI-en forklarte at vi tar alle tre rundene nå, én etter én, men med én PR per runde, som jeg valgte. Den pushet runde 2 og laget [PR #30](https://github.com/IBE160-2026/G68-grande/pull/30) med merknad om KI-feilene. Runde 3 ble bygd oppå runde 2, fordi de endrer de samme filene |
| 423 | «godkjenn og fortsett» | KI-en laget planen for runde 3 (ca. 1550 tokens). En hjelpeagent samlet `med_nokkel` på ett sted, rettet kommentarene om tiden, fjernet rare tegn (surrogater) fra nøkkelordene og gap-punktene, og la til radene og lenkene i README-ene. Tre gjennomgangsagenter fant 12 ting. Seks små ting ble rettet, og resten ble avvist med begrunnelse. Jeg flettet PR #30 imens. 801 tester |
| 424 | «ja push og godkjenner» og «4 kall, ca. 3–4 kr» | KI-en pushet runde 3 og laget [PR #31](https://github.com/IBE160-2026/G68-grande/pull/31). Før målingen rettet den anslaget sitt: tekster på nesten 15 000 tegn gir ca. 3–4 kr for de 4 kallene i skriptet, ikke ca. 1 kr som i retrospektiven. Jeg valgte å kjøre skriptet som det er, med to brev |
| 425 | «godkjenn og fortsett» | KI-en laget planen for runde 4. En hjelpeagent skrev en fiktiv CV og annonse på ca. 14 600 tegn hver og kjørte skriptet én gang med ekte KI (3,82 kr). Det lengste kallet tok 25 s, godt innenfor 90 s, og en søknad kostet 2,60 kr. Tre gjennomgangsagenter fant blant annet en feil slutning om tiden og fem feil i svarene fra KI-en som ikke var nevnt. Merknadene står nå i testplanen, og jeg skal vurdere dem |
| 426 | «push» og «PR31 er merget» | KI-en pushet runde 4 og laget [PR #32](https://github.com/IBE160-2026/G68-grande/pull/32) med merknad om KI-feilene. Etter at jeg flettet PR #31, satte den punktet om småtingene til ferdig i sprint-statusen og krysset det av i TO DO, på branchen for runde 4, så det ikke gir konflikter med PR #32 |
| 427 | «flettet» | KI-en hentet `main` og så at PR #32 ble flettet før det siste pushet kom fram, så to commits manglet. Den tok dem inn i `main` med cherry-pick, satte målingen til ferdig i sprint-statusen og krysset av alle rundene etter retro 4 i TO DO |
| 428 | «hvor kommer docker inn i dette prosjektet? og kan du ta en titt på denne filen som læreren kom med? tecnology.md» | KI-en leste `technology.md` og forklarte at den beskriver Bårds eget prosjekt, ikke krav til mitt. Docker, Supabase og fillagring brukes ikke: nettsiden kjører bare lokalt, uv gjør oppsettet likt overalt, og CV og brev ligger bare i minnet. Jeg bestemte at ingenting av det tas med |
| 429 | «enig» (merknadene fra målingen) og «KI-en sender navnet for seg» | KI-en gikk gjennom de fem merknadene i detalj. Den hadde først kalt merknad 1 (React og TypeScript) en ekte feil, men så at gap-analysen fulgte regelen. Jeg valgte å godta 1–3 og rette 4 og 5. Den foreslo først at nettsiden skulle ta navnet fra CV-en, men koden kjenner ikke navnet, så jeg valgte at KI-en sender navnet i et eget felt |
| 430 | «godkjenn og fortsett» | KI-en laget planen (ca. 2200 tokens) og branchen `brev-hilsen-og-regler`. En hjelpeagent la til `navn`, `hele_brevet()` og de to nye reglene. Tre gjennomgangsagenter fant 15 ulike ting. Fire små ting ble rettet (navnet alene til slutt, «Mvh» og lignende, ordlyden i prompten og en test), og resten ble avvist med begrunnelse |
| 431 | «Ja, brudd: plan B» og «da er det fyllt på» | Runde 1 med ekte KI hadde ett brudd: «Python er en sentral del av utdanningen min». Ingrid-kjøringen stoppet fordi kreditten var brukt opp, og KI-en fant årsaken med ett lite prøvekall. KI-en utvidet regelen mot rangering (plan B), og etter at jeg fylte på kreditt, besto runde 2. Jeg godtok «hver arbeidsdag» som en slutning. Alt kostet ca. 34 kr, og det er 860 tester |
| 432 | «/bmad-build 5.1», «Vanlig feiltekst» og «Behold samlet» | KI-en laget en oversikt over epic 5 og planen for story 5.1 (ca. 2600 tokens). Jeg valgte at CV og annonse fra case 2 i Korrektur gir den vanlige teksten på brevfeltet, uten ny feiltype og uten testbrev for case 2, og at planen beholdes samlet |
| 433 | «1» (godkjenn og fortsett) | KI-en laget branchen `story-5-1-korrektur-og-eget-brev`. En hjelpeagent kodet kortet Korrektur, brevfeltet, testbrevet og sjekklisten. Tre gjennomgangsagenter fant at når bare brevet ble endret, kunne resultatsiden åpnes med et brev som ikke hadde bestått sjekken. Regelen kom fra planen KI-en selv skrev, så planen ble rettet og koden laget på nytt i runde 2. Den andre gjennomgangen ga tre små rettinger, og resten av de 28 funnene ble avvist med begrunnelse. 914 tester |
| 434 | «kan du åpne nettsiden» og «alt fungerer bra» | KI-en startet nettsiden fra branchen, åpnet testfilene i Notisblokk og ga meg en liste steg for steg. Jeg prøvde modusvalget, Korrektur med case 1, tomt og feil brev, case 2, «Tilbake» og bredden med tre felt. Alt fungerte, og KI-en stoppet nettsiden |
| 435 | «bare å pushe» og «den er merget» | KI-en pushet branchen, laget [PR #34](https://github.com/IBE160-2026/G68-grande/pull/34) med merknad om KI-feilene og la nettleserprøven inn som kommentar. CI ble grønn på Linux og Windows. Etter at jeg flettet, hentet den `main`, satte story 5.1 til ferdig i sprint-statusen og krysset av i TO DO |
| 436 | «/bmad-build 5.2», «Rette og fjerne», «Som brukeren skrev», «Bare språk» og «Del opp» | KI-en laget planen for story 5.2 og spurte om tre ting i Korrektur. Jeg valgte at overskriften rettes og «Hei!» fjernes, at hilsen og navn står slik brukeren skrev dem, og at KI-en bare retter språket uten nye setninger. Planen var ca. 3 000 tokens, så jeg valgte å dele den: 5.2.1 (koden og én kjøring med ekte KI) og 5.2.2 (sjekken mot fasiten) |
| 437 | «godkjenn og fortsett», «Ja, «dere»» og «Ja, kjør» | KI-en laget branchen `story-5-2-1-forbedret-brev`, og en hjelpeagent kodet Korrektur fram til brevsiden. Jeg godkjente at prompten bruker «dere» når brevet blander «dere» og «du», og kjøringen med ekte KI (2 kall, ca. 1,71 kr). Begge svarene besto på første forsøk. Tre gjennomgangsagenter fant 15 ting: tre små tekstfeil ble rettet, to punkter ble utsatt (et langt brev og ordlyden i prompten om KI-frasene, til 5.2.2), og resten ble avvist med begrunnelse. 1002 tester |
| 438 | «åpne nettsiden» og «alt ser bra ut!» | KI-en startet nettsiden fra branchen, åpnet testfilene i Notisblokk og ga meg en liste steg for steg. Jeg prøvde Korrektur med case 1 fram til brevsiden, Word-fila og Full generering. Alt fungerte, og KI-en stoppet nettsiden |
| 439 | «push» og «den er merget» | KI-en pushet branchen, laget [PR #35](https://github.com/IBE160-2026/G68-grande/pull/35) med merknad om KI-feilene og la nettleserprøven inn som kommentar. CI ble grønn på Linux og Windows. Etter at jeg flettet, hentet den `main` og krysset av i TO DO. Story 5.2 står som «pågår» til 5.2.2 er ferdig |
| 440 | «/bmad-build 5.2.2», «disse omformuleringene er innenfor» og «A» | KI-en laget planen for story 5.2.2 og viste meg fire usikre setninger fra kjøring 1. Jeg godkjente alle som omformuleringer: det viktigste er at ingenting som ikke står i CV-en, brevet eller annonsen, blir dratt inn. De to uklarhetene i prompten rettes ikke, fordi det å skrive om dårlige setninger er det KI-en skal gjøre |
| 441 | «godkjenn og fortsett» og «ja godkjenner» | KI-en laget branchen `story-5-2-2-kjoring-2-og-3` og kjørte kjøring 2 og 3 med ekte KI (4 kall, ca. 3,5 kr). Alle seks brevene besto den automatiske sjekken. Jeg godkjente to nye usikre setninger («I et emneprosjekt» står i CV-en, og «en stor del av løsningen» for «mye av det»). Kriterium 12 er bestått uten plan B |
| 442 | «usikker på om jeg skjønner hva du mener med g», «h og i er OK» og «skal ikke være noe mindre formelt enn det» | Tre gjennomgangsagenter fant 10 ting i testplanen. Sju rettet KI-en selv (commit, kommando, kilde for kostnaden, testnavn og at bare ett testbrev er brukt). Tre var vurderinger KI-en ikke hadde spurt meg om. KI-en forklarte «ganske greit» → «fungert godt» på nytt, og jeg godkjente alle tre. 1002 tester |
| 443 | «push» | KI-en pushet branchen og laget [PR #36](https://github.com/IBE160-2026/G68-grande/pull/36) med merknad om KI-feilene (KI-en vurderte selv noen endringer uten å spørre meg, et uklart første utkast til testplanen, og feil tegnsett i en logg). CI ble grønn på Linux og Windows |
| 444 | «merget» | Etter at jeg flettet, hentet KI-en `main`, satte story 5.2 til ferdig i sprint-status og krysset av i TO DO |
| 445 | «/bmad-build 5.3», «Skjul forklaringen» og «Behold hele» | KI-en laget planen for story 5.3 (markeringene i Korrektur). Jeg valgte at forklaringen over brevet skjules når setninger bare er fjernet, og at planen (ca. 2 700 tokens) ikke deles |
| 446 | «godkjenn og fortsett» | KI-en laget branchen `story-5-3-se-hva-som-er-endret`, og en hjelpeagent kodet de grønne setningene med «Du skrev», forklaringen og linjen om fjernede setninger. Tre gjennomgangsagenter fant 15 ting: fire ble rettet (den skjulte teksten ble med når man kopierte brevet, fjernede ble telt feil når én oppføring hadde to setninger, et navn og en docstring), én ble utsatt (ingen test kjører skriptet), og resten ble avvist med begrunnelse. 1029 tester |
| 447 | «det ser bra ut», «det var ikke helt det jeg mente …», «Egen retting etter 5.3» og «Angre den» | Jeg prøvde brevsiden i nettleseren og sa at brevet ikke har god flyt. KI-en trodde først jeg mente de grønne knappene og endret dem, men jeg mente teksten fra KI-en. Jeg bestemte at flyten rettes i en egen oppgave etter 5.3 (prompt og tre nye kjøringer med ekte KI), og at endringen av knappene angres |
| 448 | «push» og «merget» | KI-en pushet branchen og laget [PR #37](https://github.com/IBE160-2026/G68-grande/pull/37) med merknad om KI-feilene (misforstått tilbakemelding, spec uten alle seksjoner). CI ble grønn. Etter at jeg flettet, satte KI-en story 5.3 og epic 5 til ferdig i sprint-status og krysset av i TO DO |
| 449 | «/bmad-retrospective 5» | KI-en samlet bevisene for epic 5 (fire PR-er, spec-ene, loggene), kjørte tre linser over hele diffen og Korrektur-flyten mot den ekte nettsiden. Den foreslo dommen «godtatt med åpne punkter» og sju punkter: «Du skrev» sjekkes ordrett, testen mot sjekklisten, et langt eget brev måles, flyten, avstemming av planene og to punkter om arbeidsmåten |
| 450 | «Hva gir jeg en dom på?», «Hva mener du?» og «ja godkjent med åpne punkter, vi tar med alle 7 punktene, men hva er det som gjenstod fra epic fire …» | KI-en forklarte dommen og punktene enklere, og hva de to punktene fra retro 4 var (utsatte punkter skrives inn i de nye storiene når en story deles, og endringer i prompten samles før kjøringene). Jeg godkjente epic 5 med åpne punkter og alle sju punktene, og de to punktene fra retro 4 ble satt til ferdig |
| 451 | «push» og «/bmad-build retting av epic 5» og «Del opp: A nå» | KI-en pushet retrospektiven. Så delte den rettingene etter retro 5 i tre runder: A (strammere sjekk, gratis), B (langt brev og flyt, betalte kjøringer) og C (avstemming av planene). Jeg valgte å ta A nå |
| 452 | (ingen ny prompt, KI-en jobbet videre) | KI-en gjorde sjekken av Korrektur-svarene ordrett og fant underveis at testmodus måtte sjekke mot fila `eget-brev.txt`. En gjennomgangsagent fant 12 ting: blant annet at et manglende mellomrom etter punktum og usynlige tegn fra Word ville gitt feil. Elleve ble rettet, og én (ordlyden i prompten) ble utsatt til runde B. 1038 tester |
| 453 | «push» og «den er merget, jeg skal kjøre en clear før vi fortsetter» | KI-en laget [PR #38](https://github.com/IBE160-2026/G68-grande/pull/38) med merknad om KI-feilene, og CI ble grønn. Etter at jeg flettet, krysset KI-en av runde A i TO DO og oppdaterte loggen. Neste er runde B |
| 454 | «bmad-build kan vi kjøre både B og C etter retro av epic 5 sammen?» og «vi kan ta B alene, ja det er det jeg mener med flyt at det skal kunne leses mer naturlig» | KI-en anbefalte å ta B og C sammen, men jeg valgte B alene. KI-en sjekket først hva jeg mente med «flyt». Spec-en ble på ca. 2 300 tokens, og KI-en fant at et langt brev trolig ville bruke mer enn 90 sekunder |
| 455 | «godkjenn og fortsett» og «ja» | KI-en rettet prompten (bindeord, sammenslåtte setninger, `gammel` nøyaktig) og skrev et fiktivt brev på 14 585 tegn. Målingen ga 28 686 tokens og 190 sekunder (ca. 7,31 kr), over begge grensene |
| 456 | «A med 5000» og «ja» | Jeg valgte en grense på 5 000 tegn for brevfeltet. KI-en la den inn og kjørte de tre kjøringene. Alle besto kontrollen og sjekklisten |
| 457 | «kan du åpne alle brevene», «kan jeg få se dem uten det gamle … liker ikke «det gikk stort sett greit» ingen skriver dette i en søknad», «ja det stemmer, fjern slike vage endringer …», «nei ellers ser det bra ut» og «kjør» | KI-en viste brevene som vanlige brev. Jeg fant at «det har stort sett gått greit» sto i alle seks, selv om KI-en hadde vurdert dem som bestått. Plan B: vage vurderinger fjernes, og alle tre kjøringene ble kjørt på nytt |
| 458 | «godkjenner» | Jeg godkjente runde 2 for kriterium 12, også et feilaktig «Derfor» i ett brev. En gjennomgang med tre lag fant 20 ting, blant annet at prisen med lange tekster var for lav i testplanen |
| 459 | «1 push, 2 kan vente, 3 hva anbefaler du?» og «åpne nettsiden» | KI-en laget [PR #39](https://github.com/IBE160-2026/G68-grande/pull/39). Den anbefalte å ta hjelpeteksten om grensen i story 6.1, og startet nettsiden |
| 460 | «det ser ut til å fungere, en ting som jeg reagerer på er hvordan teksten fremstilles i nettleseren … en og en setning per linje …» og «da retter vi det nå» | KI-en sjekket først hva jeg mente, og fant årsaken: de grønne setningene var knapper som ikke kan brytes over linjer. Nå er de tekst som kan trykkes på, også med tastaturet. Jeg prøvde det, og det var mye bedre |
| 461 | «stopp nettsiden, push, je la inn en kommentar på forrige pr» | Jeg hadde flettet [PR #39](https://github.com/IBE160-2026/G68-grande/pull/39) før rettingen av brevsiden var pushet. KI-en fant det og laget [PR #40](https://github.com/IBE160-2026/G68-grande/pull/40) for de siste committene |
| 462 | «da har jeg merget, hvis jeg forstår koseptet med pull request rikitg …», «den er god, hva er runde c» og «kjør» | KI-en forklarte at hver runde er sin egen PR, som flettes når den er ferdig og prøvd, og at KI-en skal si «klar til fletting». Så rettet den PRD-en, epics, UX, epic-konteksten og README med beslutningene fra epic 5 og runde B |
| 463 | «ja du kan slette branchene, kan du kjapt bare gå igjen dette med mengden tokens så jeg forstår bedre?» og «okei men har vi satt ulike grenser for korrektur/full genrering nå?» | KI-en slettet sju flettede brancher og laget [PR #41](https://github.com/IBE160-2026/G68-grande/pull/41). Den forklarte tokens inn og ut, hvorfor svaret i Korrektur vokser med brevet, og at grensen på 5 000 tegn bare gjelder søknadsbrevet |
| 464 | «flettet» og «push det som er igjen» | Jeg flettet PR #41. Rettingene etter retro 5 (runde A, B og C) er ferdige, og neste er epic 6 |
| 465 | «/bmad-retrospective» og «6» | KI-en samlet bevisene for epic 6 (PR #42 og #43, spec-ene, loggene), kjørte tre linser over hele diffen og PDF-flyten mot den ekte nettsiden (PDF og tekst ga samme treff, tre filfeil samtidig, over 16 MB ga feilboksen). Den foreslo «godtatt med åpne punkter» og fem punkter: teksten fra en PDF får en øvre grense og ryddes, testene for filfeltet, spec og test for «samme tekst, nytt navn», avstemming av planene og papirene (også prompt-loggen, som ble glemt i epic 6), og at utsatte punkter følger storyen de peker på |
| 466 | «når tenker du at vi retter disse?», «La det være, rett spec/test» og «så lenge de faktisk er gjort kan de settes som ferdig, husker ikke selv om det er gjort» | KI-en foreslo én runde `retro-6-rettinger` før epic 7, og viste bevisene for de sju gamle punktene (runde A–C og spec-ene i epic 6). Jeg godkjente epic 6 med åpne punkter og alle fem punktene. Regelen for «samme tekst, nytt navn» beholdes, og de sju gamle punktene ble satt til ferdig |
| 467 | «/bmad-build 6», «Ja, under tekstboksen», ««Last opp PDF» (som UX)» og «Behold én spec (Anbefalt)» (ført i ettertid, 17. november) | KI-en laget konteksten for epic 6 og planen for story 6.1 (opplasting av PDF). Jeg valgte at tekstboksene får hjelpeteksten «Høyst 15 000 tegn.» og «Høyst 5 000 tegn.», at begge søppelbøttene gir fokus til «Last opp PDF» som i UX, og én spec selv om den var ca. 3 000 tokens |
| 468 | «godkjenn og fortsett» (ført i ettertid) | En hjelpeagent kodet «Last opp PDF», lesingen med pypdf og PDF-ene i testdataene på branchen `story-6-1-laste-opp-pdf`. PDF-ene fra Word hadde ingen usynlige tegn, og tabellprøven ga riktig rekkefølge. Tre gjennomgangsagenter fant 21 ting, og fem ble rettet. Den viktigste: Flask la opplastede filer over 500 KB i en midlertidig fil på disk, og nå holdes de i minnet. Ett punkt (ingen grense for tekstmengden fra en PDF) ble utsatt til 6.2. 1 104 tester |
| 469 | «kan du åpne disse filene slik at jeg kan lime de inn?», «hva mener du med å teste med ett filnavn som er ved 320px bredde?», «sånn det ser ut til at det blir dersom filnavnet er for stort så ser det slik ut sara_eksemp.....», «fikk ikke til å få opp filnavnet når jeg holdt musen over når jeg lagde siden mindre for da får jeg bare en difus ring som mus» og «da har jeg sjekket alt og det fungerte» (ført i ettertid) | Jeg prøvde 6.1 i nettleseren: opplasting i begge modusene, søppelbøtta og fokus, «Tilbake», et langt filnavn ved 320 px og høykontrast. Hele navnet vises når musa holdes over, men ikke i mobilvisningen, som later som det er berøringsskjerm |
| 470 | «push» og «merget» (ført i ettertid) | KI-en pushet branchen og laget [PR #42](https://github.com/IBE160-2026/G68-grande/pull/42) med merknad om KI-feilene (filer på disk og usynlige tegn rett i koden) og en kommentar om nettlesertesten. Etter at jeg flettet, satte KI-en story 6.1 til ferdig i sprint-status |
| 471 | «jeg prøvde for øvrig å legge inn pdf fil i alle feltene og trykket på sjekk min CV men da fikk jeg en feil», «får opp en side som sier. hmm, kan ikke nå denne siden», «nei det går fint» og «push» (ført i ettertid) | KI-en spurte først hva jeg så, før den endret noe. Feilsiden kom fordi nettsiden var stoppet etter PR-en, så det var ingen feil i koden. Jeg ville ikke prøve på nytt, og KI-en pushet loggen |
| 472 | «/bmad-build 6.2», «Tomt felt (Recommended)», ««Filene er for store…»», «Behold teksten (Recommended)», «Behold hele (Recommended)» og «Godkjenn og fortsett» (ført i ettertid) | KI-en laget planen for story 6.2 (feilmeldinger for filer). Jeg valgte at et felt med en avvist fil blir tomt, teksten «Filene er for store. Hver fil kan være på høyst 5 MB.» over 16 MB, at «for lang» beholder dagens tekst også for en PDF, og én spec selv om den var ca. 2 800 tokens |
| 473 | «fortsett» (ført i ettertid) | En hjelpeagent kodet sjekken av filtype, størrelse og uleselig PDF, siden for over 16 MB og testfilene i `testdata/feil/` på branchen `story-6-2-feilmeldinger-for-filer`. Grensen på 50 bokstaver skilte godt (0 mot 896–1 038). Tre gjennomgangsagenter fant 17 ting, og fire ble rettet, blant annet en test som aldri kunne feile. 1 184 tester |
| 474 | «push», «åpne nettsiden», «skjønner ikke hvilke filer jeg skal legge inn», «alt virker med unntak av at jeg får ikke melding "i testmodus er det kun testdata som fungerer" denne får jeg ikke» og «supert da fungert alt» (ført i ettertid) | KI-en laget [PR #43](https://github.com/IBE160-2026/G68-grande/pull/43) og startet nettsiden. Da jeg ikke skjønte hvilke filer jeg skulle bruke, laget den en mappe utenfor Git med én fil per test. Jeg prøvde tre filfeil samtidig, testmodus, et riktig felt som står igjen og over 16 MB. KI-en forklarte at meldingen om testdata ikke kommer når fila har en feil, fordi hvert felt bare viser én feil, og hvordan jeg kunne se at den fortsatt virker. Så skrev den kommentaren om nettlesertesten i PR #43 |
| 475 | «flettet» og «push» (ført i ettertid) | Etter at jeg flettet PR #43, satte KI-en story 6.2 og epic 6 til ferdig i sprint-status og pushet |
| 476 | «kommer vi til å rette dette med mengden som kan stå på en PDF fil som ble utsatt fra 6.1 nå? og hva mener du egentlig med åpne punkter? blir det rettet da eller hopper vi over ? for jeg vil rette det» og «push, men jeg ønsker å lage et nytt context vindu før vi retter» | KI-en forklarte at «åpne punkter» betyr at epic 6 er ferdig, men at de fem tiltakene skal rettes, og at grensen for teksten fra en PDF er punkt 1 i runden `retro-6-rettinger`. Den pushet retroen |
| 477 | «/bmad-build retro 6 rettinger», «Behold én (Anbefalt)», «Godkjenn og fortsett» og «Ja, slett dem» | KI-en laget planen for runden (ca. 2 000 tokens), og jeg valgte én spec og godkjente at de to flettede branchene for epic 6 slettes. En utvikler-agent rettet PDF-lesingen på branchen `retro-6-rettinger`: teksten kuttes rett over tegngrensen før den lagres, mellomrom foran linjeskift fjernes, én side som feiler gjør ikke hele PDF-en tom, og pypdf logger ikke linjer fra fila. Testene sender nå filfeltet slik nettleseren gjør. Beslutningene fra 6.1 og 6.2 er ført inn i `epics.md`, UX-en og AD-9, og README, testplanen og de utsatte punktene er oppdatert. Tre gjennomgangsagenter fant 16 ting, og ti ble rettet. De to flettede branchene er slettet. 1 206 tester |
| 478 | «push» og «da er den merget, men fikk ikke testet i nettsiden da den ikke kjøere nå» | KI-en pushet branchen og laget [PR #44](https://github.com/IBE160-2026/G68-grande/pull/44) med merknad om KI-feilene. Jeg flettet den uten å prøve i nettleseren, fordi nettsiden ikke kjørte. Prøven står som åpent punkt i TO DO, og KI-en oppdaterte TO DO, prompt-loggen og sesjonsloggen på main |
| 479 | «1) push, 2) slett 3) åpne» og «det fungerte supert» | KI-en pushet main, slettet den flettede branchen `retro-6-rettinger` og startet nettsiden. Jeg lastet opp `cv.pdf` og `annonse.pdf` fra case 1, og resultatsiden kom som før. KI-en skrev kommentaren om nettlesertesten i [PR #44](https://github.com/IBE160-2026/G68-grande/pull/44) og stoppet nettsiden. Rettingene etter retro 6 er ferdige, og neste er epic 7 |
| 480 | «/bmad-build 7», «Beholde hele (Anbefalt)», «Godta (Anbefalt)», «Godkjenn og fortsett» og «fortsett» | KI-en startet epic 7 med story 7.1 «Nytt forslag» og laget planen (ca. 2 200 tokens). Jeg valgte å beholde hele storyen, så vinduet på resultatsiden fra retro 3 kom med, og godtok at en søknad med «Nytt forslag» kan koste ca. 3,82 kr med lange tekster. En utvikler-agent kodet storyen på branchen `story-7-1-nytt-forslag`: «Nytt forslag» under nedlastingen, vinduet «Vil du ha et nytt forslag?», det gamle brevet beholdes når KI-en feiler, og Korrektur bruker alltid originalbrevet. Kodegjennomgangen med tre hjelpeagenter fant 15 funn. Fem ble rettet: blant annet skjulte nedlastingen KI-feilboksen, og KI-en hadde gjort fem tester svakere. Ett ble utsatt (nettlesertester for vinduet, issue #16), og resten ble avvist. 1 244 tester besto |
| 481 | «kan du åpne nettsiden», «alt ser ut til å fungere!» og «… du kan pushe» | KI-en startet nettsiden fra branchen `story-7-1-nytt-forslag`, og jeg prøvde «Nytt forslag», vinduet, Esc, Korrektur, resultatsiden og høykontrast. Alt virket. KI-en pushet branchen, laget [PR #45](https://github.com/IBE160-2026/G68-grande/pull/45) med merknad om KI-feilene og kommentar om nettlesertesten, og CI ble grønn. Jeg flettet PR-en |
| 482 | «hva er forskjellen på resultatsiden og brevsiden?», «men det er jo ikke laget noe brev på resultatsiden så det er jo unødvendig …», «b, da skjønte jeg, men skriv …» og «1 a, holder med den første» | KI-en forklarte at vinduet på resultatsiden bare kommer når et brev alt finnes (etter tilbakeknappen), og spurte hva jeg mente før noe ble endret. Jeg valgte at vinduet skal stå, men med egen tekst på resultatsiden: «Du har alt et brev. Det blir slettet hvis du trykker på «Ja, lag nytt forslag».» |
| 483 | «åpne, den siste pushen er merget», «alt ser riktig ut, push» og «flettet» | KI-en startet nettsiden fra den nye branchen, og jeg sjekket at vinduet på resultatsiden har den nye teksten og at brevsiden har den gamle. KI-en pushet `main` og branchen, laget [PR #46](https://github.com/IBE160-2026/G68-grande/pull/46) med kommentar om nettlesertesten, og CI ble grønn. Jeg flettet PR-en, og KI-en krysset av punktet i TO DO |
| 484 | «/bmad-build 7.2», «Noto Sans (Anbefalt)», «Beholde hele (Anbefalt)» og «1» | KI-en laget planen for story 7.2 «Laste ned brevet som PDF» (ca. 2 200 tokens). Jeg valgte skriften Noto Sans 11 pt og å beholde hele storyen, og godkjente planen. En utvikler-agent kodet den på branchen `story-7-2-laste-ned-pdf`: «Last ned som PDF» ved siden av «Last ned som Word», og hver knapp blir grønn for seg. Tre agenter gikk gjennom koden, fire små rettinger (kommentarer og arkitekturen) ble gjort, og 1 288 tester består |
| 485 | «åpne nettsiden», «hvordan skrur jeg av høykontrast» og «alt er sjekket og det fungerer» | KI-en startet nettsiden fra branchen `story-7-2-laste-ned-pdf` og forklarte hvordan høykontrast slås av (venstre Alt + venstre Shift + Print Screen). Jeg prøvde Word og PDF, vinduet, PDF-fila med æøå, «Nytt forslag», Korrektur, smal skjerm og høykontrast, og alt virket. KI-en pushet branchen, laget [PR #47](https://github.com/IBE160-2026/G68-grande/pull/47) med kommentar om nettlesertesten, og CI ble grønn |
| 486 | «stopp nettsiden og den er flettet nå» | KI-en stoppet nettsiden, hentet `main` etter at jeg flettet [PR #47](https://github.com/IBE160-2026/G68-grande/pull/47), og satte story 7.2 til ferdig i sprint-statusen og TO DO. Punktet om å endre kriterium 5 hvis PDF-nedlastingen ble kuttet, er krysset av, for den ble ikke kuttet |
| 487 | «/bmad-build 7.3», «Samme vask (anbefalt)», «Behold hele (anbefalt)» og «Godkjenn og fortsett» | KI-en laget planen for story 7.3 «Gjenbruke nøkkelordlisten når bare CV-en er endret» (ca. 2 400 tokens). Jeg valgte at annonsen sammenlignes med samme vask som testmodus, så «C++» byttet til «C#» regnes som lik annonse, og å beholde hele storyen. En utvikler-agent kodet den på branchen `story-7-3-gjenbruke-nokkelordlisten`: er annonsen lik, brukes den samme nøkkelordlisten, og KI-en kalles bare for gap-analysen. Tre agenter gikk gjennom koden, fire små rettinger ble gjort, ett eldre punkt ble utsatt, og 1 305 tester består |
| 488 | «åpne» og «alt stemmer» | KI-en startet nettsiden fra branchen `story-7-3-gjenbruke-nokkelordlisten`. Jeg prøvde story 7.3 i testmodus: tomme linjer i CV-en ga samme resultatside med samme prosent, og en endret annonse ga feilen om testdata som før. KI-en pushet branchen og laget [PR #48](https://github.com/IBE160-2026/G68-grande/pull/48) med kommentar om nettlesertesten |
| 489 | «flettet» | KI-en sjekket at [PR #48](https://github.com/IBE160-2026/G68-grande/pull/48) var flettet med grønn CI på Linux og Windows, stoppet nettsiden, hentet `main` og satte story 7.3 til ferdig i sprint-statusen og TO DO |
| 490 | «/bmad-help», «/bmad-build 7.4» og «godkjenn og fortsett» | KI-en viste at neste steg var story 7.4 og laget planen for «Pynt: fyrverkeri og bevegelse» (ca. 2 100 tokens) med to egne valg: ikke fyrverkeri ved feilboks eller i høykontrast. Jeg godkjente. En utvikler-agent kodet den på branchen `story-7-4-pynt-fyrverkeri`, og tre gjennomgangere fant 20 punkter: 2 rettet (farten på skjermer med 120 Hz og en ubrukt testparameter), 1 utsatt (ingen nettlesertest for skriptet, issue #16), resten avvist. 1 319 tester besto |
| 491 | «kan du åpne, ja jeg har flere som kan prøve nettleseren» og «alt ser ut til å fungere som det skal» | KI-en startet nettsiden fra branchen `story-7-4-pynt-fyrverkeri` og krysset av avtalen for kriterium 13 (jeg har flere som kan prøve nettsiden). Jeg prøvde story 7.4 i nettleseren, og alt virket. KI-en pushet branchen og laget PR-en med kommentar om nettlesertesten |
| 492 | (ingen ny prompt, jeg flettet PR-en selv) | KI-en så at [PR #49](https://github.com/IBE160-2026/G68-grande/pull/49) var flettet med grønn CI på Linux og Windows, stoppet nettsiden, hentet `main` og satte story 7.4 til ferdig i sprint-statusen og TO DO |
| 493 | «/bmad-build 7.5» og «godkjenn og fortsett» | KI-en spurte om story 7.5 skulle deles i to (vinduet ved utlogging og arbeidsgiveren i filnavnet). Jeg valgte én story og sa ja til underagenter. KI-en laget planen (ca. 2 300 tokens) med to egne valg: flere bindestreker blir én, og uten JavaScript logges man ut med en gang. Jeg godkjente. En utvikler-agent kodet den på branchen `story-7-5-logg-ut-og-filnavn`, og tre gjennomgangere fant 16 punkter: 5 rettet (blant annet ß, ł og œ i filnavnet og to svake tester), 1 utsatt (ingen nettlesertest for vinduet, issue #16), resten avvist. 1 385 tester besto |
| 494 | «åpne» og «alt fungerer» | KI-en startet nettsiden fra branchen `story-7-5-logg-ut-og-filnavn` og åpnet den i nettleseren. Jeg prøvde story 7.5 (vinduet før utlogging, utlogging med en gang etter nedlasting, vinduet igjen etter «Nytt forslag» og filnavnet med arbeidsgiveren), og alt virket. KI-en pushet branchen og laget PR-en med kommentar om nettlesertesten |
| 495 | «har vi logget sesjonslogg memlog osv i det siste?» og «nå er PR50 flettet så du kan pushe nå» | KI-en sjekket at alt var logget (sesjonslogg, `issues.md`, prompt-logg, TO DO, kopiene og notatet). Bare en loggcommit var ikke pushet, og memlog lages ikke av `bmad-build`. [PR #50](https://github.com/IBE160-2026/G68-grande/pull/50) var flettet med grønn CI på Linux og Windows, så KI-en la loggcommiten på `main` og satte story 7.5 og epic 7 til ferdig i sprint-statusen og TO DO |
| 496 | «/bmad-retrospective 7», «Ja, med åpne punkter», «Godta, skriv i README», «Ja, stå stille ved feil», «Egen runde før epic 8» og «Ja, alle tre til done» | KI-en samlet bevisene for epic 7 (PR #45–#50, spec-ene, loggene), kjørte tre linser over hele diffen og flytene mot den ekte nettsiden i testmodus (nytt forslag, Word og PDF med arbeidsgiveren i filnavnet, gjenbruken, vinduet før utlogging, Korrektur). Den fant blant annet at brevet kan slettes uten vinduet når CV-en endres etter «Tilbake», og at beslutningene mine fra spec-ene ikke er ført inn i planene. Jeg godkjente epic 7 med åpne punkter, godtok at brevet kan slettes på den måten (skrives i README), valgte at prosentlinjen står stille ved feilmelding, og at rettingene gjøres i en egen runde `retro-7-rettinger` før epic 8. Tre gamle tiltak ble satt til ferdig. |
| 497 | «1 push 2 ja rettinger», «Beholde hele (Anbefalt)» og «Godkjenn og fortsett (Anbefalt)» | KI-en pushet `main` og laget planen for runden `retro-7-rettinger` (ca. 2 300 tokens). En underagent kodet den på egen branch: en test for advarselen før utlogging når «Nytt forslag» feilet, Word-nedlastingen skjuler ikke feilboksen for PDF, prosentlinjen står stille ved feilmelding, og beslutningene mine fra 7.2–7.5 i `epics.md`, UX-en, arkitekturen og README. Gjennomgangen fant 16 punkter: 8 små rettinger, 1 utsatt (nettlesertest, issue #16), resten avvist. 1 392 tester består. |
| 498 | «åpne», «fortsett» og «ser bra ut» | KI-en startet nettsiden fra branchen `retro-7-rettinger` (første gang ble den stoppet fordi PC-en hadde lite minne) og åpnet den i nettleseren. Jeg prøvde prosentlinjen på resultatsiden og resten av epic 7 i testmodus, og alt så bra ut. KI-en stoppet nettsiden, pushet branchen og laget PR-en med kommentar om nettlesertesten. |
| 499 | «den er merget» | KI-en sjekket at [PR #51](https://github.com/IBE160-2026/G68-grande/pull/51) var flettet med grønn CI på Linux og Windows, hentet `main`, satte de tre punktene for rettingene fra retro 7 til ferdig i sprint-statusen og kopien, krysset av i TO DO og slettet branchen `retro-7-rettinger`. |
| 500 | «/bmad-build 8», tre valg («README + Lax i koden», «Ja, ta det med», «3 bilder, øverst») og «godkjenn og fortsett» | KI-en laget sammendraget for epic 8 og planen for story 8.1 på branchen `story-8-1-readme-for-sensor`, og spurte meg om CSRF, «SQL» i «MySQL» og skjermbildene. En underagent gjorde README ferdig (statuslinja, «Skjermbilder» øverst, CSRF og «SQL» under kjente begrensninger, mappestrukturen og retro 5–7) og satte `SameSite=Lax` med en test. Tre gjennomganger fant at CSRF-teksten lovet for mye (lenker og andre sider på `localhost` stoppes ikke), og at testen hadde feil kravnummer. Det ble rettet, og at «/last-ned» endrer noe ved en vanlig lenke, er utsatt. Skjermbildene tar jeg selv. |
| 501 | «bildene ligger der nå» og «merget, så bildene riktig» | KI-en startet nettsiden og ga meg en oppskrift på de tre skjermbildene. Jeg tok dem med ekte KI på 75 % zoom. KI-en ga filene små bokstaver (GitHub skiller mellom store og små), sjekket bildene og alternativtekstene, pushet og laget [PR #52](https://github.com/IBE160-2026/G68-grande/pull/52). Etter at jeg hadde flettet den og sett at bildene vises riktig, satte KI-en story 8.1 til ferdig i sprint-statusen og kopien, krysset av i TO DO og slettet branchen. |
| 502 | Start av story 8.2 med `bmad-build`, og to valg (ingen nettlesertester for skriptene, og dele storyen i 8.2.1 og 8.2.2) | KI-en laget planen for story 8.2.1. En underagent skrev testplanen med alle de 14 kriteriene, klonet repoet til en tom mappe og fulgte README (alt virket), og laget sjekker for kontrast og etiketter. Tre gjennomganger fant 23 punkter, blant annet at to av KI-ens egne sjekker kunne si «bestått» uten å sjekke noe. 15 ble rettet, 2 utsatt og 6 avvist. |
| 503 | «/bmad-help», «kan du åpne nettsiden», «kan du lage en oversiktlig liste for hva jeg skal gjøre steg for steg», resultatene fra rundene, «det som er viktig for meg er at det er så enkelt som mulig for sensor», «ja push» og «stopp nettsiden, og mergen er gjennomført» | KI-en startet nettsiden og laget en liste i fem runder. Jeg prøvde alt i nettleseren, også med ekte KI (ca. 0,86 kr), og alt besto. KI-en førte resultatene inn i testplanen og la til steget «1. Hent koden» (`git clone` eller ZIP) i README. Så pushet den og laget [PR #53](https://github.com/IBE160-2026/G68-grande/pull/53) med «Closes #16». Etter at jeg hadde flettet, stoppet KI-en nettsiden, krysset av i TO DO og slettet branchen. Story 8.2 står som «in-progress» til 8.2.2 er ferdig. |
| 504 | «hvorfor kan den ikke gjøres før etter 29. november», «vi kjører på med kriterium 13», «enig», svarene fra testpersonen, «ja det stemmer at han ikke kjente til prosjektet, push» og «PR54 er merget» | KI-en forklarte at datoen var en rest fra sjekkpunktet 29. november, som ble nådd 12. november. Den laget en oppskrift med to spørsmål og et forslag til når testen er bestått, og jeg godkjente forslaget. En kollega som ikke kjente prosjektet, tok testen. Han fant det som manglet i CV-en, men sa først hva 50 % ikke betyr da jeg spurte på nytt. KI-en sa at det lå på grensen, og jeg valgte «bestått med en merknad». KI-en førte det inn i testplanen og laget [PR #54](https://github.com/IBE160-2026/G68-grande/pull/54). Etter at jeg hadde flettet, slettet KI-en branchen. |
| 505 | «starte med de åpne punktene», «det plager ikke meg», «2) ja … 7) ja», «jeg er enig å droppe 3, 5 og 6», «ja gjør det» (måle 5 000 tegn og prøve knappen), «ser bra ut», «push» og «merget» | KI-en forklarte de sju åpne punktene enkelt, og jeg bestemte hvert av dem. Tre ble droppet, ett ble stående som kjent begrensning i README, og den tomme raden oppe til høyre plaget meg ikke. KI-en la til «Lag ny søknad» i feilboksen når alle KI-kallene er brukt, på innleggingen og resultatsiden, men ikke på brevsiden, fordi brevet da ville blitt borte. Grensen på 5 000 tegn ble målt med ekte KI: 68,6 s og 10 000 tokens, ca. 3,02 kr. Jeg prøvde knappen med grensen satt til 2 kall bare for prøven. KI-en laget [PR #55](https://github.com/IBE160-2026/G68-grande/pull/55), og etter at jeg hadde flettet, slettet den branchen. |
| 506 | «supert du kan gjøre punkt 2 og 3» (den korte prompt-loggen og den nye sjekken av konkurrentene) | KI-en sjekket Jobscan, Rezi, Teal og Kickresume på nytt med nettsøk og ved å lese sidene. Ingen har fått norsk, KI-korrektur av eget brev med markerte endringer eller en telleregel, så differensieringen holder. Nytt er at Teal har en «Cover Letter Checker» som gir tilbakemelding, men ikke markerte endringer. Teal-sidene blokkerte lesing igjen. KI-en laget også [`prompt-logg-kort.md`](prompt-logg-kort.md) med de viktigste valgene mine og KI-feilene for hele prosjektet, og lenket til den fra README. |
| 507 | «så kun disse 4 punktene ingenting som ligger å lurer? kan du nå ta en ny sjekk i forhold til sensorveiledningen om det er noe vi mangler?» og «teksten er ok, comitt» | KI-en gikk gjennom de åpne punktene og alle sju kriteriene i sensorveiledningen mot repoet: commits og PR-er, tester og CI, README, hemmeligheter i historikken, filer som ikke hører hjemme, og rester i koden. Den fant to småting. Sprint-statusen på GitHub sa at story 8.2 ikke var påbegynt, og README pekte ikke til kuttlisten, selv om sensor ser etter at det som er utelatt fra proposal, er begrunnet. Jeg godkjente et nytt avsnitt i README, «Hva er med, og hva er kuttet». |
| 508 | «dette punktet stusser jeg litt på, også kom jeg på å at vi ikke har en tilbakeknapp fra brevsiden», «kan du vise meg tabellen?», «ønsker ikke noe mer kode, men vi må ha en begrunnelse» og «ja det ser bra ut» | KI-en forklarte punktet om nettlesertester med enklere ord og viste tabellen over skriptene jeg har prøvd for hånd. Teksten i den korte prompt-loggen ble skrevet enklere. At brevsiden ikke har «Tilbake», var bestemt i UX, men grunnen var ikke skrevet ned. Den står nå i `EXPERIENCE.md`: brevet kan slettes uten spørsmål hvis man går tilbake og endrer noe, så en knapp ville gjort det lettere å miste brevet. Ingen ny kode. |
| 509 | «/bmad-retrospective 8», «Ja, ta den nå», «Rette den», «Egen runde nå», «hva anbefaler du?», «Ja, begge», «Godkjent med åpne punkter» og «Begge ferdig» | KI-en samlet bevisene for epic 8 (PR #52–#55, spec-ene, loggene) og kjørte tre linser over hele diffen. Den viktigste feilen var i oppryddingen (PR #55): «Lag ny søknad» i feilboksen kan slette et brev som ikke er lastet ned. KI-en prøvde det med en midlertidig test og slettet den etterpå. Jeg valgte å rette det i en egen runde, ta med begge tekstene KI-en anbefalte, og overstyre dommen fra «rejected» til «godkjent med åpne punkter», fordi bare andre prøve fra en ny kopi står igjen. Retrospektiven har 4 punkter, og sprint-statusen og TO DO er oppdatert |
| 510 | «/bmad-retrospective gjennomfør rettinger av 8», «Gå til brevet», «Ja, bruk den» (begge tekstene), «Behold hel» og «godkjenn og fortsett» | KI-en laget planen for runden `retro-8-rettinger` på egen branch ([`spec-retro-8-rettinger.md`](8-koding/spec-retro-8-rettinger.md)). Jeg valgte at feilboksen på resultatsiden og innleggingen får knappen «Gå til brevet» i stedet for «Lag ny søknad» når søknaden har et brev, så brevet ikke slettes, og godkjente teksten om å laste ned brevet og setningen om 47 % i README. KI-en kodet det med nye tester og rettet kommentarene, README, testplanen og planene. Tre linser gikk gjennom koden (tiltak 4 i retro 8: også rettinger får en gjennomgang). De fant 16 punkter: 8 rettet, 7 avvist og 1 utsatt («Tilbake» på modusvalget kan også slette brevet, og det fantes fra før). 1 423 tester består |
| 511 | «kan du forklare det du mente med det lille hullet? åpne nettsiden og lag en liste på hva jeg skal gjre», «ja det virket, legg det inn i readme» og «da er den flettet» | KI-en forklarte at «Tilbake» på modusvalget går til startsiden, som begynner på en ny søknad, så brevet blir borte uten spørsmål. Den startet nettsiden med grensen satt til 3 KI-kall bare i minnet og ga meg en liste med fem punkter. Jeg prøvde med ekte KI, og «Gå til brevet» og den nye teksten virket. Jeg valgte at hullet bare skrives i README («tre måter») og ikke rettes i koden så nær levering. KI-en førte prøven inn i testplanen, la til setningen i README og laget [PR #56](https://github.com/IBE160-2026/G68-grande/pull/56) med en kommentar om nettleserprøven. Etter at jeg flettet, ble tiltak 1–2 i retro 8 satt til ferdig i sprint-statusen, TO DO og `issues.md` |
| 512 | «hva gjenstår sånn for hele prosjektet?» og «kommer ikke til å ha mer tid til å gjøre mer så ønsker å sette dette til valgt bort, fornøyd med det jeg har nå» | KI-en listet det som gjenstår før levering 15. desember: story 8.2.2 (andre prøve fra en ny kopi, både `git clone` og ZIP) og en sluttsjekk av repoet. De valgfrie «hvis tid»-punktene (mørk modus, prøve Teal, Rezi og Kickresume selv, kriterium 13 med én person til) er merket som valgt bort i `todo.md` og `issues.md` |
| 513 | «Hei, da ønsker jeg å gjøre det som er gjenværende av prosjektet!», «kan du gi meg en rekkefølge jeg kan bruke når jeg skal gjennomføre zip?», «ja den må med!», «hele denne listen du skrev til meg: steg for steg må stå i readme!» og «teksten er grei» | Story 8.2.2, andre prøve fra en ny kopi. KI-en tok `git clone` i PowerShell med tomt mellomlager for uv, og alt besto (1 423 tester). Jeg tok ZIP-fila selv, slik en sensor ville gjort, og nettsiden virket, men jeg lurte på mye underveis: ZIP-fila mistet `.zip` og glidelåsen, det skjedde forskjellige ting når jeg dro og når jeg trykket, «Pakk ut alle» ga to mapper inni hverandre, terminalen sto stille, og testmodus ser man først etter innloggingen. Jeg bestemte at hele lista KI-en laget til meg, skal stå steg for steg i README. KI-en skrev om «Installasjon og oppstart» (uv først, så koden, ZIP-fila bare fra Nedlastinger, hva terminalen viser, og nye steg for å prøve og stoppe nettsiden), og jeg tok ZIP-prøven på nytt etter den nye teksten. Resultatet står i testplanen. |
