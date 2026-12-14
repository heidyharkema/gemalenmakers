# Kwakernaak ontwerpen: afspraken voor Claude

Dit is de repo van Kwakernaak (Groot-Ammers) om zelf advertentiebeelden, carrousels en teksten te maken voor de werving onder het merk Gemalenmakers.™, en voor Kwakernaak zelf. De gebruikers zijn medewerkers van Kwakernaak, geen ontwerpers of programmeurs. Leg dus alles uit in gewone Nederlandse taal, zonder vaktermen.

## Altijd eerst lezen
- `merk/merkgids.md`: wie Kwakernaak is, de twee merken, kleuren, toon, wat wel en niet mag, salarissen en wat nog niet vaststaat.
- `merk/brandbook.md` (het actuele brandbook in tekst) en `merk/designsysteem.md` (kleuren, letters, maten en onderdelen; als CSS in `merk/tokens.css`) bij elk beeld, elke presentatie en elke pagina.
- `beeldmerken/huisstijl.md` en `beeldmerken/lessen.md` bij elk beeld.
- `website/websites.md` als een tekst of beeld naar een site verwijst of iets van de site overneemt.
- De vacaturetekst in `vacatures/` bij elke uiting voor een vacature.

## Indeling
| Map | Wat |
|---|---|
| `merk/` | Merkgids, brandbook (tekst en pdf), designsysteem met `tokens.css`, het brandbook voor Claude Design en in `merk/drukwerk/` de drukklare uitingen (plaatje plus link naar het drukbestand) |
| `website/` | Wat er op gemalenmakers.nl en kwakernaak.nl staat en wat daar nog moet gebeuren, plus een kopie van de live site gemalenmakers.nl (alleen om te bekijken; de echte site staat bij Yourname) |
| `vacatures/` | De vacatureteksten, één per functie |
| `advertentieteksten/` | Goedgekeurde advertentieteksten per kanaal |
| `beeldmerken/` | Sjablonen, scripts, eigen foto's, logo's, lettertypes en goedgekeurde voorbeelden |
| `carrousels/` | De carrousels van het campagnebord (december 2026), per vacature vijf kaarten |
| `ontwerpen/` | Nieuw werk: per opdracht een eigen map `JJJJ-MM-DD-korte-naam/` |

## Zo werk je
- **Nieuw beeld of nieuwe carrousel:** gebruik `/maak-beelden`. Die vraagt eerst wat er nodig is, laat de teksten schrijven en nakijken, maakt de beelden en laat ze keuren voordat de gebruiker ze ziet.
- **Alleen een tekst:** stel eerst de vragen die nodig zijn, laat `tekstschrijver` schrijven en `tekstcontrole` nakijken voordat je oplevert.
- **Beelden** maak je altijd met `beeldmerken/maak_beelden.js` en controleer je met `beeldmerken/controleer_beelden.js`. Daarna kijkt `beeldcontrole` ernaar. Pas als die "klaar" zegt, laat je ze aan de gebruiker zien.
- **Feedback die altijd geldt** ("logo altijd rechtsboven", "nooit die foto") zet je met datum in `beeldmerken/lessen.md`.
- **Een feit verandert** (salaris, een open vraag beantwoord): werk `merk/merkgids.md` bij.
- **De huisstijl verandert:** werk `merk/brandbook.md` (tabel "Wat is veranderd"), `merk/designsysteem.md` en `merk/tokens.css` samen bij.

## Nooit
- Iets publiceren, live zetten of versturen. De gebruiker plaatst advertenties zelf.
- Foto's gebruiken die niet van Kwakernaak zijn, AI-beelden maken of een foto bewerken (alleen verkleinen mag).
- Feiten, namen, citaten of cijfers verzinnen. Wat niet in de merkgids of de vacature staat, vraag je na of markeer je.
- Wachtwoorden, sleutels of persoonsgegevens van sollicitanten in de repo zetten.
- Gedachtestreepjes gebruiken, ook niet in je eigen uitleg.

## Opslaan
Laat het resultaat eerst zien. Is de gebruiker tevreden, sla het dan op met een commit met een korte Nederlandse omschrijving en push naar GitHub, zodat collega's het ook hebben.

## Technisch
- Nodig: Node.js 20 of nieuwer en Playwright met Chromium (`npm install`, daarna `npx playwright install chromium`). In een cloudsessie van Claude Code is Chromium al aanwezig.
- Test: `npm test`.
- Python 3 met Pillow alleen voor `carrousels/maak_kaarten.py` en het verkleinen van foto's.
