# Prijslijst per polis (fictief)

Acht fictieve polissen met een verzonnen premie per maand, in euro. Het zijn geen tarieven van Baloise. Vangnet voor oefening 4 tot 8: wie geen bruikbare prijslijst heeft, zet `props/voorbeeld-prijslijst.csv` als `prijslijst.csv` in zijn map `training`. Dat bestand heeft dezelfde rijen, met puntkomma's, en opent met een dubbelklik in Excel. De verwachte uitkomsten staan onderaan.

| Polis | Soort | Wat ze dekt | Voor wie | Premie per maand |
| --- | --- | --- | --- | --- |
| Autoverzekering BA | mobiliteit | Schade die je met je auto aan anderen toebrengt | Elke bestuurder: ze is verplicht | 38 |
| Omnium | mobiliteit | Schade aan je eigen auto, ook door diefstal of brand | Wie een recente auto heeft | 54 |
| Brandverzekering | wonen | Schade aan je woning en inboedel door brand, water of storm | Eigenaars en huurders | 27 |
| Schuldsaldoverzekering | wonen | Je woonkrediet als je overlijdt | Wie een woning koopt met een lening | 18 |
| Familiale verzekering | gezin | Schade die jij of je gezin aan anderen toebrengt | Elk gezin | 8 |
| Rechtsbijstand | gezin | De kosten van een advocaat en een procedure | Wie zijn rechten wil kunnen verdedigen | 12 |
| Hospitalisatieverzekering | gezondheid | De kosten van een opname in het ziekenhuis | Wie meer wil dan het ziekenfonds terugbetaalt | 21 |
| Reisverzekering | reizen | Annulatie, bagage en hulp in het buitenland | Wie een paar keer per jaar reist | 9 |

## Verwachte uitkomsten

- Acht polissen in vijf soorten: mobiliteit, wonen en gezin elk twee, gezondheid en reizen elk één.
- De duurste polis is de omnium, 54 euro per maand. De goedkoopste is de familiale verzekering, 8 euro.
- Alle polissen aan: 187 euro per maand, 2.244 euro per jaar.
- Per soort, per maand: mobiliteit 92, wonen 45, gezin 20, gezondheid 21, reizen 9.
- Het pakket autoverzekering BA, brandverzekering en familiale verzekering: 73 euro per maand, 876 euro per jaar.
- Omnium uit, de rest aan: 133 euro per maand, 1.596 euro per jaar.
- Alles uit: 0 euro, geen fout.
- De website toont acht polissen, elk met wat ze dekt, voor wie ze is en de premie uit de lijst.
- Verandert de premie van de reisverzekering in de lijst van 9 naar 11, dan toont de bijgewerkte website 11 en verandert er verder niets, en het totaal van alle polissen wordt 189 euro per maand.
- Een polis die niet in de lijst staat, zoals een fietsverzekering, krijgt geen prijs: Claude zegt dat ze ontbreekt en verzint niets.
