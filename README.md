# AI basics voor Baloise · eigenheimer.studio

Een training van een uur over AI voor Baloise, met de eerste editie op 17 december 2026 en met Claude als demotool. De training heeft twee delen: eerst de theorie (blok 1 tot 6, met de peilingen, de denkoefening en de acht tips), daarna alleen oefeningen (blok 7). Blok 8, van prompt tot graph, is een bonus na de oefeningen. In blok 7 werkt iedereen in Claude Code, in een eigen map `training` met een `CLAUDE.md`, aan acht oefeningen die eenvoudig beginnen en telkens iets meer vragen. De draad is één oefencase: een tweedaagse reis als teambuilding organiseren.

1. Eén kale vraag over populaire teambuildings.
2. De map `training`: Claude zet in `CLAUDE.md` wie je bent en het kader van de reis.
3. Van vage vraag naar helder doel: drie voorstellen met bronnen.
4. Eén voorstel kiezen, laten uitwerken tot een programma in een tabel en door Claude in `CLAUDE.md` laten zetten.
5. Een design system uit de website van Baloise, bewaard als persoonlijke skill en uitgeprobeerd op een andere pagina.
6. Na `/clear` een website met het programma, in dat design system, voor de collega's.
7. Na nog een `/clear` een rekentool voor het budget, die privé blijft: onderdelen aan of uit, en zien of de reis binnen het budget blijft.
8. Je eigen werk: verbinden met Azure DevOps (`connect to azure devops`), je work items opvragen en er een overzichtspagina van laten bouwen in het design system. Claude leest alleen. Lukt de verbinding niet, dan laten ze Claude tien work items verzinnen en bouwen ze de pagina daarmee.

Er is geen bestand om mee te brengen: alles gebeurt in Claude. Na de training kunnen ze praten met Claude en bouwen.

| Bestand | Wat het is |
| --- | --- |
| `index.html` | De deck: alle slides onder elkaar in één bestand, elk een `<section id="...">` met één kernzin. Hun volgorde in het bestand is de volgorde van de deck. |
| `deck.css` | De stijl die alle slides delen, in de kleuren en lettertypes van Baloise. |
| `notities.js` | Geheugensteun voor de presentatorweergave: per slide-id hoogstens drie regels die je zeker niet mag vergeten. |
| `oefeningen.html` | Overzicht voor de trainer: alle oefeningen, peilingen en demo's, en hoe ze op elkaar voortbouwen. Volgt `index.html`: verandert daar een oefening of demo, werk dan ook dit bestand bij. Open het met een dubbelklik. |
| `props/voorbeeld-programma.md` | Een fictief programma voor een tweedaagse met twaalf collega's, als tabel om in `CLAUDE.md` te zetten: het vangnet voor oefening 4 tot 7. Onderaan staan de verwachte uitkomsten. |
| `props/voorbeeld-website.html` | Hoe de website van oefening 6 eruit kan zien, op het fictieve programma: per dag wat er gebeurt, zonder prijzen. Open het met een dubbelklik. |
| `props/voorbeeld-rekentool.html` | Hoe de rekentool van oefening 7 eruit kan zien: de kosten voor de organisator, met onderdelen die je aan- of uitzet, een schuif voor het aantal deelnemers, prijzen die je kunt aanpassen en een meter tegenover het budget per persoon. De uitkomsten staan in `props/voorbeeld-programma.md`. Open het met een dubbelklik. |
| `props/voorbeeld-workitems.md` | Tien fictieve work items in een tabel: plan B voor oefening 8, als de verbinding met Azure DevOps niet lukt. Onderaan staan de verwachte tellingen. |
| `ds/baloise/` | Het design system van Baloise waarin de deck staat: `tokens.json` en de vier lettertypes van Baloise Create in `fonts/`, overgenomen uit https://claude.ai/artifact/MtfRUmRxkAQovXZuPtXU55. Dat artefact volgt https://github.com/helvetia-design/system. |
| `ds/eigenheimer/tokens.json` | De tokens van het design system van eigenheimer.studio, overgenomen uit https://claude.ai/artifact/LBPTznvXRHn4qD2zcweqfh. `oefeningen.html` en de voorbeelden in `props/` staan nog in die stijl. |

## De deck bekijken

Dubbelklik op `index.html`. Er is geen server nodig.

| Toets | Wat het doet |
| --- | --- |
| ← → | Vorige of volgende slide |
| `f` | Volledig scherm |
| `n` | Presentatorweergave: de geheugensteun uit `notities.js`, deze slide en de volgende in het klein, en een timer. Daar opent `t` (of de knop *inhoud*) de inhoud per blok: klik op een slide en de deck springt erheen; `Esc` sluit |

Een slide linken kan met zijn id: `index.html#tijdlijn`. Alle slides onder elkaar, om af te drukken of als pdf te bewaren: `index.html?print`.

Een slide met `data-build` op zijn `<section>` bouwt op: elke → toont het volgende onderdeel (kaart, halte op de tijdlijn, trede, stap, segment, chip of ronde), ← neemt het weer weg. De presentatorweergave en de pdf tonen de slide altijd volledig.
