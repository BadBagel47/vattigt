# BACKLOG – Vättigt

ID-serie: en gemensam löpande nummerserie. B = bugg, F = funktion, D = planering/design.
Prioritet: Hög, Medel, Låg.

## Öppet

| ID | Prio | Status | Beskrivning |
|---|---|---|---|
| D-003 | Hög | Väntar på användaren | Välj bland förslagen i docs/DESIGN.md: namn på vapen, banor, väsen, spellägen. Svara på de öppna frågorna i HANDOFF.md. |
| F-049 | Medel | Pågår (2026-12-20, session Vättigt, main) | Installera network-kits uppdateringsflöde (`templates/update-network-kit.yml` i network-kit) i `.github/workflows/`, så att nya rättningsversioner av network-kit föreslås av sig själva: flödet lägger versionen på en egen gren, kör network-kits snabbprov och spelets prov och skapar ett ärende med resultatet; agenten för sedan in grenen. Från network-kit 2026-11-19 (ägarens Q13). Vättigt har v0.11.2; senaste är v0.17.0. |
| B-050 | Hög | Pågår (2026-12-20, session Vättigt, main) | Kodgranskningen (CodeQL, påslagen av ägaren; rapporterat av trythis-infra 2026-12-07) flaggar "Incomplete URL substring sanitization" i spelets kod: kontrollen om sidan körs från GitHub Pages (värdnamnet slutar på github.io) godtar även andra adresser som slutar likadant. Bedömning: ingen verklig säkerhetsrisk, kontrollen styr bara om onlineknappen visas och ger ingen behörighet; däremot död kod sedan Pages stängts. Rättelse: ta bort kontrollen så att onlinespel alltid erbjuds när sidan visas över http/https. |
| F-051 | Medel | Väntar på network-kit | Kodgranskningen flaggar två fynd i kopian av network-kit: "Creating biased random numbers" (slumptal tas med rest-division, t.ex. i rumskoder) och "Resource exhaustion". Rättas i network-kit (rapporterat av trythis-infra 2026-12-07); därefter tas en ny version in (hör ihop med F-049). |
| D-052 | Medel | Pågår (2026-12-20, session Vättigt, main) | Webbgrunderna ur agentreglernas WEB.md (regelversion 1.14), se Pending adaptation i HANDOFF.md: egen pil i rullgardinsmenyerna, nedtryckt läge på knappar, fokusring i spelets färger i textfälten. Kräver godkännande (punkt 1.1). |
| B-053 | Hög | Pågår (2026-12-20, session Vättigt, main) | Utvecklings- och publiceringsverktyget wrangler (4.162.0) drar in sårbara versioner av ws (GHSA-37g9-w4hg-h9qr, high) och semver (moderate) via miniflare. Gäller bara verktyget, inte det som körs i Workern. Rättat från wrangler 4.171 (rapporterat av INFRA 2026-12-20; Bricks kör 4.176.0 utan problem). Rättelse: uppdatera wrangler till senaste, kör testerna och en provpublicering (dry-run) och kontrollera att npm audit är ren. |
| D-012 | Medel | Parkerad | Musik: chiptune möter svensk folkmusik. Utkast 1 av Midsommarpolskan (docs/music/index.html) används tills vidare; användaren är inte helt såld. Tas upp igen när spelet är spelbart. Idéer: låt per bana, musik i lager som följer läget, korta slingor per lag och händelse. |

## Proposed runs

Prioriterat för: säkerhet och synliga fel först, sedan underhåll.

- **A** – standardmodell, medelnivå – Säkerhetsfynd
  - B-053 – Uppdatera publiceringsverktyget till en version utan de kända säkerhetshålen
  - B-050 – Ta bort den gamla GitHub Pages-kontrollen, så att kodgranskningens fynd försvinner och onlinespel alltid erbjuds
- **B** – standardmodell, medelnivå – Uppdatera network-kit
  - F-049 – Installera network-kits uppdateringsflöde, så att nya rättningsversioner föreslås av sig själva
  - F-051 – Ta in network-kits rättelser av kodgranskningens fynd när de finns (väntar på network-kit)
- **C** – standardmodell, medelnivå – Webbgrunder (punkt 1.1)
  - D-052 – Egen pil i rullgardinsmenyerna, tydligt nedtryckta knappar och fokusring i spelets färger

Parkerat: D-012 (musik).

## Klart

