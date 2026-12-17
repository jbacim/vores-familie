# Vores familie

Karla og Bjørns stamtræ, med Frederikkes slægt (Gregersen, Vestbo, Østergaard og Poulsen) og Jeppes slægt (Badstue, Poulsen og Hummelshøj). Siden blev lavet som julegave i 2026.

**Se siden:** https://jbacim.github.io/vores-familie/

Den er bygget til telefonen og kan åbnes med QR-koden `vores-familie-qr.png`.

## Indhold

| Fil | Hvad |
|---|---|
| `index.html` | Hele hjemmesiden i én fil: data, design og kode. Ingen build-trin og ingen afhængigheder ud over Google Fonts. |
| `SLAEGTSDATA.md` | Al viden om slægten, se nedenfor. |
| `vores-familie-qr.png` | QR-kode, der peger på siden. |

`SLAEGTSDATA.md` er udgangspunktet, hvis I vil forske videre. Den indeholder:
- alle personer i tabeller med kilder
- hvordan data er bygget op
- konflikter og usikkerheder
- søgeteknikker på Danish Family Search
- præcis hvor hver linje går i stå

## Hvad siden viser

- **Forsiden:** en lille vifte og nøgletal: antal personer og generationer.
- **Os fire:** familien i dag, med bedsteforældre, morbrødre og farbror.
- **Anetavlen:** en vifte, der vokser, når man trykker. Man starter med Frederikke og Jeppe, og hvert tryk viser personens forældre. Man kan zoome og folde hele viften ud. Frederikkes slægt er rød til venstre, Jeppes er grøn til højre.
- **Historierne:** korte fortællinger fra begge sider, fx om fyrskibsmanden fra Løkken, »Sheriffen fra Romalt« og navnet Badstue fra 1610.
- **Tidslinjen:** fra i dag og 400 år tilbage.
- **Alle anerne:** generation for generation, med søgning og filter for hver side.
- **Fortsættes …:** de næste spor at følge.

## Ret eller tilføj en person

Data ligger i `<script>`-blokken i `index.html`. Nummereringen er en anetavle (ahnentafel):

- Karla og Bjørn = **1**, Jeppe = **2**, Frederikke = **3**
- En person med nummer *n* har far **2n** og mor **2n + 1**
- Eksempler: Bjarne = 6, Agnes = 7, Jørgen = 12, Else = 13, Verner = 14, Grete = 15

Frederikkes side står direkte i listen `D`:

```js
[nr, "Navn", "født–død", "Noter og kilde", "brindt-id (valgfri)"],
```

Jeppes linje står i `DJ` med Jeppe = 1 og omregnes automatisk. Klitmøller-anerne, der optræder flere gange, står i `P` og `M`. `SLAEGTSDATA.md` forklarer detaljerne.

Tal og viften opdateres automatisk ud fra data.

**Undgå fejl:**
- Brug »…« i stedet for `"` inde i tekster, ellers går JavaScript i stykker.
- Åbn siden i en browser og tjek konsollen for fejl, før du committer.

## Hosting

Siden kører på GitHub Pages: **Settings → Pages → Deploy from a branch**, med `main` og mappen `/ (root)`. Ændringer er live et minut eller to efter et commit.

## Privatliv

Siden er offentlig for alle med linket, men er sat til `noindex`, så den ikke vises i søgemaskiner. Levende personer står kun med navn, uden fødselsdatoer eller adresser. Hold det sådan, hvis der tilføjes mere.

## Kilder

- Kirkebøger og folketællinger via [Danish Family Search](https://www.danishfamilysearch.dk) og Rigsarkivet.
- Dansk Biografisk Leksikon og Kraks Blå Bog.
- [badstue.me](https://badstue.me) og bogen »Slægten Badstue« (Viborg Slægtshistorie, 2002).
- Erik Brindts slægtsside, [brindt.dk](https://brindt.dk).
- Gravsten på dk-gravsten og sepper.dk, mindeord i Randers Amtsavis.
- Familiens egne erindringer.

Oplysninger før ca. 1890 bør altid tjekkes mod kirkebøgerne. »Sandsynlig« og »muligvis« i noterne betyder, at sammenhængen kun bygger på folketællinger.
