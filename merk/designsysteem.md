# Designsysteem Gemalenmakers.™

De bouwstenen voor schermen (site, presentaties, mails) en advertentiebeelden, in maten en codes. Stand: 14 december 2026. De waarden komen uit het brandbook en uit het ontwerp van gemalenmakers.nl. De kleuren en letters als CSS staan in `merk/tokens.css`; die kun je zo in een pagina of sjabloon zetten.

Waar dit bestand en het brandbook iets anders zeggen, geldt `merk/brandbook.md`. Voor advertentiebeelden gelden daarnaast de vaste regels in `beeldmerken/huisstijl.md`.

## 1. Kleuren
| Token | Hex | Waarvoor |
|---|---|---|
| `--gm-inkt` | `#0B2235` | Tekst op licht en op cyaan, rand van secundaire knop |
| `--gm-blauw` | `#385E77` | Donkere vlakken, footer |
| `--gm-blauw-diep` | `#1F3647` | Begin van het verloop |
| `--gm-blauw-licht` | `#3E7790` | Eind van het verloop |
| `--gm-cyaan` | `#50C0E0` | Waterlijn, markering, links op donker |
| `--gm-oranje` | `#FF6B1A` | Alleen de primaire knop |
| `--gm-creme` | `#F2F0EA` | Paginabasis, tekst op donker |
| `--gm-zand` | `#E8E4D9` | Wisselsecties |
| `--gm-gedempt` | `#44566A` | Secundaire tekst op licht |
| `--gm-licht-op-donker` | `#D3E0EA` | Secundaire tekst op blauw |

**Combinaties die mogen**
| Achtergrond | Tekst | Knop |
|---|---|---|
| Crème of zand | Inkt, secundair gedempt | Oranje met inkt-tekst |
| Blauw of verloop | Crème, secundair licht op donker, accent cyaan | Oranje met inkt-tekst |
| Cyaan | Altijd inkt | Geen oranje knop op cyaan |

Oranje is in elke uiting het kleinste vlak. Nooit witte tekst op oranje of op cyaan.

## 2. Letters
- **Bricolage Grotesque** (Google Fonts, variabel: gewicht 200 tot 800, breedte 75 tot 100) voor koppen en tekst.
- **IBM Plex Mono** (400, 500, 600) voor labels, nummers en peilwaarden.
- Kwakernaak-uitingen (bedrijf, Incaline): **Roboto**.

| Stijl | Grootte | Gewicht | Regelhoogte | Spatiëring | Breedte |
|---|---|---|---|---|---|
| H1 | `clamp(40px, 6vw, 84px)` | 700 | 0,98 | −0,035 em | 94 % |
| H2 | `clamp(30px, 4.4vw, 56px)` | 600 | 1,04 | −0,03 em | 94 % |
| H2 groot (statement) | tot 72 px | 650 | 1,0 | −0,035 em | 94 % |
| Lead | `clamp(20px, 2vw, 30px)` | 500 | 1,25 | −0,015 em | 100 % |
| Body | `clamp(17px, 1.3vw, 20px)` | 400 | 1,6 | normaal | 100 % |
| Label | 12 px | 500 (mono) | 1,2 | 0,14 em, kapitalen | |
| Navigatie | 15 px | 500 | | | |

## 3. Ruimte, hoeken en raster
- Maximale breedte van de inhoud: 1600 px op de site, tekstkolom liefst onder 70 tekens.
- Zijmarge minimaal 16 px op telefoon.
- Hoeken: foto's 14 tot 40 px, knoppen op de site 999 px (pil), knoppen in advertentiebeelden 0 px (hoekig), kaarten 14 tot 24 px.
- Randen: haarlijn 1 px in inkt (op licht) of crème op 30 % (op donker).
- Kop van de site: crème op 92 % met vervaging achter de balk, plakt bovenaan.

## 4. Componenten
**Primaire knop**
- Oranje `#FF6B1A`, tekst inkt, Bricolage 600, 17 px, binnenruimte 15 × 24 px, pil, pijl → achter de tekst.
- Klein (in de kopbalk): 14 px, binnenruimte 11 × 20 px.
- Eronder één regel uitleg in gedempt.
- Hover: pijl schuift 4 tot 6 px op, kleur wordt iets donkerder.

**Secundaire knop**
- Transparant, rand 1 tot 1,5 px in inkt (op donker: crème), tekst inkt, pil, pijl →.
- Klein: 14 px, binnenruimte 10 × 16 px.

**Sectielabel**
- Vierkante stip (8 px, cyaan), label in mono 12 px kapitalen ("PEIL −1,75"), haarlijn die tot de rand loopt.

**Markering**
- Cyaan vlak achter één woordgroep in een zin, tekst inkt. Eén per blok.

**Collega-kaart**
- Foto met ronde hoeken, citaat in Bricolage 550 op 21 px, naam vet, functie in gedempt, pijl naar het verhaal.

**Vacaturerij**
- Nummer in mono, titel in Bricolage 600, één regel pay-off, pijl rechts. Haarlijn tussen de rijen.

**Waterlijn**
- Cyaan vlak onderaan met daarboven een crème lijn van 2 tot 4 px. Onderin vlaggen, kaarten, koppen en advertentiebeelden.

**Tekenraster**
- Raster van dunne lijnen (crème op 6 tot 10 %) over het blauwe verloop, vervaagt naar de kant waar de tekst staat.

## 5. Advertentiebeelden
| Formaat | Maat | Vrij te houden |
|---|---|---|
| 1:1 | 1080 × 1080 | 40 px rand |
| 4:5 | 1080 × 1350 | 40 px rand |
| 1,91:1 | 1080 × 566 | 40 px rand |
| 9:16 | 1080 × 1920 | Boven 250 px, onder 340 px geen tekst, logo of knop |

Layouts: `K1` vacature licht, `K3` vacature donker, `P1` vacaturekaart, `P2` foto vol, `L1` vacature met lijst, `V1` plek voor video, `K2` word gemalenmaker, `Z4` statement donker, `Z6` drie foto's, `M2` merk donker. Uitleg, regels en het maken staan in `beeldmerken/huisstijl.md`.

In een beeld: één kop van hooguit 40 tekens, hooguit één ondertitel, een label, een regio, één knop en hooguit twee korte feiten.

## 6. Toegankelijkheid
- Tekstcontrast minimaal 4,5:1, grote koppen en logo minimaal 3:1. Oranje met inkt haalt 5,7:1.
- Beweging (zoom bij hover, pijl die opschuift) uit bij "beweging verminderen".
- Knoppen en links minimaal 44 px hoog op telefoon.
