# Websites Kwakernaak en Gemalenmakers

Wat Claude moet weten over de twee sites: wat erop staat, hoe ze gebouwd zijn en wat nog moet gebeuren. Stand: 14 december 2026. Claude past de sites zelf niet aan; dit bestand is om teksten, beelden en links te laten kloppen met de site.

## gemalenmakers.nl (werken bij)
- **Doel:** de hoofdroute voor kandidaten. Advertenties en posts verwijzen hierheen.
- **Gebouwd:** ontworpen in Claude Design en omgezet naar losse pagina's: de homepage en tien vacaturepagina's onder `gemalenmakers.nl/vacatures/[functie]/` (bijvoorbeeld `/vacatures/projectleider/`). Lettertypes en beelden staan op de eigen hosting. Een kopie van de live site (14 december 2026) staat in `website/gemalenmakers.nl/`; open `index.html` in de browser.
- **Sollicitatieformulier:** op elke vacaturepagina ("Solliciteer in 2 minuten"), verstuurt via een PHP-script op de hosting. Vragen gaan naar Heidy Harkema.
- **Hosting:** Yourname (Plesk). Live sinds 10 november 2026.
- **Stijl:** Gemalenmakers.™, zie `merk/brandbook.md` en `merk/designsysteem.md`.

### Menu
Het verhaal · Mensen · Kernwaarden · Vacatures · knop "Word ook gemalenmaker!"

### Homepage, van boven naar beneden
Elke sectie heeft een peilwaarde als label; de pagina "zakt" van −1,75 naar 0,00 (op peil).

| Peil | Kop | Inhoud |
|---|---|---|
| | Gemalenmakers.™ Sinds 1984. | Belofte "Ontdek werken bij Kwakernaak en word zélf een gemalenmaker!", knop "Bekijk de vacatures" met "10 openstaande vacatures, van monteur tot projectleider." |
| −1,75 | Het begon in het grondverzet. | Ruim 50 gemalenmakers vanuit Groot-Ammers, voor gemeenten, waterschappen en aannemers. Familiebedrijf. Label "Vestiging Groot-Ammers". |
| −1,50 | Niemand staat stil bij een gemaal zolang het werkt. | Ontwerpen, bouwen, testen, aansluiten en blijven draaien. |
| −1,25 | Want water wordt steeds belangrijker. | Mensen die iets kunnen maken en het ook doen. |
| −1,00 | Misschien ben jij zo iemand. | Je wilt dat er aan het eind van de dag iets staat. (donkere sectie) |
| −0,75 | Bij ons bouw je. | Alle disciplines onder één dak. Project Waalsprong (augustus 2026) met knop "Bekijk het project". |
| −0,50 | Je krijgt de ruimte en het vertrouwen om te groeien. | Drie collega-kaarten: Siegert de Leeuw (Engineer/Werkvoorbereider), Roel Noorland (Monteur), Michael Reijnders (E-Plan Engineer / Werkvoorbereider). Knop "Stage of BBL-traject": erkend leerbedrijf voor elektrotechniek, mechatronica en werktuigbouwkunde. |
| −0,25 | En we zijn eigenwijs. | Eigen besturingen en software, betonrenovatie met Incaline, gemalen op zonne-energie. Drie tegels: Besturingskasten, Incaline, Gemalen op zon. (donkere sectie) |
| | Onze kernwaarden | Betrouwbaar, Veelzijdig, Kwaliteit voorop, Eigenwijs (op eigen wijze), Daadkrachtig. |
| 0,00 | Dus bouw je liever iets waar je over tien jaar nog trots langs rijdt? | "Jij hebt de handen en het hoofd. Wij hebben de gemalen." "Word gemalenmaker.™" Knop "Bekijk de vacatures", of bel direct. |
| | Onze vacatures | "Bij ons is elke dag anders!" met de tien vacatures (zie hieronder). |
| | Liever eerst even praten? | Bel of mail. |
| | Footer | "Een site van" Kwakernaak, adres, telefoon, e-mail, kwakernaak.nl, LinkedIn, privacybeleid, © Kwakernaak BV 2026. |

