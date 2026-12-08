# Werkwijze voor Claude

Dit is AI basics, de AI-training van eigenheimer.studio voor Baloise. Lees `README.md` voor wat waar staat.

## Beslissingen van Daniel

- De training heet AI basics en is voor Baloise. De eerste editie is op 17 december 2026 en duurt een uur. Het publiek: twaalf deelnemers, product owners, testcoördinatoren, analisten en product managers. Ze hebben alleen toegang tot Claude Code via de CLI: geen claude.ai, geen Claude Desktop, geen Team-abonnement, geen projecten en geen artefacten. Wat in Claude Desktop een project was, is hier een map met een `CLAUDE.md`: de deelnemers typen nooit zelf in dat bestand, ze vragen Claude om er iets in te zetten. Een nieuw gesprek is `/clear`, een vorig gesprek terughalen is `/resume`. De deck komt uit een versie van drie uur op een Team-abonnement en Daniel past ze nog aan: wat hieronder over het Team-abonnement, artefacten, delen en de blokken staat, geldt tot hij het herziet. Er is geen aanwezigheidsblad en geen opening met post-its: maak ze niet opnieuw. Er zijn geen klantslots: geen tekst tussen vierkante haken op een slide.
- `index.html` is de bron voor de slides. De enige notities per slide staan in `notities.js`: hoogstens drie korte regels met wat de trainer zeker niet mag vergeten, alleen zichtbaar in de presentatorweergave (`n`). Er is geen outline, geen check-script, geen draaiboek en geen voorbereidingslijst: Daniel gebruikt ze niet, maak ze niet opnieuw. De README volgt de slides.
- Claude is de vaste demotool. Er zijn acht blokken: zeven en een bonus (blok 8, van prompt tot graph). Het blok over veilig en verstandig werken is geschrapt, met tip 14: maak het niet opnieuw. Het tipsoverzicht `tien-tips` sluit blok 7 af, vóór de bonus. De Chrome-demo, de n8n-demo en het blok errond (het oude blok 7) zijn geschrapt, net als de pauzeslide: maak ze niet opnieuw. Ook de kernzinnen `browser-kern` en `goedkeuring` zijn geschrapt: Claude bedient bij Baloise geen browser.
- Eén kernzin per slide. Uitzondering: op een oefening mogen de stappen die de deelnemers zelf doen, kort en één per klik (`.steps.pstap` met `data-build`), zodat de trainer kan doorklikken en voorlezen.
- Er komen nooit notities in de slides. Verandert een oefening of demo, kijk dan ook in `notities.js` en `oefeningen.html`.
- Geen tijden: geen minuten per slide of per blok, geen starttijden en geen totaal in minuten, in geen enkel bestand. Claude schat niet in hoe lang iets duurt.
- De voorbeelden buiten de draad komen uit de verzekeringswereld (schade, polis, premie, makelaar, dossier) en uit het werk van het publiek (analyse, testplan, productfiche, user story), niet uit een kmo (offerte, factuur, boekhouding).
- De oefening in blok 1 is een peiling: wie gebruikte deze week AI voor het werk?
- Iedereen werkt in Claude Code, in een eigen map `training` met een `CLAUDE.md`. De draad is één oefencase: een tweedaagse reis als teambuilding organiseren. Eén kale vraag in blok 2 (welke vijf teambuildings zijn populair?), de map en drie voorstellen in blok 4, het gekozen programma in blok 6 (uitgewerkt in een tabel in de chat en door Claude in `CLAUDE.md` gezet), daarna in blok 6 een design system uit de website van Baloise, bewaard als persoonlijke skill (getest op een andere pagina, een uitnodiging voor het personeelsfeest) en in blok 7 twee artefacten, elk in een eigen nieuwe chat: eerst een website rond het programma voor de collega's, in dat design system en zonder prijzen, die ze delen met een link; daarna een interactieve rekentool voor het budget, die privé blijft en rekent: onderdelen aan of uit, een schuif voor het aantal deelnemers en een meter tegenover het budget per persoon. Een design system als artefact kan niet op de Bedrock-setup van Baloise: de oefening `oef-design-system` is geschrapt, maak ze niet opnieuw. Er is geen csv, geen bestand en geen map in de oefeningen. Het kader (aantal collega's, budget per persoon, maximum afstand) spreekt de groep in blok 4 af op de flip-over: er staan geen verzonnen cijfers op een slide. De periode zit bewust niet in het kader: Claude vraagt ernaar. Niemand brengt een document mee en niemand uploadt iets: in `CLAUDE.md` staan instructies (hoe Claude werkt) en het kader (wat Claude weet), en het materiaal is wat ze typen. De vraag in blok 2 blijft uit het geheugen; vanaf blok 4 zoekt Claude echte locaties en prijzen op, met bronnen. Ook de drie modeltaken in blok 5 (één voor Haiku, één voor Sonnet, één voor Opus; Fable is nooit het antwoord) gaan over de reis. Wat er in blok 7 bij de gezamenlijke basis komt, kiest iedereen zelf. Wie liever iets voor zijn werk bouwt, zoals een rekentool voor een premie, doet dat. Voor deze draad wijkt er niets. De Gmail-demo in blok 6 is geschrapt: maak ze niet opnieuw.
- Er zijn dertien tips, elk als eigen slide na het begrip dat hem verklaart, plus een overzicht in `tien-tips`.
- Na de training kunnen de deelnemers praten met Claude en bouwen, en ze doen het zelf: praten in blok 4 en 6, bouwen in blok 7 (de website en de rekentool, als html-bestanden in hun map). Er is geen programmeerervaring aangenomen. Er komt niets bij zonder dat het kan: de nieuwe oefeningen zijn extra, er is niets geschrapt.
- Voor de training telt de actuele interface op het Team-account: Chat en Cowork zijn één Claude, zonder modus om te kiezen. De slides noemen Cowork niet meer als aparte tool. Wat niet getest is, staat nergens als getest.
- Leg gewenste afspraken (wat mag in een AI-tool, wat mag je delen) nooit voor als bestaand beleid van Baloise.
- Goedkeuring is een werkafspraak, geen eigenschap van elke agent.
- Controleren hoort bij bouwen, maar de oefening `oef-controle` is geschrapt: maak ze niet opnieuw. De kernzin `ai-schrijft` zegt het nog. Verwachte uitkomsten staan onderaan `props/voorbeeld-programma.md`.

