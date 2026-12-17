# Vores familie – slægtsdata og arbejdsnoter

Karla Vestbo Badstue og Bjørn Vestbo Badstues stamtræ. Siden blev lavet som julegave til Frederikke i december 2026. Filen samler alt, vi fandt, så arbejdet kan fortsættes en anden gang.

- **Hjemmesiden:** `index.html` er én selvstændig fil uden build-trin. Den bruger kun Google Fonts udefra.
- **Tal:** 232 unikke personer, 12 generationer og ældste fødselsår ca. 1630 (status 17.12.2026). Tallene beregnes automatisk af siden.
- **Privatliv:** Siden er sat til `noindex`, så søgemaskiner ikke viser den. Den indeholder navne på levende personer, også børn, så overvej før den deles bredt.

## Familien i dag

- **Os fire:** Jeppe Badstue og Frederikke Vestbo Gregersen. Børn: Karla Vestbo Badstue (7 år i dec. 2026) og Bjørn Vestbo Badstue (1 år).
- **Jeppes forældre:** Per Badstue og Tove Irene Badstue, født Poulsen.
  - Farfar Arne Badstue og farmor Grethe Lilian. Thisted/Sennels, begravet i Thisted.
  - Morfar Herluf August Poulsen (f. 28.8.1927, død 2026) havde busser i Hurup. Mormor Elna Kirstine, født Mikkelsen Hummelshøj (2.6.1933–feb. 2021), begravet i Hurup.
- **Frederikkes forældre:** Bjarne Gregersen og Agnes Vestbo.
  - Farfar Jørgen Gregersen (16.9.1938–4.3.2010) og farmor Else, født Poulsen (1.6.1936–2020). Randers/Romalt.
  - Morfar Verner Østergaard (f. 2.6.1932) og mormor Grete Vestbo Østergaard (10.8.1932–2013). Sinding, Silkeborg Kommune.
  - Frederikkes moster Hanne er datter af Grete og Verner.
- **Frederikkes brødre:** Kristian Gregersen og Jonatan Gregersen. Jonatan har sønnen Konrad med Liat David.
- **Jeppes bror:** Mikkel Badstue, gift med Pernille Mølgaard Pedersen. Døtrene Stella (7) og Nora (5).

## Sådan er data bygget op (i `index.html`)

Data ligger i `<script>`-blokken og bruger **ahnentafel-nummerering**: en person med nr. *n* har far *2n* og mor *2n+1*.

- **`DJ`:** Jeppes linje, nummereret med Jeppe = 1. Den omregnes til børnenes nummerering med `K(n)`, så Jeppe bliver 2. Formlen er `K=n=>(1<<(gen(n)+1))|(n-(1<<gen(n)))`.
- **`P` og `M`:** Personer, der optræder flere steder på grund af anesammenfald blandt Klitmøller-skipperne. `P` er et opslag på initialer → `[navn, år, note, brindt-id]`. `M` er en streng med par af "nummer+initialer" i Jeppe-nummerering.
- **`D`:** Den endelige liste i **børnenes nummerering**: Karla og Bjørn = 1, Jeppe = 2, Frederikke = 3. Frederikkes side skrives direkte her.
  - Eksempler: Bjarne = 6, Agnes = 7, Jørgen = 12, Else = 13, Verner = 14, Grete = 15.
  - Format: `[nr, "Navn", "år–år", "Noter", "brindt-id (valgfri)"]`.
- **Side:** Jeppes side har nummerets næsthøjeste bit = 0, Frederikkes = 1. Viften viser Jeppes side til venstre (grøn) og Frederikkes til højre (rød).
- **Fejltjek:** Brug aldrig ukodede `"` inde i en JS-streng; brug »…«. Test med jsdom eller en browser for JS-fejl, før der publiceres.

**Ny person:** Find nummeret ved at gange barnets nummer med 2 for faren og lægge 1 til for moren. Tilføj så en linje i `D`.

## Kilder

- **Danish Family Search (danishfamilysearch.dk):**
  - Folketællinger 1787–1940 (sider `/cid…`).
  - Kirkebogstransskriptioner (`/kbid…`) og kirkebogsopslag med links til Rigsarkivets scanninger (api.rigsarkivet.dk/ao/v1/images/…).
  - Gratis konto. Kirkebøger under 50 år og folketællinger efter 1940 er ikke søgbare.
- **Rigsarkivet / Arkivalieronline:** Scanninger af kirkebøger og dødsattester. Dødsattesterne ligger under "Ringkøbing købstad".
- **badstue.me:** Jørgen Badstues slægtsside om Badstue-linjen.
- **Bogen »Slægten Badstue« (Viborg Slægtshistorie 2002):** Følger en søskendelinje fra Lars Christensen Badstue (f. 1738), halvbror til vores Niels (f. 1766).
- **Erik Brindts slægtsside (brindt.dk/erik_brindt/<id>.htm):** Klitmøller-skipperne. Id'erne står i tabellerne nedenfor.
- **Opslagsværker:** Dansk Biografisk Leksikon (Emanuel Vestbo) og Kraks Blå Bog.
- **Gravsten:** dk-gravsten (Kristrup Kirkegård) og sepper.dk (Sinding Kirkegård). Familien har også et foto af Johannes Mikkelsen Hummelshøjs gravsten.
- **Aviser:** Randers Amtsavis' mindeord over Jørgen Gregersen (10.3.2010) og Else Gregersen (8.10.2020).
- **Lokalhistorie:** Sydthy Årbog 2018 om Hummelshøj-navnet og engesvangbo.dk om Anton Jensen.
- **Familien selv:** Jeppe, Bjarne og Hanne.

## Søgeteknik på Danish Family Search (virker pr. dec. 2026)

- **Søgning med JavaScript fra søgesiden:**
  ```js
  const P='ctl00_ContentPlaceHolder1_searchfields2_';
  $find(P+'txt_firstname').set_value('Magnus'); $find(P+'txt_lastname').set_value('Gregersen');
  $find(P+'txt_bornyearfrom').set_value('1902'); $find(P+'txt_bornyearto').set_value('1902');
  $find('ctl00_ContentPlaceHolder1_btn_search').click();
  ```
  Felter: `txt_bornplacename`, `txt_sourceyearfrom` og `txt_sourceyearto`.
- **Flere resultater pr. side:** `$find('ctl00_ContentPlaceHolder1_newsearchgrid_griddata').get_masterTableView().set_pageSize(300)`. Der vises højst 250 resultater.
- **Delte søgninger:** Søgeresultaterne gemmes på serveren pr. konto. Parallelle søgninger på samme konto overskriver hinanden og kan give HTTP 500.
- **Kirkebogsopslag:** Klik på scanningen for fuld opløsning. Gotisk håndskrift skal læses manuelt.
- **Andre sider:** Rigsarkivets DDD-søgning hang i vores forsøg. MyHeritage kræver betaling for kilder.

## Konflikter og usikkerheder

- **Christen Pedersen Badstue:** badstue.me giver fødsel 4.12.1702 i Øsløs med faren Peder Jensen i Rolighed. Bogen »Slægten Badstue« siger ca. 1704 og »ukendt herkomst«. Hans død 9.12.1793 i en alder af 89 er sikker.
- **Marie Hansens mor:** Kaldes Christoffersen og Kristoffersen.
- **Maren Kirstine (mor til Anna Rasmine):** Kaldes Rasmussen i dåben 1870, men Pedersen/Møller senere.
- **Oscar Poulsens fødselsdato:** Familien har 7.12.1908, men kirkebogen og FT 1930 siger 9.12.1908. Stavemåden svinger mellem Oscar og Oskar og mellem Ejnar og Ejner.
- **Jensine Vestbos pigenavn:** Både Lund (faren hed Thomas Christian Lund) og Thomsen, et patronym. Begge er rigtige.
- **Grete:** Døbt Grete Lund Vestbo, men brugte ikke navnet Lund.
- **Ørum:** FT 1911 skriver Ørum i Fjends herred, men kirkebogen viser Ørum i Sønderlyng herred ved Tjele.
- **Verner Østergaard:** Bandholm-Verner (f. 2.6.1932, søn af Niels Christian Østergaard og Ingeborg Mortensen) matcher på dato. Familien har ikke bekræftet, at det er ham fra Sinding.
- **"Sandsynlige" forældre:** Personer med "Sandsynlig" i noten bygger kun på folketællinger, ikke på kirkebøger.
- **Brindt.dk:** Data før ca. 1891 stammer fra Erik Brindt og bør tjekkes mod kirkebøgerne.
- **Østergaard'erne i Sinding:** Hans, Axel, Karen, Jens og Maren på Sinding Kirkegård er formentlig ikke i familie med Verner.

## Åbne spor – hvor hver linje går i stå (efter dybdesøgningen 17.12.2026)

**Bemærk:** Danish Family Search har en daglig grænse på 20 visninger af folketællingslister pr. konto. Når flere agenter søger samtidig på samme konto, giver det HTTP 500-fejl og blandede søgeresultater. Kør højst 1–2 ad gangen, og brug kirkebøgerne direkte.

