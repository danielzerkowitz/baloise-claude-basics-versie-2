# AI basics voor Baloise · eigenheimer.studio

Een training van een uur over AI voor Baloise, met de eerste editie op 17 december 2026 en met Claude als demotool. Iedereen werkt in een eigen project, `training`, aan één oefencase: een tweedaagse reis als teambuilding organiseren. Het begint in blok 2 met één kale vraag over populaire teambuildings en eindigt in blok 8 met twee artefacten in Claude: een website met het programma, die ze delen met de collega's, en een rekentool voor het budget, die ze voor zichzelf houden: ze zetten onderdelen aan of uit en zien of de reis binnen het budget blijft. Daartussen: in blok 4 drie voorstellen met bronnen, in blok 6 kiezen ze er één, laten het uitwerken tot een programma in een tabel en zetten dat in Context van hun project. Daarna laten ze Claude van die aanpak een skill maken en proberen die uit in een nieuwe chat buiten het project, voor een andere uitstap. In blok 8 bouwen ze de website in een nieuwe chat en de rekentool in nog een nieuwe chat; beide kennen het programma uit Context. Na de controle maken ze een design system uit de website van Baloise, delen het beste met de organisatie op het Team-abonnement en bouwen er de website van hun reis opnieuw mee. Er is geen bestand en geen map: alles gebeurt in Claude. Na de training kunnen ze praten met Claude en bouwen, en ze hebben gezien hoe Claude werk uitvoert, in de demo's van blok 6 en 7.

| Bestand | Wat het is |
| --- | --- |
| `index.html` | De deck: alle slides onder elkaar in één bestand, elk een `<section id="...">` met één kernzin. Hun volgorde in het bestand is de volgorde van de deck. |
| `deck.css` | De stijl die alle slides delen, in de kleuren en lettertypes van Baloise. |
| `notities.js` | Geheugensteun voor de presentatorweergave: per slide-id hoogstens drie regels die je zeker niet mag vergeten. |
| `oefeningen.html` | Overzicht voor de trainer: alle oefeningen, peilingen en demo's, en hoe ze op elkaar voortbouwen. Volgt `index.html`: verandert daar een oefening of demo, werk dan ook dit bestand bij. Open het met een dubbelklik. |
| `props/voorbeeld-programma.md` | Een fictief programma voor een tweedaagse met twaalf collega's, als tabel om in Context te plakken: het vangnet voor blok 6 en 8. Onderaan staan de verwachte uitkomsten. |
| `props/voorbeeld-website.html` | Hoe de website van blok 8 eruit kan zien, op het fictieve programma: per dag wat er gebeurt, zonder prijzen. Open het met een dubbelklik. |
| `props/voorbeeld-rekentool.html` | Hoe de rekentool van blok 8 eruit kan zien: de kosten voor de organisator, met onderdelen die je aan- of uitzet, een schuif voor het aantal deelnemers, prijzen die je kunt aanpassen en een meter tegenover het budget per persoon. De uitkomsten staan in `props/voorbeeld-programma.md`. Open het met een dubbelklik. |
| `props/logos/` | De zes logo's op de slide `tools-naast-elkaar` in blok 5: Claude, ChatGPT, Gemini, Copilot, Mistral en Grok, als svg van Wikimedia Commons. Het zijn merken van de bedrijven zelf; ze staan er alleen om de tool te herkennen. Bij Grok is het woordmerk weggelaten. |
| `ds/baloise/` | Het design system van Baloise waarin de deck staat: `tokens.json` en de vier lettertypes van Baloise Create in `fonts/`, overgenomen uit https://claude.ai/artifact/MtfRUmRxkAQovXZuPtXU55. Dat artefact volgt https://github.com/helvetia-design/system. |
| `ds/eigenheimer/tokens.json` | De tokens van het design system van eigenheimer.studio, overgenomen uit https://claude.ai/artifact/LBPTznvXRHn4qD2zcweqfh. `oefeningen.html` en de voorbeelden in `props/` staan nog in die stijl. |
| `n8n/` | De flow voor de n8n-demo in blok 7, met de uitleg om hem klaar te zetten. |

## De deck bekijken

Dubbelklik op `index.html`. Er is geen server nodig.

| Toets | Wat het doet |
| --- | --- |
| ← → | Vorige of volgende slide |
| `f` | Volledig scherm |
| `n` | Presentatorweergave: de geheugensteun uit `notities.js`, deze slide en de volgende in het klein, en een timer. Daar opent `t` (of de knop *inhoud*) de inhoud per blok: klik op een slide en de deck springt erheen; `Esc` sluit |

Een slide linken kan met zijn id: `index.html#tijdlijn`. Alle slides onder elkaar, om af te drukken of als pdf te bewaren: `index.html?print`.

Een slide met `data-build` op zijn `<section>` bouwt op: elke → toont het volgende onderdeel (kaart, halte op de tijdlijn, trede, stap, segment, chip, ronde of het antwoord op een taak in blok 3 of 5), ← neemt het weer weg. De presentatorweergave en de pdf tonen de slide altijd volledig.
