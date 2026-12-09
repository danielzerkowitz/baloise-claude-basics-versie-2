# AI basics voor Baloise · eigenheimer.studio

Een training van een uur over AI voor Baloise, met de eerste editie op 17 december 2026 en met Claude als demotool. De training heeft twee delen: eerst de theorie (blok 1 tot 6, met de peilingen, de denkoefening en de acht tips), daarna alleen oefeningen (blok 7). Blok 8, van prompt tot graph, is een bonus na de oefeningen. In blok 7 werkt iedereen in Claude Code, in een hoofdmap `ai-os` met een eigen submap `training` en een `CLAUDE.md`, aan negen oefeningen die eenvoudig beginnen en telkens iets meer vragen. De draad is één oefencase: je bent makelaar en bouwt een website over de soorten verzekeringen, met een prijslijst als enige bron voor de cijfers.

1. Eén kale vraag over de soorten verzekeringen.
2. De hoofdmap `ai-os` voor al je projecten, met `training` als eerste submap: Claude zet in `CLAUDE.md` wie je bent.
3. Van vage vraag naar helder doel: als makelaar een mooie website over de soorten verzekeringen.
4. Een prijslijst per polis, als `prijslijst.csv` dat in Excel opent, met verzonnen prijzen. Claude zet in `CLAUDE.md` waar de prijzen staan.
5. Na `/clear` de website als één html-bestand, met de prijzen uit de lijst en nog zonder huisstijl.
6. Een huisstijl uit het design system van Baloise (https://github.com/helvetia-design/system), bewaard als persoonlijke skill. Daarmee laten ze hun website herstijlen en zien ze het verschil.
7. Een tweede skill, `prijzen`, in de map zelf: die werkt de website bij uit de prijslijst en verzint nooit een prijs. Eén prijs aanpassen in de lijst en de website laten bijwerken.
8. Na nog een `/clear` een rekentool voor de klant: polissen aan of uit, en het totaal per maand en per jaar.
9. Je eigen werk: verbinden met Azure DevOps (`connect to azure devops`), je work items opvragen en er een overzichtspagina van laten bouwen in de huisstijl. Claude leest alleen. Lukt de verbinding niet, dan laten ze Claude tien work items verzinnen en bouwen ze de pagina daarmee.

Er is geen bestand om mee te brengen: Claude maakt wat er nodig is. Na de training kunnen ze praten met Claude en bouwen.

| Bestand | Wat het is |
| --- | --- |
| `index.html` | De deck: alle slides onder elkaar in één bestand, elk een `<section id="...">` met één kernzin. Hun volgorde in het bestand is de volgorde van de deck. |
| `deck.css` | De stijl die alle slides delen, in de kleuren en lettertypes van Baloise. |
| `notities.js` | Geheugensteun voor de presentatorweergave: per slide-id hoogstens drie regels die je zeker niet mag vergeten. |
| `oefeningen.html` | Overzicht voor de trainer: alle oefeningen, peilingen en demo's, en hoe ze op elkaar voortbouwen. Volgt `index.html`: verandert daar een oefening of demo, werk dan ook dit bestand bij. Open het met een dubbelklik. |
| `props/voorbeeld-prijslijst.csv` | Acht fictieve polissen met een verzonnen premie per maand, met puntkomma's: het vangnet voor oefening 4 tot 8. Zet het als `prijslijst.csv` in de map `training`. Het zijn geen tarieven van Baloise. |
| `props/voorbeeld-prijslijst.md` | Dezelfde prijslijst als tabel, met onderaan de verwachte uitkomsten voor de website en de rekentool. |
| `props/voorbeeld-website.html` | Hoe de website van oefening 5 eruit kan zien, nog zonder de huisstijl van oefening 6: per polis wat ze dekt, voor wie ze is en de premie uit de lijst. Open het met een dubbelklik. |
| `props/voorbeeld-rekentool.html` | Hoe de rekentool van oefening 8 eruit kan zien: polissen die je aan- of uitzet, en het totaal per maand en per jaar. De uitkomsten staan in `props/voorbeeld-prijslijst.md`. Open het met een dubbelklik. |
| `props/voorbeeld-workitems.md` | Tien fictieve work items in een tabel: plan B voor oefening 9, als de verbinding met Azure DevOps niet lukt. Onderaan staan de verwachte tellingen. |
| `ds/baloise/` | Het design system van Baloise waarin de deck staat: `tokens.json` en de vier lettertypes van Baloise Create in `fonts/`, overgenomen uit https://claude.ai/artifact/MtfRUmRxkAQovXZuPtXU55. Dat artefact volgt https://github.com/helvetia-design/system. |
| `ds/eigenheimer/tokens.json` | De tokens van het design system van eigenheimer.studio, overgenomen uit https://claude.ai/artifact/LBPTznvXRHn4qD2zcweqfh. `oefeningen.html` en de voorbeelden in `props/` staan nog in die stijl. |

## De deck bekijken

Dubbelklik op `index.html`. Er is geen server nodig.

| Toets | Wat het doet |
| --- | --- |
| ← → | Vorige of volgende slide |
| `f` | Volledig scherm |
| `n` | Presentatorweergave: de geheugensteun uit `notities.js`, deze slide en de volgende in het klein, en een timer. Daar opent `t` (of de knop *inhoud*) de inhoud per blok: klik op een slide en de deck springt erheen; `Esc` sluit |

Een voorbeeldprompt kopieer je met één klik: in een stap is hij onderstreept met stippen, en onderaan verschijnt kort "Gekopieerd". Zo'n klik bladert niet verder.

Een slide linken kan met zijn id: `index.html#tijdlijn`. Alle slides onder elkaar, om af te drukken of als pdf te bewaren: `index.html?print`.

Een slide met `data-build` op zijn `<section>` bouwt op: elke → toont het volgende onderdeel (kaart, halte op de tijdlijn, trede, stap, segment, chip of ronde), ← neemt het weer weg. De presentatorweergave en de pdf tonen de slide altijd volledig.