**Gregersen (Frederikkes farfars far):**
- **Petrea Frandsine Sørensen (f. 5.9.1902):** Forældre ukendte. Hun og Magnus blev ikke gift i Randers Sct. Peder (1925–38), Kristrup (1935–38) eller Årslev (1930–38). Tjek Sct. Morten, Hornbæk og Kristrup 1925–34. Spor: gudmoderen ved Jørgens dåb 1938, fru Karl Jensen født Sørensen, Randers Sct. Peder.
- **Gregers Hammer og Gjertrud Christensdatter:** Deres vielse er ikke i Mariager 1857 (FT 1901 siger 1857) – læs 1855–56. Gjertruds forældre: Mariager-bogen 1833–46.
- **Mette Marie Gregersdatter (ca. 1800):** Faren Gregers døde før 1822, og moren blev gift med bager N. Pedersen i Mariager. Find hendes begravelse ca. 1826–34.
- **Hammer-gården i Alstrup:** Søren Jensen Hammer (ca. 1753) – FT 1787 og Mariager-bogen 1760–94.
- **Jens Pedersen Kok og Karen Marie Pedersdatter (Romalt):** Kristrup-bøgerne før 1831 er ikke transskriberede.
- **Anders Nielsen Bak og Kirsten Sørensdatter (Rostrup):** Ikke gift i Rostrup 1824–30. Fødesteder i FT 1845/1850.

**Poulsen/Hansen (Frederikkes farmors linje):**
- **Hans Peder Hansen og Anna Hansine Christoffersen (Aarup 1909):** Vielsen er ikke i Skydebjerg, Asperup (1907–08) eller Nørre Åby (1906–08). Anna Hansine er måske født 16.2.1885 i Marstal. Tjek Maries konfirmation 1923 og FT 1911/1916.
- **Rasmus Nielsen og Kirsten Pedersdatter (Funder):** Rasmus' begravelse 1834–40 og Kirstens dåb ca. 1780 i Kragelund.
- **Michel Michelsen og Maren Laursdatter (Kragelund):** Hans begravelse 1835–40, vielsen ca. 1830 og Marens dåb ca. 1796 i Balle.
- **Niels Peter Andersen og Ane Marie Christensdatter (Grødde Mark):** Vielsen ca. 1845–63 i Ikast eller Rind.
- **Jacob Jørgensen:** Ikke i Rindum 1835–40 – måske Rind. Ane Sørensdatters dåb ca. 1843–44 i Ikast.

**Østergaard/Mortensen (Frederikkes morfars linje):**
- **Niels Christensen Vestergaard:** Død 1870–1901 (Ørum). Hans forældre Christen Christensen Vestergaard (Vorning, ca. 1784) og Dorthe Nielsdatter – vielse ca. 1823 i Vorning eller nabosogn.
- **Jens Jensen Smed og Ane Thomasdatter (Rejstrup, Sønderbæk):** Vielse ca. 1836 og deres dåb.
- **Christen Kjeldsen og Ane Jensdatter (Kølsen, Vorde):** Vielse ca. 1830–33 (Vorde 1813–37).
- **Marie Kjellerup:** Født ca. 1846 i Overlund ved Viborg – forældre ukendte.
- **Sundby på Falster:** Morten Larsen og Anne Rasmusdatter; Niels Rasmussen og Bodil Rasmusdatter (Stadager 1814–39). Ole Christian Pedersen og Maren Kirstine – vielse i Nørre Kirkeby ca. 1860–69.

**Vestbo/Jensen (Frederikkes mormors linje):**
- **J.J.J. Jensen og Jensine Lund:** Vielse 1877–79 ikke fundet i Furreby, Sæby eller Frederikshavn. Prøv Hørby og Skagen, eller en borgerlig eller metodistisk vielse. Navnet Vestbo blev taget mellem 1890 og 1908.
- **Jens Severin Jensen og Mette Marie Johansen:** Vielse ca. 1852 – ikke i Furreby 1849–53. Hendes forældre (Frederikshavn 1818–21 ikke transskriberet).
- **Søren Nielsen og Johanne Jensdatter (Lyngby, Børglum herred):** Lyngby-bøgerne starter 1814.
- **Peder Jensen Lund og Maren Kirstine Christensdatter (Sæby):** Vielse ca. 1826.
- **Søren Jensen (smeden):** FT 1901 siger 24.1.1852 Fajstrup, men dåben er ikke i Lading. Christen Sørensen og Ane Cathrine Nielsdatter er derfor usikre som Johanne Kathrines forældre.
- **Laurids Andersen:** Muligvis søn af Anders Nielsen og Mette Marie Laustdatter i Hingeballe, Hinge sogn (Laust f. 27.3.1821). Tjek konfirmation og vielse.
- **Ane Kristensen (f. 1864 Ikast):** Mor Inger Hansdatter fra Bording sogn; faren er svær at læse.

**Jeppes side (ikke gennemsøgt på samme måde):** Michel Jensen Hummelshøjs forældre, Gundgaard-familien i Hassing, Frederiksen/Olesen, farveren fra Morup Mølle, Badstue-stamfaren og gravstenen for Arne og Grethe i Thisted.

## Nye fund, dybdesøgning 17.12.2026

- **Østergaard-navnet** kommer sandsynligvis fra gården efter Niels Lausen Østergaard i Ørum. Niels Christensen Vestergaard giftede sig med hans enke i 1861. Både Christen Østergaard (Nielsen) og svigerfaren Niels Christian Kjeldsen (Christensen) tog nyt efternavn i 1905.
- **Kok-navnet:** Peder Jensen Kok og datteren Kirstine fik kongelig bevilling på navnet i 1905.
- **Fiskerlinjen fra Løkken** går til Søren Nielsen (ca. 1755) i Lyngby sogn.
- **Ældste generationer på Frederikkes side:** ca. 1753–1763 (Hammer i Alstrup og Lyngby).

## Nye fund 17.12.2026 (Frederikkes side)

- **Marie Hansen** blev født i Aarup på Fyn og gift med Oscar dér 10.9.1933. Hobro-kirkebogens »Rarup« er Aarup. I 1930 var hun husassistent hos lægen i Mariager.
- **Petrea** hed Petrea Frandsine Sørensen (Jørgens dåb 1938).
- **Østergaard-navnet** blev taget 28.11.1905 ved navnebevis. Christen blev døbt Christen Nielsen i Ørum, Sønderlyng herred (ikke Ørum i Fjends, som FT 1911 siger).
- **Kirstine Pedersen** fik i 1905 lov at bruge navnet Kirstine Pedersen Kok.

## Alle personer

Nummereringen er børnenes: 1 = Karla og Bjørn. Side: J = Jeppes, F = Frederikkes. Samme person kan stå på flere numre på grund af anesammenfald.

### Børnene (generation 0, 1 af 1 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 1 |  | Karla og Bjørn | Karla og Bjørn |  | Karla Vestbo Badstue og Bjørn Vestbo Badstue. |  |

### Forældre (generation 1, 2 af 2 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 2 | J | Far | Jeppe Badstue |  | Far. |  |
| 3 | F | Mor | Frederikke Vestbo Gregersen |  | Mor. |  |

### Bedsteforældre (generation 2, 4 af 4 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 4 | J | Farfar | Per Badstue |  |  |  |
| 5 | J | Farmor | Tove Irene Badstue, f. Poulsen |  |  |  |
| 6 | F | Morfar | Bjarne Gregersen |  | Frederikkes far. |  |
| 7 | F | Mormor | Agnes Vestbo |  | Frederikkes mor. |  |

### Oldeforældre (generation 3, 8 af 8 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 8 | J | Farfars far | Arne Badstue | 1931–2010 | Bankfuldmægtig. Født 30.7.1931 i Tingstrup, Thisted Landsogn. Døbt i Thisted Kirke. Bisat fra Sennels Kirke, Thisted Vestre Kirkegård. | 2822 |
| 9 | J | Farfars mor | Grethe Lilian Badstue, f. Nielsen | 1934–2008 | Født 25.5.1934 i Tingstrup. Gift med Arne 10.8.1957 i Tilsted Kirke. Død i Sennels. Står i folketællingen 1940 med søskende, bl.a. Konny Nielsen (MyHeritage). | 2822 |
| 10 | J | Farmors far | Herluf August Poulsen | 1927–2026 | Født 28.8.1927 i Stagstrup sogn. Vognmand: ruten Hurup–Thisted og turistbusser, ca. 1955–1996 (busarkivet.dk). Begravet i Hurup. Folketælling 1930: hos forældrene i Stagstrup med søskende Karen Rita, Niels Kristian, Anders Hausgaard og Frida. |  |
| 11 | J | Farmors mor | Elna Kirstine Poulsen, f. Mikkelsen Hummelshøj | 1933–2021 | Født 2.6.1933 i Stagstrup og døbt 25.6.1933 (kirkebogen siger 1933, ikke 1931). Gift med Herluf 27.6.1953 i Stagstrup. Død i februar 2021, begravet i Hurup. |  |
| 12 | F | Morfars far | Jørgen Gregersen | 1938–2010 | Født 16.9.1938, død 4.3.2010 (gravsten på Kristrup Kirkegård). Født og opvokset i Romalt ved Randers som den mellemste af tre brødre. Gik i skole i Kristrup. Gift med Else 1958. Død i marts 2010, 71 år, i Randers (mindeord i Randers Amtsavis 10.3.2010). |  |
| 13 | F | Morfars mor | Else Gregersen, f. Poulsen | 1936–2020 | Født 1.6.1936 på Hobro Amtssygehus som Else Paulsen/Poulsen (Hobro kirkebog). Voksede op i Mariager, hvor forældrene havde et mælkeudsalg; familien flyttede efter krigen til en gård i Gjern, siden Dronningborg og Tjærby Nordgård. Randers Realskole og handelsskole, bogholder på Vorup Tømmerhandel i 14 år og senere ansat på Askeladen i Århus. Gift med Jørgen 1958; de byggede hus på Vorup Kirkevej i 1963. Død i oktober 2020, 84 år, bisat fra Kristrup Kapel. Hun nåede at møde oldebarnet Karla (mindeord af sønnen Bjarne, Randers Amtsavis 8.10.2020). |  |
| 14 | F | Mormors far | Verner Østergaard | 1932– | Født 2.6.1932 og døbt 10.7.1932 i Bandholm på Lolland (samme navn og fødselsdato i Bandholm kirkebog; at det er ham, er meget sandsynligt, men ikke bekræftet af familien). Frederikkes morfar. Boede senere i Sinding ved Silkeborg, begravet i Sinding. |  |
| 15 | F | Mormors mor | Grete Vestbo Østergaard | 1932–2013 | Født 10.8.1932 i Egvad sogn ved Tarm. Død 2013, 80 år. Frederikkes mormor. Fra Sinding ved Silkeborg, begravet i Sinding. Døbt Grete Lund Vestbo, men brugte ikke navnet Lund, og det står heller ikke på gravstenen. Geni bekræfter, at hun er mor til Agnes Vestbo Gregersen, og at hun havde mindst otte søskende, bl.a. Gerda Lund Vestbo (1928–2007). |  |

