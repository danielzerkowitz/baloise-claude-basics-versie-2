# n8n · mail → agent verdeelt → specialist → concept klaarzetten

De flow bij de n8n-demo in blok 7 (slide `demo-n8n`). Hij doet wat op de slide staat:

1. **Mail komt binnen**: Gmail kijkt elke minuut naar ongelezen mails met `demo` in het onderwerp.
2. **Agent verdeelt**: Claude Haiku leest de mail en kiest zelf welke specialist het werk krijgt. Het lichte model, zoals in blok 5.
3. **Eén specialist schrijft**: offerte, klacht of afspraak. Elke specialist is een eigen agent met eigen instructies, op Claude Sonnet. Ze hangen als tools aan *Agent verdeelt*.
4. **Concept klaarzetten**: het antwoord komt als concept in dezelfde Gmail-thread. De flow verstuurt niets: een mens leest en verstuurt daarna zelf in Gmail. Het is geen ingebouwde goedkeuringsstap.

## Klaarzetten

1. Importeer `mail-agent.json` in n8n: een nieuwe workflow, dan het menu ⋯ en **Import from File**.
2. Koppel twee credentials: **Gmail OAuth2** op *Mail komt binnen* en *Concept klaarzetten*, en een **Anthropic API**-sleutel op *Licht model* en *Dagelijks model*.
3. Kies in beide modelnodes het actuele model uit de lijst als de naam niet meer bestaat.
4. Test drie keer, één keer per specialist: stuur jezelf een mail met `demo` in het onderwerp over een offerte, een klacht en een afspraak. Klik telkens **Execute workflow**, kijk in de uitvoering welke specialist het werk kreeg en of het concept in Gmail staat.
5. Zet de flow op **Active** vlak voor de training, en weer uit erna.

## Tonen in de training

- Stuur live een mail vanaf je gsm, met `demo` in het onderwerp. Laat iemand uit de groep de vraag kiezen: een offerte, een klacht of een afspraak.
- Open de uitvoering en wijs aan welke specialist het werk kreeg. Dat koos de agent, niet de flow.
- Wijs op de agent-node: model, geheugen en tools zijn aansluitingen onderaan. De specialisten hangen eraan als tools.
- Open het concept in Gmail. De flow verstuurt niets: de mens leest het en verstuurt zelf.

Gebruik een demo-mailbox, niet je eigen inbox: alles wat in de demo binnenkomt, staat op het scherm.