### Vacatures op de site
| # | Vacature | Regel op de site |
|---|---|---|
| 1 | Projectleider | Jij brengt techniek, mensen en planning samen! |
| 2 | Elektrotechnisch engineer | Jij snapt spanning. Wij hebben het project. |
| 3 | Monteur gemalen | Jij maakt het water weer in beweging! |
| 4 | Elektromonteur (Meet- en Regeltechniek) | Jij weet waar de spanning zit! |
| 5 | Junior uitvoerder | Groei jij met onze projecten mee? |
| 6 | Onderhoudsmonteur | Jij houdt onze installaties draaiende! |
| 7 | Applicateur betonbescherming | Jij zorgt voor duurzame constructies, laag voor laag. |
| 8 | Calculator | Jij legt de basis voor onze projecten! |
| 9 | BBL Leerling (Elektro, Mechatronica, Werktuigbouwkunde) | Jij bent een leergierige leerling! |
| 10 | Stageplaatsen en BBL leertrajecten | Erkend leerbedrijf |

De volledige teksten staan in `vacatures/`. Link in advertenties naar de vacaturepagina zelf, niet naar de homepage, als het om één functie gaat.

### Contact op de site
- Kwakernaak, Stevinweg 3, 2964 LM Groot-Ammers
- Telefoon 0184 68 91 68
- info@kwakernaak.nl
- Vragen van kandidaten: Heidy Harkema, h.harkema@kwakernaak.nl
- Instagram: instagram.com/gemalenmakers

### Stand van de live site (gecontroleerd 14 december 2026)
Al gedaan: salarissen per functie staan op de vacaturepagina's, "binnen 48 uur bellen we je terug" staat erop, "dynamische organisatie" is weg.

Nog te doen:
1. De peilschaal (de rij peilwaarden die meeloopt bij scrollen) staat nog op de site, maar is geschrapt uit de huisstijl.
2. Meting: er staat nog geen cookiemelding, Google Analytics of Meta-pixel op. Daarna aanmelden bij Google Search Console met een sitemap.
3. In de belofte, de titel "Applicateur – Betonbescherming" en het telefoonnummer staat nog een gedachtestreepje.

## kwakernaak.nl (bedrijf)
- **Gebouwd:** WordPress, gebouwd en beheerd door Finton Media.
- **Stijl:** Kwakernaak-huisstijl (donkerblauw, lichtblauw, wit, Roboto). Teksten voor opdrachtgevers in de u-vorm.
- **Meting:** Google Tag Manager staat op de site. De Google Analytics-omgeving staat op naam van Finton Media, niet van Kwakernaak.
- **Menu Activiteiten:** Besturingskasten, Design & Construct, Incaline, Maatwerk, Meetdiensten, Onderhoud, Pomp testfaciliteit, Renoveren gemalen, Reviseren pompen, Riodata 2.0, Storingsdienst, Telemetrie.
- **Belangrijke pagina's:** `/werken-bij/`, `/projecten/`, `/bedrijfsprofiel/`, `/incaline/`, en vacaturepagina's zoals `/projectleider/`, `/onderhoudsmonteur/`, `/elektromonteur/`, `/monteur-rioolgemalen/`, `/elektrotechnisch-engineer/`.
- **Werken bij:** kandidaten gaan naar gemalenmakers.nl. De vacatures op kwakernaak.nl staan als blogbericht, zonder salaris; die lopen dus niet altijd gelijk met gemalenmakers.nl. Bij twijfel geldt de tekst in `vacatures/`.
- **Incaline:** één pagina. Vaste claims, alleen deze: BRL-gecertificeerd, bestand tegen pH 1 tot en met 14, ook op natte ondergrond, 10 tot 15 jaar garantie.
- **Projecten:** onder meer voor Dordrecht, Rotterdam, Hoek van Holland, Waterschap Brabantse Delta, Hoogheemraadschap van Delfland, Hoogheemraadschap van Rijnland, Waterschap Rivierenland en gemeente Lansingerland. Noem een project alleen als het op de site staat.