## Slides

- Alle slides staan in `index.html`, elk als een `<section id="...">` binnen `<div id="stage">`. De volgorde in het bestand is de volgorde van de deck. De sleutel is de slide-id, niet het nummer.
- De deck moet met een dubbelklik blijven werken: geen `fetch`, geen build, geen server.
- Een nieuwe slide: zet een `<section id="...">` op de juiste plaats in `index.html`. Is het een oefening, peiling of demo, voeg ze dan toe in `oefeningen.html`.
- Verandert een oefening of demo, van plaats of van blok, werk dan in dezelfde beurt `oefeningen.html`, `notities.js` en `README.md` bij, en meld dat achteraf.

## Nieuwe slides in dezelfde stijl

Neem een bestaande slide van dezelfde soort als voorbeeld en hergebruik de klassen uit `deck.css`. De soorten: titel, agenda, kernzin (op wit, op blauw of op een accentvlak), blokopener, schema (kaarten, trap, treden, flow, balk), tip (een bol in de accentkleur met het nummer, de tip in één zin, de reden eronder), demo, oefening, peiling en slot.

- De deck staat in de stijl van Baloise. Kleuren en lettertypes komen uit het design system van Baloise: de tokens staan in `ds/baloise/tokens.json`, de lettertypes (Baloise Create Headline en Text) in `ds/baloise/fonts/`. De bron is het artefact https://claude.ai/artifact/MtfRUmRxkAQovXZuPtXU55, dat de repo https://github.com/helvetia-design/system volgt. De variabelen in `deck.css` heten nog `--bone` (wit), `--ink` (het primaire blauw) en `--signal` (het accent).
- Tekst is blauw op wit of op een accentvlak, en wit op blauw: geen andere tekstkleur, en geen woorden in hoofdletters.
- Er zijn vier accenten (paars, rood, groen, geel, telkens tint 3) en één per slide. Elk blok krijgt het volgende accent: dat regelt `deck.css` vanaf de blokopener (`#b1 ~ section` en verder). Komt er een blok bij of valt er een weg, pas dan ook die lijst aan. In een tekening schrijf je het accent als `var(--signal)`, nooit als vaste kleur.

- Koppen staan in de html in kleine letters en eindigen op `<span class="dot">.</span>`; `deck.css` zet de eerste letter in een hoofdletter. Begint er in een kop een tweede zin, dan krijgt die haar hoofdletter in de html.
- Elke slide eindigt met de footer `<div class="foot"><p class="wm">eigenheimer<span class="dot">.</span>studio</p></div>`.
- De tips zijn genummerd in de volgorde van de deck. Komt er een tip bij, tussen of weg, hernummer dan alle tips erna, het overzicht op de slide `tien-tips` en elke verwijzing naar een tipnummer in `oefeningen.html` en `notities.js`.
- Een blokopener begint met `<div class="route" style="--n: 3"></div>`: de gekleurde punt staat op de halte van dat blok. Komt er een blok bij of valt er een weg, pas dan `--blokken` bij `.route` in `deck.css` aan, en de agenda.
- Op een oefening, peiling of demo doet de zijkant mee: de keuzes en de ronde bij een reeks (`.bord`), `De reis` met de zeven haltes (vraag, map, voorstel, programma, design system, website, rekentool) bij een oefening uit de draad (`.bord.reis`: de halte van nu krijgt `nu`, wat ervoor komt `af`), het vraagteken bij een peiling, de robot bij een demo.
- Een kaart met ruimte boven de kop krijgt een tekening: `card pic`, met een `<svg class="ill">` direct na het label. Blauw (`#000d6e`) op wit of wit op blauw, één accent (`var(--signal)`), viewBox 260 bij 220, de tekening begint links op x = 28 en staat onderaan.
- Beweging staat in de `<style>` van `index.html`, altijd binnen `body.deck` en `prefers-reduced-motion`: de pdf, de presentatorweergave en wie minder beweging vraagt, zien het eindbeeld.

## Bekijken

Open `index.html` met een dubbelklik, of `index.html#<id>` voor één slide. Na een wijziging aan een slide: maak een screenshot en kijk ernaar voor je zegt dat het klaar is.