### Tipoldeforældre (generation 4, 16 af 16 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 16 | J | Farfars farfar | Johannes Pedersen Badstue | 1891–1971 | Gartner. Født 30.6.1891 i Hov, Sennels sogn. Boede i 1930 på Australiasminde i Tingstrup og i 1950 på Dragsbækvej 6 i Thisted. I Kraks Vejviser 1923 drev han Gartneriudsalget Danmark sammen med Anker Pedersen Badstue, måske en bror. | 2819 |
| 17 | J | Farfars farmor | Hansine Hansen | 1897– | Født 4.3.1897 i Kronens Hede, Vang sogn. Gift med Johannes 19.10.1922 i Thisted Kirke. | 2819 |
| 18 | J | Farfars morfar | Jens Sloth Nielsen | 1911– | Født 14.10.1911. Tekstilarbejder i Tingstrup (1934) og Thisted (1957). Gift med Helga 2.1.1934 i Thisted Kirke (Grethes dåb og vielse, brindt.dk). |  |
| 19 | J | Farfars mormor | Helga Nielsen, f. Poulsen | 1909– | Født 6.12.1909. |  |
| 20 | J | Farmors farfar | Christen Henning Poulsen | 1892– | Født 12.8.1892 i Stagstrup. Voksede op i Søndre Skjoldborg. Landmand i Stagstrup (folketælling 1930). |  |
| 21 | J | Farmors farmor | Astrid Marie Poulsen | 1899– | Husmor i Stagstrup (folketælling 1930). |  |
| 22 | J | Farmors morfar | Emil Mikkelsen Hummelshøj | 1897– | Født 13.10.1897 i Elsted, Snedsted sogn. Håndværker (bødker?) i Stagstrup. Navnet Hummelshøj kommer fra en fredet gravhøj og et hus, »Hummelshøjhuset«, på Skyumvej mellem Vildsund og Skyum, hvor beboeren i 1700-tallet fik tilnavnet Hummelshøj (Sydthy Årbog 2018). Gift med Jenny 12.10.1930 i Hørdum (Elnas dåb, Stagstrup kirkebog 1933). |  |
| 23 | J | Farmors mormor | Jenny Jørgine Hummelshøj, f. Frederiksen | 1911– | Født 18.3.1911. |  |
| 24 | F | Morfars farfar | Anders Magnus Gregersen | 1902–1986 | Født 18.3.1902 på Aarslev Præstegaard, Årslev sogn ved Randers, hvor faren var forpagter (dåb læst i kirkebogen). Boelsmand i Øster Romalt, hvor han drev et mindre landbrug, og i en årrække sognefoged, kendt som »Sheriffen fra Romalt« (Jørgens dåb 1938 og mindeord 2010, familien). Død 16.9.1986, begravet på Kristrup Kirkegård (dk-gravsten). |  |
| 25 | F | Morfars farmor | Petrea Gregersen, f. Sørensen | 1902–1974 | Født 5.9.1902 som Petrea Frandsine Sørensen (mellemnavnet er svært at læse i Jørgens dåb 1938). Død 5.11.1974, begravet med Magnus på Kristrup Kirkegård. Hendes forældre og fødested er endnu ukendte. Gudmor ved Jørgens dåb var en fru Jensen, født Sørensen, fra Randers – måske Petreas søster. |  |
| 26 | F | Morfars morfar | Oscar Ejnar Poulsen | 1908– | Født 9.12.1908 på Højris Mark i Ikast sogn, døbt 3.1.1909 i Ikast Kirke (kirkebogen; folketællingen 1930 har samme dato). Familien flyttede til Mariager, og i 1930 var han karl på Mariagergaarden, mens forældrene havde gården Louiselund på Mariager Mark. Mælkehandler i Mariager (Elses dåb 1936), senere landmand i Gjern og på Tjærby Nordgård. Præsten stavede navnet »Oskar Ejnar Paulsen«. |  |
| 27 | F | Morfars mormor | Marie Poulsen, f. Hansen | 1909– | Født 18.1.1909 i Aarup på Fyn (Skydebjerg sogn), datter af smedekarl Hans Peder Hansen (dåb læst i kirkebogen). I 1930 husassistent hos lægen Gudmund Effersøe på Havnevej i Mariager – samme by, hvor Oscar var karl. Gift med Oscar 10.9.1933 i Aarup Kirke. |  |
| 28 | F | Mormors farfar | Niels Christian Østergaard | 1895– | Født 13.3.1895 i Ørum By, Ørum sogn ved Tjele nær Viborg (Sønderlyng herred), døbt 31.3.1895 som Niels Christian Nielsen – i kirkebogen er Nielsen streget over og Østergaard skrevet i stedet (dåb læst i kirkebogen). Voksede op på Hørup i Vester Bjerregrav. Flyttede i 1917 til Sydsjælland som karl og siden til Falster, hvor han var fodermester. Gift 26.5.1925 i Stadager Kirke. Statshusmand ved Bandholm på Lolland (1930), med børnene Anna Marie, Niels Knud, Inge Margrethe og Kjeld, før Verner kom til i 1932. |  |
| 29 | F | Mormors farmor | Ingeborg Nielsine Østergaard, f. Mortensen | 1900– | Født 26.12.1900 i Sundby, Stadager sogn på Falster, datter af tømrermester Laurits Frederik Mortensen (dåb læst i kirkebogen). |  |
| 30 | F | Mormors morfar | Julius Emanuel Johannes Lund Vestbo | 1896– | Født 17.8.1896 i Frederikshavn, død 10.5.1966 i Tarm, begravet ved Egvad Kirke. Familien hed oprindelig Jensen. Voksede op i København og forlod sin læreplads som 16-årig for at blive landarbejder i Jylland. Husmand i Foersum, Egvad sogn ved Tarm (folketælling 1940), senere Brosbøl pr. Tarm. Sognerådsmedlem, amtsrådsmedlem og fra 1954 formand for De samvirkende jydske Husmandsforeninger og medlem af hovedbestyrelsen for De samvirkende danske Husmandsforeninger. Har en artikel i Dansk Biografisk Leksikon. En mindesten står ved Brosbølgård. |  |
| 31 | F | Mormors mormor | Agnes Johanne Vestbo, f. Jensen | 1909–1981 | Født 17.9.1909 i Bording, død 11.9.1981 i Lyne. Gift med Emanuel 5.5.1927. Mor til Gerda, Verner, Grete, Johannes, Helga og Else (folketælling 1940). |  |