| ID | Klart | Beskrivning |
|---|---|---|
| F-043 | 2026-11-18 | Spelet kopplat till network-kits adminsida (Nya spelare av/på, tidsstyrning, nödstopp, dagsbudget, spellänkar) och adminsidans meddelanden visas i spelet, på svenska för de fasta meddelandena. Inga mätningar av anslutningen. |
| F-041 | 2026-11-18 | Banorna Älven (flytande stockar som driver mellan turerna, en damm som brister och höjer vattnet) och Villaområdet (studsmatta som kastar tillbaka allt, robotgräsklippare). Elva banor totalt. |
| D-047 | 2026-11-18 | Nya kontroller: kors till vänster (◀ ▶ gå, ▲ ▼ sikta), meny och ljud som små ikoner, smal vapenknapp med styrkemätaren under, stor rund Skjut som hålls in för styrka och Hoppa bredvid. Dra i bilden ställer bara vinkeln. Tangentbordet: håll in Enter. |
| B-048 | 2026-11-18 | Siktet speglas till den nya sidan när vätten vänds med ◀ ▶. |
| F-046 | 2026-11-18 | network-kit v0.11.2 inne (från v0.8.0). Inget ändras i spelet; adminsidans funktioner används först när spelet kopplas dit (F-043). |
| F-045 | 2026-11-18 | Rumskoden och QR-koden står centrerade i sidokolumnen på delningsskärmen när telefonen ligger. |
| F-044 | 2026-11-18 | Delningsskärmen: status och Starta matchen direkt under lagen (före inställningarna), två kolumner även på små telefoner liggande, lagnamnen får plats i rutan, och knappen Dela länk på telefoner som kan dela. |
| F-042 | 2026-11-18 | network-kit v0.8.0 inne: rumskoder med 6 tecken, gränser per besökare mot överbelastning. Adminsidan och mätningar flyttade till F-043. |
| F-037 | 2026-11-18 | Valbara regler: Lagom-zonen (skott med lagom styrka tas inte av vinden) och Jantelagen (laget som leder får sämre lådor), i eget spel och lobbyn. Datorn använder lagom-zonen på lagom och svår nivå. |
| F-036 | 2026-11-18 | Banorna Raukarna (raukar som välter när foten skjuts bort) och Slätten (dubbel vind, kvarnvingar som slår tillbaka skott). Älven och Villaområdet flyttade till F-041. |
| F-035 | 2026-11-18 | Spellägena Boet (laget vars bo förstörs förlorar) och Stången (flest vättar vid midsommarstången efter en runda ger en poäng, först till fem vinner). Val i eget spel och lobbyn; datorn spelar båda och går mot stången. |
| F-040 | 2026-11-18 | network-kit v0.6.0 inne: en telefon som tappar nätet märks på ungefär 5 sekunder, och den vars tur det är tar över först om den som kör matchen försvinner. |
| F-039 | 2026-11-18 | Styrkan går att ändra utan att dra i bilden: reglaget Styrka under vapnet, eller Skift + pil vänster/höger på tangentbordet. |
| F-038 | 2026-11-18 | Sikta med pil upp och pil ner, på tangentbordet och med knapparna ▲ ▼ på skärmen. Skjut med Enter eller knappen Skjut, som visas när man har siktat med pilarna. Styrkan är den senaste. |
| F-032 | 2026-11-18 | Spelläget Kubb: fäll motståndarens fem kubbar och sist kungen; fälls kungen för tidigt förlorar man. Val i eget spel och i lobbyn, datorn spelar det också. Boet och Stången flyttade till F-035. |
| F-033 | 2026-11-18 | Pratbubblor på dialekt (göteborgska med ordvitsar, skånska, norrländska med bara "jo", eller tyst), valt per lag i lagbyggaren. |
| F-034 | 2026-11-18 | Banorna Fjället (snö som rasar som laviner) och Takåsarna (koppartak, kanaler, tunnelbana mellan tre stationer). Övriga banor flyttade till F-036. |
| D-001 | 2026-11-13 | Första designförslaget: stil, banor, arsenal, väsen, spelidéer (docs/DESIGN.md). |
| F-029 | 2026-11-17 | Metspöt: kasta ut linan, svinga med pilarna, släpp med Hoppa; avslutar inte turen. |
| F-030 | 2026-11-17 | Datormotståndare i tre nivåer (lätt, lagom, svår): "Spela mot datorn" på startsidan och Motståndare i eget spel. Bara på en telefon, inte online. |
| F-031 | 2026-11-17 | network-kit v0.5.1 inne (felrättningar: platsen i laget tillbaka efter lång frånvaro, namnet syns direkt). |
| D-006 | 2026-11-17 | Typsnitten ligger i spelet med licenser; inga anrop till Google från någon sida. |
| F-028 | 2026-11-17 | Lådor av/på i eget spel och online. |
| F-027 | 2026-11-17 | Skurhinken, Kräftskivan och Snöbollen. Metspöt väntar (F-029). |
| D-026 | 2026-11-17 | Banan Borås (parkeringshus, ån, regn, slukhål, fel vara i lådor, bronsstaty) och Knallen som byter vapen. |
| F-024 | 2026-11-17 | Lådor varannan runda: postpaket med vapen, fikakorg med liv, fallskärm, förstörs av smällar. |
| F-025 | 2026-11-17 | Fem till: Jasså 39, Prinsesstårtan, Plattpaketet, Halmbocken och Enkel biljett till Borås. Vapnen väljs nu i en meny (tolv får inte plats i panelen). |
| D-010 | 2026-11-17 | Borås: stämpeln Bara i Borås med dansbandsslinga och verktyget Enkel biljett till Borås. Banan och Knallen är kvar (D-026). |
| F-023 | 2026-11-17 | Fyra nya vapen: Köttbullar, Fallukorv, Dalahästen och Älgtestet. |
| F-021 | 2026-11-17 | Online väljer rumsägaren lag från sin lagbyggare, vättar per lag, turtid, vårflod och vapen (under "Inställningar för matchen" i lobbyn). |
| F-022 | 2026-11-17 | Flyttblock som faller och rullar, gruvvagnen som rullar när den knuffas, dimman som döljer motståndarlaget. |
| D-018 | 2026-11-17 | Kobbarna, Trollskogen och Gruvan spelbara: granit och flyttblock tål mer, trä går sönder lätt, trollet kastar sten på natten, lyktor släcks av smällar och mörker i gruvan. Inte med: block som rullar, gruvvagnen, dimma som döljer. |
| D-019 | 2026-11-17 | Eget spel (bana, stämning, lag, vättar per lag, turtid, vårflod, vapen, förhandsvisning med riktig grafik) och lagbyggare (namn, färg, luva, fem vättar, sparas i webbläsaren). Online: rumsägaren väljer bana och stämning. |
| D-020 | 2026-11-17 | Beslut: vättarna behåller sin storlek på banan tills vidare. |
| D-017 | 2026-11-17 | Lagnamnet Vätternrundan bytt mot Vättrundan i spelet, mockupsidorna och designförslaget. |
| D-004 | 2026-11-17 | Tre nya banor som mockup: Kobbarna, Trollskogen, Gruvan (docs/maps/). |
| D-007 | 2026-11-17 | Vättarna i större format, 16 × 22, med rörelser och varianter (docs/characters/). |
| D-008 | 2026-11-17 | Mockup av startmeny, eget spel med stämningsreglage (riktig grafik) och lagbyggare (docs/screens/). |
| D-005 | 2026-11-17 | Namnen mot varumärken (docs/NAMES.md). Vätternrundan bör bytas; övriga kan behållas med försiktighet i grafiken. |
| F-014 | 2026-11-17 | Vättigt på Cloudflare: spelet och rummen från samma Worker, publiceras från main. Kontrollerat av publiceringsflödet och av användaren (multiplayer fungerar). GitHub Pages avstängt. |
| F-015 | 2026-11-17 | Spel över nätet: rum, länk, QR-kod och rumskod, lobby med lag, samma match hos alla via inmatningslogg, omladdning och värdbyte, integritetstext. Provat mellan två emulerade telefoner mot lokal rumsserver; inte på Cloudflare eller riktiga telefoner. |
| F-016 | 2026-11-17 | Hoppknappen flyttad till höger sida, så att man styr med vänster hand och hoppar med höger. Vapenknapparna blev kompakta ikoner; valt vapen står i bilden. |
| F-013 | 2026-11-17 | Första spelbara versionen: match på samma skärm för mobil, Midsommarängen, tre vapen, sprängbar terräng, vind, turtid, vårflod, musik och ljud. Provad i telefonsimulering, inte på riktig telefon. |
| D-009 | 2026-11-17 | Grundreglerna med siffror (docs/RULES.md). |
| D-011 | 2026-11-17 | Hur Vättigt använder network-kit: riktningen godkänd (alla räknar samma fysik, värdstyrda rum). docs/NETWORK.md. |
| D-002 | 2026-11-13 | Mockup av spelscen: Midsommarängen med fyra stämningar och sprängbar terräng (docs/mockup/index.html). |