### Tiptipoldeforældre (generation 5, 28 af 32 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 32 | J | Farfars farfars far | Niels Christian Pedersen | 1861–1933 | Født 12.3.1861 i Østerild, død 23.6.1933 på Australiasminde i Tingstrup. Gartner, senere gårdejer og handelsgartner. Købte Australiasminde i 1899. Hans børn fik alle navnet Badstue: Ingeborg, Peter, Johannes, Dagmar, Aksel, Anker, Gudrun og Harald (folketællinger 1890–1906). Boede i 1930 som enkemand hos sønnen Johannes. |  |
| 33 | J | Farfars farfars mor | Ane Marie Pedersen, f. Petterson | 1860–1926 | Født 28.7.1860 i Østerild, datter af svenskfødte Johannes Petterson. Død 12.2.1926 på Australiasminde (badstue.me, folketællinger 1890–1906). |  |
| 34 | J | Farfars farmors far | Christian Hansen | 1861–1946 | Arbejdsmand. Født 25.9.1861 i Hjardal, Øster Vandet sogn. Død 29.12.1946 i Thisted som aldersrentenyder på Dragsbækvej 6. | 2799 |
| 35 | J | Farfars farmors mor | Kirstine Marie Hausgaard | 1865–1940 | Født i Klitmøller. Gift med Christian 8.6.1886 i Klitmøller Kirke. | 2792 |
| 36 | J | Farfars morfars far | Niels Christian Madsen Nielsen |  | Farver på Morup Mølle, Ørum sogn (Jens’ dåb 1911, Ørum kirkebog). |  |
| 37 | J | Farfars morfars mor | Mette Kirstine Nielsen, f. Christensen | ca. 1889– | 22 år ved sønnen Jens’ fødsel 14.10.1911 på Morup Mølle. |  |
| 38 | J | Farfars mormors far | Poul Christian Poulsen |  | Håndværker i Thisted, Vestergade 51 (erhvervet er svært at tyde i kirkebogen). Gift 1.2.1902 i Aarhus Domkirke (Helgas dåb 1910). |  |
| 39 | J | Farfars mormors mor | Mariane Petrea Dagmar Poulsen, f. Hansen | ca. 1879– | 30 år ved datteren Helgas fødsel 6.12.1909 i Thisted. |  |
| 40 | J | Farmors farfars far | Niels Christian Poulsen | 1860– | Gårdejer i Søndre Skjoldborg (folketælling 1901). |  |
| 41 | J | Farmors farfars mor | Karen Marie Poulsen, f. Christensen | 1864– | Husmor i Søndre Skjoldborg (1901). Børn: Maren, Christen Henning, Poul Kanstrup, Peder Edvardsen og Marius Christian. |  |
| 44 | J | Farmors morfars far | Jens Iversen Mikkelsen Hummelshøj | 1850–1936 | Født 14.3.1850 i Villerslev. Gårdejer i Elsted, Snedsted sogn (folketællinger 1890–1930), senere rentier. Død 1936. Gift 1880. Sønnen Johannes Mikkelsen Hummelshøj (22.1.1892–19.1.1953) og hans kone Anna (1895–1978) har en gravsten, som familien har fotograferet. |  |
| 45 | J | Farmors morfars mor | Gjertrud Kirstine Hummelshøj, f. Kristensen Gundgaard | 1859– | Født 23.1.1859 i Hassing. Mor til bl.a. Abelone, Kristen Gundgaard, Johanne, Marie Magdalene, Johannes, Frederik Severin og Emil (folketælling 1901). |  |
| 46 | J | Farmors mormors far | Hans Christian Frederiksen | 1881– | Født 31.7.1881 i Ravnstrup. Træhandler, senere landmand i Hørdum. Gift 5.4.1908 i Hørdum Kirke (Jennys dåb 1911, folketælling 1916). |  |
| 47 | J | Farmors mormors mor | Helvine Marie Frederiksen, f. Olesen | 1886– | Født 27.3.1886 i Hørdum. |  |
| 48 | F | Morfars farfars far | Jens Gregersen | 1865–1929 | Født 13.11.1865 på Alstrup Mark i Mariager landsogn, søn af husmand Gregers Sørensen Hammer (dåb læst i kirkebogen). Kusk på Aarslev Præstegaard i 1896, siden forpagter samme sted (1901, 1906) og til sidst i Romalt, hvor han døde 10.11.1929. Gift 16.4.1896 i Kristrup Kirke. Begravet på Kristrup Kirkegård. |  |
| 49 | F | Morfars farfars mor | Kirstine Gregersen, f. Pedersen | 1872–1940 | Født 28.2.1872 i Romalt, Kristrup sogn, datter af slagter, siden gårdmand Peder Jensen (dåb læst i kirkebogen). Fik i 1905 tilladelse til at bruge navnet Kirstine Pedersen Kok. Død 10.3.1940, begravet sammen med Jens på Kristrup Kirkegård. Ældste søn: Peter Gerhart (f. 1897). |  |
| 52 | F | Morfars morfars far | Anders Peter Poulsen | 1872– | Født 27.12.1872 i Funder ved Silkeborg. Daglejer, husmand, siden landmand på Højris Mark i Ikast og fra senest 1930 på Louiselund, Mariager Mark. Gift 11.3.1904 i Funder Kirke. Fire børn, blandt dem Oscar og barbermester Carl Stein Poulsen. |  |
| 53 | F | Morfars morfars mor | Marie Christine Poulsen, f. Nielsen | 1885– | Født 3.5.1885 på Grødde Mark i Ikast sogn (dåb læst i kirkebogen). |  |
| 54 | F | Morfars mormors far | Hans Peder Hansen |  | Smedekarl i Aarup på Fyn (datterens dåb 1909). |  |
| 55 | F | Morfars mormors mor | Anna Hansine Hansen, f. Christoffersen | ca. 1886– | 23 år ved datterens dåb i 1909. Måske den Anna Hansine Kristoffersen, der blev født 16.2.1885 i Marstal på Ærø som datter af matros Klaus Kristoffersen og Andrea Hermine Kromann, og som i 1906 var syerske på Byllerup Mark ved Nørre Åby (ikke bekræftet). |  |
| 56 | F | Mormors farfars far | Christen (Christian) Østergaard, født Nielsen | 1866– | Født 20.6.1866 i Ørum sogn, Sønderlyng herred, døbt Christen Nielsen. Fik 28.11.1905 navnebevis på navnet Christen Østergaard – derfra kommer slægtsnavnet. Gårdmand i Ørum (1892–1901), landmand på Hørup i Vester Bjerregrav (1911), aldersrentenyder i Sparkær, Borris sogn (1940). Gift 25.10.1892 i Rødding Kirke (dåb og vielse læst i kirkebogen). |  |
| 57 | F | Mormors farfars mor | Maren Østergaard, f. Christensen | 1872– | Født 6.1.1872 på Kokholm i Rødding sogn (Nørlyng herred), datter af gårdmand Niels Christensen og Marie Kjellerup. Levede endnu i 1940 i Sparkær. |  |
| 58 | F | Mormors farmors far | Laurits Frederik Mortensen | 1864– | Født 13.7.1864 i Stadager sogn. Tømrermester i Sundby på Falster, gift 15.12.1893 i Stadager. Enkemand i 1925. |  |
| 59 | F | Mormors farmors mor | Anna Rasmine Mortensen, f. Pedersen | 1870–ca. 1920 | Født 6.4.1870 i Nørre Kirkeby sogn på Falster, datter af parcellist Ole Christian Pedersen (dåb læst i kirkebogen). Seks børn. Død mellem 1911 og 1925. |  |
| 60 | F | Mormors morfars far | Jens Johan Julius (Jensen) Vestbo | 1853–1908 | Født 6.10.1853 i Løkken, Furreby sogn. Sømand i Løkken, i 1890 styrmand på fyrskibet »Skagens Rev« ved Frederikshavn, siden fyrskibsfører. Familien hed Jensen i 1890 og Vestbo senest 1908; sønnen Siegmund blev født 1894 på Nyholmstrand i Flade sogn. Død 19.11.1908 på Københavns Amts Sygehus, Frederiksberg, boede på Dronning Olgasvej 53, begravet på Fasan Kirkegård. Familien var metodister (Herrens Kirke – Golgatha). |  |
| 61 | F | Mormors morfars mor | Jensine Severine Petrea Vestbo, f. Lund | 1854–1928 | Født 23.10.1854 i Sæby, datter af fisker Thomas Christian Lund, og derfor skiftevis kaldt Lund og Thomsen (»Thomas' datter«). Både Kraks Blå Bog og Dansk Biografisk Leksikon har altså ret. Mindst syv børn, blandt dem Julius. Død 12.1.1928 som enke i Brosbøl, Egvad sogn, begravet 17.1.1928 på Tarm Kirkegård (dødsattest læst). |  |
| 62 | F | Mormors mormors far | Anton Jensen | 1879–1922 | Født 18.2.1879 i Bording, søn af husmand og smed Søren Jensen og Johanne Kathrine Kristensen (dåb læst i kirkebogen). Karetmager og landbruger, i 1901 husejer på Skygge i Engesvang, senere på Bodholt i Bording. Død 25.7.1922 af tuberkulose på Hestlund i Bording, 43 år. |  |
| 63 | F | Mormors mormors mor | Antoinette Klaudiane Jensen, f. Lauritsen | 1889–1943 | Født 19.5.1889 i Bording og voksede op på Ravnholdtlund og Ravnholdt. Gift med Anton som 20-årig. Blev gift igen efter hans død og hed siden Larsen. Død 29.3.1943 i Bording Kirkeby. |  |

### 3× tipoldeforældre (generation 6, 34 af 64 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 64 | J | Farfars farfars farfar | Peder Christian Nielsen | 1830–1913 | Gårdmand. Født 20.5.1830 i Østerild Sønderby, død 22.11.1913 i Østerild. Gift 1) 1851 med Inger Kirstine Larsdatter Badstue, 2) 1861 med Maren Cathrine Pedersdatter (badstue.me). |  |
| 65 | J | Farfars farfars farmor | Inger Kirstine Larsdatter Badstue | 1827–1861 | Født 29.10.1827 i Hovsør, Østerild. Død af tæring 26.3.1861, to uger efter sønnen Niels Christians fødsel. Det er gennem hende, at navnet Badstue kom ind i slægten (badstue.me). |  |
| 66 | J | Farfars farfars morfar | Johannes Petterson | 1831–1900 | Husmand og gartner, født 7.1.1831 i Sct. Olofs sogn i Sverige. Død 24.5.1900 i Tingstrup. Boede i 1890 hos datteren og svigersønnen i Østerild (badstue.me, folketælling 1890). |  |
| 67 | J | Farfars farfars mormor | Karen Marie Nielsdatter | 1831–1866 | Født 24.2.1831 på Hunstrup Hospital, tvilling. Død 25.1.1866 i Østerild (badstue.me). |  |
| 68 | J | Farfars farmors farfar | Hans Andersen |  | Husmand i Hjardal, Øster Vandet sogn (Christians dåb 1861 og konfirmation 1876, brindt.dk). |  |
| 69 | J | Farfars farmors farmor | Ane Andersdatter | ca. 1822– | Hjardal, Øster Vandet sogn. |  |
| 70 | J | Farfars farmors morfar | Peder Christian Hausgaard | 1837–1914 | Postkører, senere handelsmand. Født 16.10.1837 og død 12.6.1914 i Klitmøller. | 2788 |
| 71 | J | Farfars farmors mormor | Ane Marie Pedersdatter | 1835–1897 | Født 9.4.1835 i Vangså, Vang sogn. Død i Klitmøller. | 2786 |
| 88 | J | Farmors morfars farfar | Michel Jensen Hummelshøj | 1816– | Født i Stagstrup sogn. Levede af sin jordlod i Villerslev by (folketælling 1860). |  |
| 89 | J | Farmors morfars farmor | Maren Pedersdatter | 1820– | Født i Villerslev. Børn bl.a. Magdalene, Thomas, Jens, Maren, Maren Kirstine og Ane (folketælling 1860). |  |
| 96 | F | Morfars farfars farfar | Gregers Sørensen Hammer | 1825– | Født 24.3.1825 i Alstrup, Mariager landsogn, søn af gårdmand Søren Sørensen Hammer (dåb læst i kirkebogen). Husmand, siden vejmand på Alstrup Mark. Enkemand i 1901, boede da hos sønnen Søren Christian. |  |
| 97 | F | Morfars farfars farmor | Gjertrud Christensdatter | ca. 1832– | Født i Mariager landsogn (folketælling 1860). Mor til Jens (dåben 1865). |  |
| 98 | F | Morfars farfars morfar | Peder Jensen Kok | 1835– | Født 16.4.1835 i Romalt, Kristrup sogn, søn af gårdmand Jens Pedersen Kok (dåb læst i kirkebogen). Slagter, siden gårdmand i Romalt. Som enkemand gift med Elisabeth Dorthea i Kristrup Kirke i december 1867. Fik i 1905 kongelig bevilling på navnet Peder Jensen Kok – samme år som datteren Kirstine. |  |
| 99 | F | Morfars farfars mormor | Ane Marie Elisabeth Dorthea Andersen | 1843– | Født 7.12.1843 i Rostrup sogn, Hindsted herred, Aalborg amt, døbt 21.1.1844, datter af boelsmand Anders Nielsen Bak (dåb læst i kirkebogen). |  |
| 104 | F | Morfars morfars farfar | Poul Rasmussen | 1821–før 1901 | Født 24.3.1821 i Funder, søn af selvejergårdmand Rasmus Nielsen (dåb læst i kirkebogen). Hjulkarl i Funder 1845, hjulmand i Brande 1850 (med første kone Ane Marie Christensdatter), siden hjulmand og husmand i Funder. Død før 1901. |  |
| 105 | F | Morfars morfars farmor | Marie Magdalene Kirstine Rasmussen, f. Michelsdatter | 1835– | Født 31.3.1835 i Kragelund sogn, døbt 31.5.1835, datter af husmand Michel Michelsen (dåb læst i kirkebogen). Enke i Funder i 1901. Mindst fem børn. |  |
| 106 | F | Morfars morfars morfar | Carl Nielsen | 1864– | Født 21.2.1864 på Grødde Mark i Ikast sogn, søn af husmand Niels Peter Andersen (dåb læst i kirkebogen). Tjenestekarl på Grødde Mark, gift 23.1.1885 i Ikast Kirke. Inderste på Grødde Mark, siden landmand i Kølkær, Rind sogn (1901). |  |
| 107 | F | Morfars morfars mormor | Marie Christine Nielsen, f. Jørgensen | 1864– | Født 16.2.1864 i Ikast sogn, døbt 24.2.1864, datter af Jacob Jørgensen (dåb læst i kirkebogen). |  |
| 112 | F | Mormors farfars farfar | Niels Christensen Vestergaard | 1831– | Født 29.6.1831 i Læsten sogn (Sønderlyng herred), døbt 10.7.1831 (dåb læst i kirkebogen). Tjenestekarl i Læsten. Giftede sig i 1861 med Birthe Marie Jensen, enke efter gårdmand Niels Lausen Østergaard i Ørum, og overtog dermed Østergaard-gården – sandsynligvis derfra kommer navnet Østergaard. Som enkemand gift igen 14.10.1865 i Sønderbæk Kirke med Ane Jensdatter. Død mellem 1870 og 1901. |  |
| 113 | F | Mormors farfars farmor | Ane Jensdatter | 1838– | Født 2.10.1838 i Rejstrup, Sønderbæk sogn, døbt 11.10.1838 (dåb læst i kirkebogen). Enke i 1901, boede da hos sønnen Christen i Ørum. |  |
| 114 | F | Mormors farfars morfar | Niels Christian Kjeldsen, født Christensen | 1841– | Født 6.10.1841 i Kølsen, Vorde sogn (Nørlyng herred), søn af inderste Christen Kjeldsen (dåb læst i kirkebogen). Gårdmand på Kokholm i Rødding sogn. Tog navnet Niels Christian Kjeldsen 30.12.1905 – samme år som svigersønnen blev Østergaard. |  |
| 115 | F | Mormors farfars mormor | Marie Kjellerup | ca. 1846– | Fuldt navn Marie Sofie Christine Katrine Kjellerup, født i Overlund sogn ved Viborg (folketælling 1880). |  |
| 116 | F | Mormors farmors farfar | Niels Mortensen | 1838– | Født 24.8.1838 i Sundby, Stadager sogn på Falster, søn af gårdfæster Morten Larsen (dåb læst i kirkebogen). Tømmermand, gift april 1863 i Stadager Kirke. Husmand og tømmermand i Sundby (1870, 1890). |  |
| 117 | F | Mormors farmors farmor | Ane Kirstine Mortensen, f. Nielsen | 1835– | Født 29.9.1835 i Sundby, Stadager sogn, datter af gårdmand Niels Rasmussen (dåb læst i kirkebogen). Konfirmeret i Nørre Kirkeby 1849. |  |
| 118 | F | Mormors farmors morfar | Ole Christian Pedersen |  | Parcellist i Nørre Kirkeby på Falster (datterens dåb 1870). |  |
| 119 | F | Mormors farmors mormor | Maren Kirstine Pedersen, f. Rasmussen | 1838– | Kaldes Rasmussen i datterens dåb 1870. Sandsynligvis født 11.10.1838 i Sundby, Stadager sogn, datter af husmand Rasmus Hansen – i 1901 boede hun hos datteren i Sundby og blev over 87 år. |  |
| 120 | F | Mormors morfars farfar | Jens Severin Jensen | 1830– | Født 23.2.1830 i Løkken. Matros, i 1870 skipper i Løkken. |  |
| 121 | F | Mormors morfars farmor | Mette Marie Jensen, f. Johansen | ca. 1820– | Født i Frederikshavn. Kaldes »Hansen« i sønnens dødsregister 1908. |  |
| 122 | F | Mormors morfars morfar | Thomas Christian Lund | 1833–1897 | Født 15.7.1833 i Sæby, døbt 1.9.1833, søn af fisker Peder Jensen Lund og Maren Kirstine Christensdatter (dåb læst i kirkebogen). Fisker i Sæby (folketællinger 1834–1880). Død 1897 i Hørby, 64 år. |  |
| 123 | F | Mormors morfars mormor | Jacobine Amalie Lund, f. Christensdatter | ca. 1832– | Tjenestepige i Aalborg i 1850, siden fiskerkone i Sæby. |  |
| 124 | F | Mormors mormors farfar | Søren Jensen | ca. 1851– | Smedelærling i Lading By i 1870, siden husmand og smed i Bording. Folketællingen 1901 siger født 24.1.1852 i Fajstrup, Lading sogn, men dåben er ikke i Lading-kirkebogen – fødselsdato eller sogn kan være forkert. |  |
| 125 | F | Mormors mormors farmor | Johanne Kathrine Jensen, f. Kristensen | ca. 1845– | Født i Fajstrup, Lading sogn. |  |
| 126 | F | Mormors mormors morfar | Martinus Lauritsen | 1859–1928 | Født 11.10.1859 på Tandskov i Serup sogn, Viborg amt, døbt 11.12.1859 (dåb læst i kirkebogen). Landbruger på Ravnholdtlund og Ravnholdt i Bording, senere rentier. Død 30.3.1928 på Herning Amtssygehus. |  |
| 127 | F | Mormors mormors mormor | Ane Lauritsen, f. Kristensen | 1864– | Født 18.8.1864 i Ikast, døbt 4.9.1864. Moren hed Inger Hansdatter fra Bording sogn (dåb læst i kirkebogen). Mindst otte børn. |  |

### 4× tipoldeforældre (generation 7, 48 af 128 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 128 | J | Farfars farfars farfars far | Niels Madsen | 1784–1867 | Gårdmand i Østerild (badstue.me). |  |
| 129 | J | Farfars farfars farfars mor | Kirsten Michelsdatter | 1791–1849 | Født i Kløv, Hunstrup sogn (badstue.me). |  |
| 130 | J | Farfars farfars farmors far | Lars Christian Nielsen Badstue | 1797–1851 | Skipper, senere kroejer. Født 7.6.1797 i Øsløs. Ejede gården Aldershvile 1835–43 og var kromand på Østerild Kro fra 1842, hvor han døde 23.4.1851 (badstue.me). |  |
| 131 | J | Farfars farfars farmors mor | Kirsten Maria Marcusdatter | 1803–1853 | Døbt 6.11.1803 i Vesløs. Død 14.2.1853 i Østerild (badstue.me). |  |
| 132 | J | Farfars farfars morfars far | Petter Jønsson | 1790– | Kurvemager i Sverige (badstue.me). |  |
| 133 | J | Farfars farfars morfars mor | Anne Andersdotter | 1788–1835 | Sverige (badstue.me). |  |
| 134 | J | Farfars farfars mormors far | Niels Christian Christensen Vestergaard | 1787–1865 | (badstue.me) |  |
| 135 | J | Farfars farfars mormors mor | Karen Marie Nielsdatter | 1795–1865 | (badstue.me) |  |
| 140 | J | Farfars farmors morfars far | Peder Christensen Hausgaard | 1792–1872 | Skipper og handelsmand i Klitmøller. | 1054 |
| 141 | J | Farfars farmors morfars mor | Mette Christensdatter Draxbech | 1796–1874 | Født og død i Klitmøller. | 1059 |
| 142 | J | Farfars farmors mormors far | Peder Christian Andersen Møller | 1799–1847 | Skipper. Druknede på Limfjorden ved Vangså. | 2773 |
| 143 | J | Farfars farmors mormors mor | Bierte Erichsdatter Odde | 1798–1879 | Født og død i Klitmøller. | 2581 |
| 179 | J | Farmors morfars farmors mor | Kirsten Andersdatter | 1781– | Født i Skyum sogn. Enke, boede i 1860 hos svigersønnen Michel i Villerslev. |  |
| 192 | F | Morfars farfars farfars far | Søren Sørensen Hammer | ca. 1788– | Gårdmand i Alstrup, Mariager landsogn. Som enkemand gift 26.4.1822 i Mariager Kirke, 34 år (vielse læst i kirkebogen). Husmand i Alstrup i 1834, gift tredje gang med Ane Olesdatter. |  |
| 193 | F | Morfars farfars farfars mor | Mette Marie Gregersdatter | ca. 1800–ca. 1830 | Pige i Mariager, 22 år ved brylluppet 1822. Hendes far Gregers var død, og moren var gift igen med bager N. Pedersen i Mariager (vidne ved brylluppet). Død før 1834. |  |
| 196 | F | Morfars farfars morfars far | Jens Pedersen Kok |  | Gårdmand i Romalt, Kristrup sogn. Levede i 1867, da han var vidne ved sønnens bryllup. |  |
| 197 | F | Morfars farfars morfars mor | Karen Marie Pedersdatter |  | Romalt, Kristrup sogn. Mor til Peder (dåben 1835). |  |
| 198 | F | Morfars farfars mormors far | Anders Nielsen Bak | ca. 1806– | Boelsmand i Stenstrup, Rostrup sogn (1834). Far til Elisabeth Dorthea (dåben 1843). |  |
| 199 | F | Morfars farfars mormors mor | Kirsten Sørensdatter | ca. 1804– | Mor til Elisabeth Dorthea (dåben 1843). På gården boede i 1834 aftægtskonen Birthe Lorensdatter (f. ca. 1776), måske en af forældrene. |  |
| 208 | F | Morfars morfars farfars far | Rasmus Nielsen | –før 1840 | Selvejergårdmand i Funder By. Far til Poul (dåben 1821). |  |
| 209 | F | Morfars morfars farfars mor | Kirsten Pedersdatter | ca. 1780– | Født i Kragelund sogn. Enke og ejer af gården i Funder 1840, aftægtskone 1845. Mor til Poul (dåben 1821). |  |
| 210 | F | Morfars morfars farmors far | Michel Michelsen | –før 1840 | Husmand i Kragelund sogn. Far til Marie Magdalene Kirstine (dåben 1835). |  |
| 211 | F | Morfars morfars farmors mor | Maren Laursdatter | ca. 1796– | Født i Balle sogn. Enke i Kragelund 1840 og 1845. Mor til Marie Magdalene Kirstine (dåben 1835). |  |
| 212 | F | Morfars morfars morfars far | Niels Peter Andersen |  | Husmand og væver på Grødde Mark, Ikast sogn. Far til Carl (dåben 1864). |  |
| 213 | F | Morfars morfars morfars mor | Ane Marie Christensdatter | 1826– | Mor til Carl (dåben 1864). Ifølge folketællingen 1901 født 22.8.1826 i Rind; enke, boede hos Carl i Kølkær. |  |
| 214 | F | Morfars morfars mormors far | Jacob Jørgensen | ca. 1837– | Tjenestekarl på Vaadegaard, gift 1863 i Ikast Kirke, 26 år (vielse læst i kirkebogen). Daglejer på Fjederholdt i Rind sogn (1870), husmand på Grødde Mark (1885). |  |
| 215 | F | Morfars morfars mormors mor | Ane Sørensdatter | ca. 1844– | Født i Ikast sogn. Tjenestepige i Vaadde, gift med Jacob 1863, 19 år. |  |
| 224 | F | Mormors farfars farfars far | Christen Christensen Vestergaard | ca. 1784– | Gårdmand i Læsten, født i Vorning (folketællinger 1834–1850). Far til Niels (dåben 1831). |  |
| 225 | F | Mormors farfars farfars mor | Dorthe Nielsdatter | ca. 1792–ca. 1835 | Mor til Niels (dåben 1831). Død før 1840. |  |
| 226 | F | Mormors farfars farmors far | Jens Jensen Smed | ca. 1806– | Gårdmand i Rejstrup, Sønderbæk sogn, født i Nørbæk. Far til Ane (dåben 1838). |  |
| 227 | F | Mormors farfars farmors mor | Ane Thomasdatter | ca. 1810–1845/50 | Født i Sønderbæk. Mor til Ane (dåben 1838). |  |
| 228 | F | Mormors farfars morfars far | Christen Kjeldsen | ca. 1797– | Inderste, siden smed i Kølsen, Vorde sogn (1845). Far til Niels Christian (dåben 1841). |  |
| 229 | F | Mormors farfars morfars mor | Ane Jensdatter | ca. 1802– | Født i Vorde. Mor til Niels Christian (dåben 1841). |  |
| 232 | F | Mormors farmors farfars far | Morten Larsen |  | Gårdmand og gårdfæster i Sundby, Stadager sogn. Far til Niels Mortensen (dåben 1838). |  |
| 233 | F | Mormors farmors farfars mor | Anne Rasmusdatter |  | Mor til Niels Mortensen (dåben 1838). |  |
| 234 | F | Mormors farmors farmors far | Niels Rasmussen | ca. 1796– | Gårdmand i Sundby, Stadager sogn, sandsynligvis født i Eskilstrup. Far til Ane Kirstine (dåben 1835). Enkemand i 1855. |  |
| 235 | F | Mormors farmors farmors mor | Bodil Rasmusdatter | –før 1855 | Mor til Ane Kirstine (dåben 1835). |  |
| 238 | F | Mormors farmors mormors far | Rasmus Hansen |  | Muligvis Maren Kirstines far: husmand i Sundby, Stadager sogn. |  |
| 239 | F | Mormors farmors mormors mor | Anne Nielsdatter |  | Muligvis Maren Kirstines mor. |  |
| 240 | F | Mormors morfars farfars far | Jens Svendsen | ca. 1797–1854 | Kirkematros i Løkken, gift 17.4.1821 i Furreby Kirke, 24 år (vielse læst i kirkebogen). Siden husmand, søfarende og fisker i Løkken. Død 18.4.1854 i Furreby sogn, 54 år. |  |
| 241 | F | Mormors morfars farfars mor | Kirsten Sørensdatter Kodal | ca. 1797– | Tjenestepige i Løkken, gift med Jens Svendsen 1821, 24 år (vielse læst i kirkebogen). |  |
| 244 | F | Mormors morfars morfars far | Peter Jensen Lund | ca. 1787–før 1860 | Fisker på Strandgade i Sæby (1834, 1850). Far til Thomas Christian (dåben 1833). |  |
| 245 | F | Mormors morfars morfars mor | Maren Kirstine Christensdatter | ca. 1806– | Mor til Thomas Christian (dåben 1833). Boede i 1860 som enke hos sønnen. |  |
| 250 | F | Mormors mormors farmors far | Christen Sørensen | ca. 1808– | Usikker: inderste og daglejer i Fajstrup, Lading sogn (1845). Ikke bekræftet som Johanne Kathrines far. |  |
| 251 | F | Mormors mormors farmors mor | Ane Cathrine Nielsdatter | ca. 1812– | Usikker (se Christen Sørensen). |  |
| 252 | F | Mormors mormors morfars far | Laurids Andersen | ca. 1821– | Husmand på Tandskov i Serup sogn, født i Hinge sogn. Far til Martinus (dåben 1859). Muligvis den Laust, der blev født 27.3.1821 i Hingeballe, Hinge sogn. |  |
| 253 | F | Mormors mormors morfars mor | Mette Claudiane Pedersdatter | ca. 1823– | Født i Snejbjerg, Ringkøbing amt. Mor til Martinus (dåben 1859). |  |
| 255 | F | Mormors mormors mormors mor | Inger Hansdatter | ca. 1841– | Mor til Ane (dåben 1864). Fra Bording sogn, måske datter af Hans Peder Pedersen på Ravnholdtlund. |  |

### 5× tipoldeforældre (generation 8, 26 af 256 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 256 | J | Farfars farfars farfars farfar | Mads Christensen |  | (badstue.me) |  |
| 257 | J | Farfars farfars farfars farmor | Maren Nielsdatter |  | (badstue.me) |  |
| 258 | J | Farfars farfars farfars morfar | Michel Nielsen |  | (badstue.me) |  |
| 259 | J | Farfars farfars farfars mormor | Anne Margrethe Nielsdatter |  | (badstue.me) |  |
| 260 | J | Farfars farfars farmors farfar | Niels Christensen Badstue | 1766–1815 | Krejlerskipper og husmand. Født 11.5.1766 på Øsløs Badstue på Hannæs, død 24.5.1815 i Øsløs. Fik som 18-årig i 1784 skøde på fødehjemmet, som han i 1789 solgte til sin lillebror Peder; samme år giftede han sig med Inger Kirstine Jensdatter og købte hendes fødehjem (badstue.me; bogen Slægten Badstue, 2002). |  |
| 261 | J | Farfars farfars farmors farmor | Inger Kirstine Jensdatter | 1768–1834 | Født og død i Øsløs (badstue.me). |  |
| 262 | J | Farfars farfars farmors morfar | Marcus Nielsen | 1777–1866 | Gårdmand (badstue.me). |  |
| 263 | J | Farfars farfars farmors mormor | Kirsten Nielsdatter | 1776–1856 | (badstue.me) |  |
| 264 | J | Farfars farfars morfars farfar | Jon Svensson |  | Møller i Sverige (badstue.me). |  |
| 265 | J | Farfars farfars morfars farmor | Kiersti Espensdotter |  | Sverige (badstue.me). |  |
| 266 | J | Farfars farfars morfars morfar | Anders Svensson |  | Bonde i Sverige (badstue.me). |  |
| 267 | J | Farfars farfars morfars mormor | Bolla Klemedsdotter |  | Sverige (badstue.me). |  |
| 280 | J | Farfars farmors morfars farfar | Christen Pedersen Møller | 1768–1840 | Skipper. | 981 |
| 281 | J | Farfars farmors morfars farmor | Anne Marie Christensdatter Brandi | 1765–1850 |  | 973 |
| 282 | J | Farfars farmors morfars morfar | Christen Pedersen Drasbech | 1745–1812 | Skipper. | 1158 |
| 283 | J | Farfars farmors morfars mormor | Inger Marie Larsdatter | 1760–1812 |  | 2062 |
| 284 | J | Farfars farmors mormors farfar | Anders Nielsen Møller | 1776–1819 | Skipper. | 40 |
| 285 | J | Farfars farmors mormors farmor | Inger Christensdatter Odde | 1774–1805 |  | 1181 |
| 286 | J | Farfars farmors mormors morfar | Erich Christensen Odde | 1770–1844 | Matros, husmand og fisker. | 2580 |
| 287 | J | Farfars farmors mormors mormor | Anne Marie Christensdatter Møll | 1762–1841 |  |  |
| 384 | F | Morfars farfars farfars farfar | Søren Jensen Hammer | ca. 1753– | Selvejer-gårdmand i Alstrup, Mariager landsogn (folketælling 1801). »Søren Hammer, brudgommens fader« var vidne ved sønnens bryllup 1822. |  |
| 385 | F | Morfars farfars farfars farmor | Kirsten Sørensdatter | ca. 1761– | Sandsynlig mor: Søren Jensen Hammers kone i 1801, med sønnen Søren på 12 år. |  |
| 482 | F | Mormors morfars farfars morfar | Søren Nielsen | ca. 1755– | Sandsynlig far: gårdmand i Lyngby sogn, Børglum herred, med datteren Kirsten på 4 år (folketælling 1801). |  |
| 483 | F | Mormors morfars farfars mormor | Johanne Jensdatter | ca. 1763– | Sandsynlig mor: Sørens kone i 1801, og i 1834 enke hos Jens Svendsen og Kirsten i Løkken. |  |
| 504 | F | Mormors mormors morfars farfar | Anders Nielsen |  | Muligvis Laurids' far: gårdmand i Hingeballe, Hinge sogn (dåben af en Laust 1821, ikke bekræftet). |  |
| 505 | F | Mormors mormors morfars farmor | Mette Marie Laustdatter |  | Muligvis Laurids' mor (Hingeballe, Hinge sogn). |  |

### 6× tipoldeforældre (generation 9, 22 af 512 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 520 | J | Farfars farfars farmors farfars far | Christen Pedersen Badstue | ca. 1702/04–1793 | Velhavende kåg- eller krejlerskipper, der sejlede rundt på Limfjorden og solgte sild, potter, træsko og halmreb. Kom til Øsløs Badstue ved Skårup senest 1733 og blev selvejer af stedet. Død 9.12.1793, 89 år. Han fik ni børn i to ægteskaber; den ældste søn Peder rejste via Amsterdam til Ostindien. badstue.me angiver fødsel 4.12.1702 i Øsløs, mens bogen Slægten Badstue (2002) kalder ham »af ukendt herkomst«. Stednavnet Badstue (»Badstuffuenn«) kendes fra 1610. |  |
| 521 | J | Farfars farfars farmors farfars mor | Maren Nielsdatter | ca. 1735–1817 | Christens anden hustru, gift 1763/64. Død 4.5.1817 i Øsløs, 82 år (Slægten Badstue, 2002). |  |
| 522 | J | Farfars farfars farmors farmors far | Jens Jacobsen Dybdahl | 1715–1784 | (badstue.me) |  |
| 523 | J | Farfars farfars farmors farmors mor | Marie Pedersdatter Dybdahl Haugaard | 1733–1818 | (badstue.me) |  |
| 524 | J | Farfars farfars farmors morfars far | Niels Marcussen |  | (badstue.me) |  |
| 525 | J | Farfars farfars farmors morfars mor | Kirsten Christensdatter |  | (badstue.me) |  |
| 526 | J | Farfars farfars farmors mormors far | Niels Christensen |  | Smed (badstue.me). |  |
| 527 | J | Farfars farfars farmors mormors mor | Kirsten Thomasdatter |  | (badstue.me) |  |
| 560 | J | Farfars farmors morfars farfars far | Peder Andersen Møller | 1736–1800 | Skipper og skudeejer i Klitmøller. | 982 |
| 561 | J | Farfars farmors morfars farfars mor | Dorethe Christensdatter Bach | 1736–1800 |  | 850 |
| 562 | J | Farfars farmors morfars farmors far | Christen Christensen Brandi | 1722–1803 | Skipper og skudeejer. | 75 |
| 563 | J | Farfars farmors morfars farmors mor | Karen Christensdatter Krog | 1727–1784 |  | 76 |
| 564 | J | Farfars farmors morfars morfars far | Peder Christensen Drasbech | 1695–1774 | Husmand, skipper og skudeparthaver i Klitmøller. | 883 |
| 565 | J | Farfars farmors morfars morfars mor | Mette Christensdatter Blach | 1716–1802 |  | 884 |
| 566 | J | Farfars farmors morfars mormors far | Laurits Knudsen | 1729–1769 |  | 2058 |
| 567 | J | Farfars farmors morfars mormors mor | Gertrud Christensdatter Blach | 1722–1781 |  | 888 |
| 568 | J | Farfars farmors mormors farfars far | Niels Andersen Møller | 1743–1807 | Skibstømrer. | 37 |
| 569 | J | Farfars farmors mormors farfars mor | Johanne Poulsdatter Brandi | 1751–1805 |  | 38 |
| 570 | J | Farfars farmors mormors farmors far | Christen Nielsen Odde | 1735–1797 | Sømand. | 4511 |
| 571 | J | Farfars farmors mormors farmors mor | Christenze Pedersdatter Broe | 1731–1804 |  | 4465 |
| 574 | J | Farfars farmors mormors mormors far | Christen Andersen Møll | 1720–1793 | Skipper. | 26 |
| 575 | J | Farfars farmors mormors mormors mor | Birgitte Christensdatter Krog | 1723–1763 |  | 27 |

### 7× tipoldeforældre (generation 10, 28 af 1024 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 1040 | J | Farfars farfars farmors farfars farfar | Peder Jensen i Rolighed |  | Usikker: badstue.me nævner ham som Christens far (kirkebogen 1702), men bogen Slægten Badstue har forgæves søgt Christens dåb i Øsløs. |  |
| 1041 | J | Farfars farfars farmors farfars farmor | Johanne Christensdatter | ca. 1665–1704 | Født i Tømmerby, død 3.3.1704 i Øsløs (badstue.me). |  |
| 1120 | J | Farfars farmors morfars farfars farfar | Anders Nielsen Poulsen | 1697–1775 | Skudeejer. | 84 |
| 1121 | J | Farfars farmors morfars farfars farmor | Maren Pedersdatter Møller | ca. 1703–1780 |  | 85 |
| 1122 | J | Farfars farmors morfars farfars morfar | Christen Christensen Kløvborg Bach | 1703–1752 | Fisker. | 840 |
| 1123 | J | Farfars farmors morfars farfars mormor | Bodil Christensdatter Blach | 1711–1785 |  | 841 |
| 1124 | J | Farfars farmors morfars farmors farfar | Christen Christensen Brandi | 1692–1772 | Skipper. | 77 |
| 1125 | J | Farfars farmors morfars farmors farmor | Mette Marie Pedersdatter | 1686–1756 |  | 80 |
| 1126 | J | Farfars farmors morfars farmors morfar | Christen Michelsen Krogh | ca. 1690–1742 | Skipper. | 71 |
| 1127 | J | Farfars farmors morfars farmors mormor | Ane Marie Christensdatter Dragsbech | 1693–1761 |  | 72 |
| 1128 | J | Farfars farmors morfars morfars farfar | Christen Christensen Drasbech | ca. 1661–1745 | Skudeejer i Klitmøller. | 56 |
| 1129 | J | Farfars farmors morfars morfars farmor | Birgitte Andersdatter Broe | ca. 1661–1701 |  | 57 |
| 1130 | J | Farfars farmors morfars morfars morfar | Christen Michelsen Blach | 1677–1755 | Skipper. | 47 |
| 1131 | J | Farfars farmors morfars morfars mormor | Maren Christensdatter Dragsbech | 1689–1762 |  | 48 |
| 1134 | J | Farfars farmors morfars mormors morfar | Christen Michelsen Blach | 1677–1755 | Skipper. | 47 |
| 1135 | J | Farfars farmors morfars mormors mormor | Maren Christensdatter Dragsbech | 1689–1762 |  | 48 |
| 1136 | J | Farfars farmors mormors farfars farfar | Anders Nielsen Poulsen | 1697–1775 | Skudeejer. | 84 |
| 1137 | J | Farfars farmors mormors farfars farmor | Maren Pedersdatter Møller | ca. 1703–1780 |  | 85 |
| 1138 | J | Farfars farmors mormors farfars morfar | Poul Christensen Brandi | 1721–1791 | Skipper. | 92 |
| 1139 | J | Farfars farmors mormors farfars mormor | Karen Pedersdatter Schinderup | ca. 1717–1794 |  | 93 |
| 1140 | J | Farfars farmors mormors farmors farfar | Niels Christensen Odde | 1691–1773 |  | 7685 |
| 1141 | J | Farfars farmors mormors farmors farmor | Else Christensdatter Krog | 1695–1746 |  | 7678 |
| 1142 | J | Farfars farmors mormors farmors morfar | Peder Pedersen Olesen Broe | 1692–1738 |  | 4456 |
| 1143 | J | Farfars farmors mormors farmors mormor | Anne Bollesdatter | ca. 1693–1762 |  | 4461 |
| 1148 | J | Farfars farmors mormors mormors farfar | Anders Matzen Bagge | ca. 1666–1744 | Skipper. | 66 |
| 1149 | J | Farfars farmors mormors mormors farmor | Dorethe Christensdatter Drasbech | ca. 1673–1743 |  | 67 |
| 1150 | J | Farfars farmors mormors mormors morfar | Christen Michelsen Krogh | ca. 1690–1742 | Skipper. | 71 |
| 1151 | J | Farfars farmors mormors mormors mormor | Ane Marie Christensdatter Dragsbech | 1693–1761 |  | 72 |

### 8× tipoldeforældre (generation 11, 40 af 2048 pladser)

| Nr. | Side | Relation | Navn | År | Noter | brindt.dk |
|---|---|---|---|---|---|---|
| 2082 | J | Farfars farfars farmors farfars farmors far | Christen Christensen |  | (badstue.me) |  |
| 2083 | J | Farfars farfars farmors farfars farmors mor | Maren Christensdatter |  | (badstue.me) |  |
| 2240 | J | Farfars farmors morfars farfars farfars far | Niels Pedersen Skræder | ca. 1630–1712 | Skrædder. | 86 |
| 2241 | J | Farfars farmors morfars farfars farfars mor | Kirsten Andersdatter | ca. 1650–1733 |  | 87 |
| 2244 | J | Farfars farmors morfars farfars morfars far | Christen Christensen Bach | 1654–1736 | Skipper. | 842 |
| 2245 | J | Farfars farmors morfars farfars morfars mor | Dorethe Christensdatter Kløvborg | 1664–1734 |  | 843 |
| 2248 | J | Farfars farmors morfars farmors farfars far | Christen Michelsen Brandi | 1658–1706 |  | 78 |
| 2249 | J | Farfars farmors morfars farmors farfars mor | Karen Andersdatter Broe | 1659–1741 |  | 79 |
| 2252 | J | Farfars farmors morfars farmors morfars far | Michel Christensen Blach | ca. 1648–1727 | Skipper. | 50 |
| 2253 | J | Farfars farmors morfars farmors morfars mor | Inger Christensdatter Krog | ca. 1651–1729 |  | 51 |
| 2254 | J | Farfars farmors morfars farmors mormors far | Christen Christensen Drasbech | ca. 1661–1745 | Skudeejer i Klitmøller. | 56 |
| 2255 | J | Farfars farmors morfars farmors mormors mor | Birgitte Andersdatter Broe | ca. 1661–1701 |  | 57 |
| 2256 | J | Farfars farmors morfars morfars farfars far | Christen Olufsen Dragsbech | ca. 1634–1715 | Skipper. | 58 |
| 2257 | J | Farfars farmors morfars morfars farfars mor | Else Pedersdatter | 1634–1714 |  | 59 |
| 2258 | J | Farfars farmors morfars morfars farmors far | Anders Nielsen Broe | ca. 1630–ca. 1690 | Skipper. | 60 |
| 2259 | J | Farfars farmors morfars morfars farmors mor | Gertrud Mortensdatter Kløvborg | ca. 1631–1717 |  | 61 |
| 2260 | J | Farfars farmors morfars morfars morfars far | Michel Christensen Blach | ca. 1648–1727 | Skipper. | 50 |
| 2261 | J | Farfars farmors morfars morfars morfars mor | Inger Christensdatter Krog | ca. 1651–1729 |  | 51 |
| 2262 | J | Farfars farmors morfars morfars mormors far | Christen Christensen Drasbech | ca. 1661–1745 | Skudeejer i Klitmøller. | 56 |
| 2263 | J | Farfars farmors morfars morfars mormors mor | Birgitte Andersdatter Broe | ca. 1661–1701 |  | 57 |
| 2268 | J | Farfars farmors morfars mormors morfars far | Michel Christensen Blach | ca. 1648–1727 | Skipper. | 50 |
| 2269 | J | Farfars farmors morfars mormors morfars mor | Inger Christensdatter Krog | ca. 1651–1729 |  | 51 |
| 2270 | J | Farfars farmors morfars mormors mormors far | Christen Christensen Drasbech | ca. 1661–1745 | Skudeejer i Klitmøller. | 56 |
| 2271 | J | Farfars farmors morfars mormors mormors mor | Birgitte Andersdatter Broe | ca. 1661–1701 |  | 57 |
| 2272 | J | Farfars farmors mormors farfars farfars far | Niels Pedersen Skræder | ca. 1630–1712 | Skrædder. | 86 |
| 2273 | J | Farfars farmors mormors farfars farfars mor | Kirsten Andersdatter | ca. 1650–1733 |  | 87 |
| 2276 | J | Farfars farmors mormors farfars morfars far | Christen Christensen Brandi | 1692–1772 | Skipper. | 77 |
| 2277 | J | Farfars farmors mormors farfars morfars mor | Mette Marie Pedersdatter | 1686–1756 |  | 80 |
| 2278 | J | Farfars farmors mormors farfars mormors far | Peder Nielsen Schinderup | ca. 1669–1747 |  | 94 |
| 2279 | J | Farfars farmors mormors farfars mormors mor | Johanna Jensdatter | ca. 1679–1757 |  | 95 |
| 2282 | J | Farfars farmors mormors farmors farmors far | Christen Christensen Krog | 1655–ca. 1712 | Skipper. | 1205 |
| 2283 | J | Farfars farmors mormors farmors farmors mor | Bodil Michelsdatter Blach | 1664–1705 |  | 7672 |
| 2284 | J | Farfars farmors mormors farmors morfars far | Peder Andersen Broe | 1660–1711 | Skipper. | 814 |
| 2285 | J | Farfars farmors mormors farmors morfars mor | Maren Nielsdatter Schinderup | 1661–1748 |  | 1221 |
| 2298 | J | Farfars farmors mormors mormors farmors far | Christen Olufsen Dragsbech | ca. 1634–1715 | Skipper. | 58 |
| 2299 | J | Farfars farmors mormors mormors farmors mor | Else Pedersdatter | 1634–1714 |  | 59 |
| 2300 | J | Farfars farmors mormors mormors morfars far | Michel Christensen Blach | ca. 1648–1727 | Skipper. | 50 |
| 2301 | J | Farfars farmors mormors mormors morfars mor | Inger Christensdatter Krog | ca. 1651–1729 |  | 51 |
| 2302 | J | Farfars farmors mormors mormors mormors far | Christen Christensen Drasbech | ca. 1661–1745 | Skudeejer i Klitmøller. | 56 |
| 2303 | J | Farfars farmors mormors mormors mormors mor | Birgitte Andersdatter Broe | ca. 1661–1701 |  | 57 |
