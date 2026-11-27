Opdracht voor Backstage: vacatures beheren en naar de website sturen

De website van Het Eerlijke Verhaal (GitHub Pages) haalt zijn vacatures nu uit één bestand: vacatures.json in de hoofdmap van de repository. De home-carrousel, de vacaturelijst (met filters) en de vacaturepagina (vacature.html?id=...) worden daar automatisch uit opgebouwd. Backstage moet dat bestand maken.

Bouw in Backstage:

1. Een tab of onderdeel "Vacatures" met per vacature een formulier volgens het vaste format:
   - Titel, bedrijf (naam staat altijd in de vacature), korte zin over het bedrijf ("maakbedrijf in ..., zo'n 120 fte")
   - Niche: defensie-aerospace, energie-installatie of bouw
   - Regio: Brabant, Zuid-Holland, Limburg, Gelderland of Utrecht. Plaats (bv. Breda)
   - Uren (lang, bv. "40 uur, 36 bespreekbaar") en uren_kort (bv. "40 uur") voor de lijst
   - Niveau (hbo), salaris_min en salaris_max (hele euro's per jaar, bruto), start (vrije tekst)
   - Nadeel kort: één regel die in de lijst en carrousel staat
   - De situatie (alinea)
   - Wat je dagelijkse bezigheden zijn (lijst met regels)
   - Wat je ervoor terugkrijgt (lijst met regels)
   - Eerlijk is eerlijk (lijst met regels) + "Nog niet bekend" (optioneel, één zin)
   - Foto: kies uit de foto's die op de site staan (img/home-werkvloer.jpg, img/vacatures-werkvloer.jpg, img/lasser.jpg, img/kandidaten-engineer.jpg, img/bedrijven-visser.jpg, img/cases-werkplaats.jpg) of vul een eigen pad in onder img/. Met foto_alt (korte beschrijving) en foto_bron (bv. "Foto: Carlos Aranda via Unsplash")
   - Status: concept, open of gesloten. Alleen "open" komt op de site.
   - online_sinds: zet Backstage automatisch op de datum waarop de status voor het eerst "open" wordt (JJJJ-MM-DD). De site rekent daar "x dagen online" van uit.
   - id: automatisch uit titel + plaats, kleine letters met streepjes (bv. kwaliteitsengineer-composites-breda). Na publicatie nooit meer wijzigen, anders breekt de link.

2. Een knop "Naar website" die vacatures.json downloadt (downloads-capability) met precies deze vorm:

{
  "bijgewerkt": "2026-11-27T17:30:00+01:00",
  "geweigerd_dit_kwartaal": 0,
  "vacatures": [
    {
      "id": "kwaliteitsengineer-composites-breda",
      "status": "open",
      "titel": "Kwaliteitsengineer composites",
      "bedrijf": "Naam bedrijf",
      "over_bedrijf": "maakbedrijf in composiet onderdelen voor de luchtvaart, zo'n 120 fte",
      "niche": "defensie-aerospace",
      "regio": "Brabant",
      "plaats": "Breda",
      "uren": "40 uur, 36 bespreekbaar",
      "uren_kort": "40 uur",
      "niveau": "hbo",
      "salaris_min": 52000,
      "salaris_max": 62000,
      "start": "start maart 2027",
      "online_sinds": "2026-11-23",
      "foto": "img/home-werkvloer.jpg",
      "foto_alt": "Medewerker controleert metalen onderdelen in een fabriekshal",
      "foto_bron": "Foto: Carlos Aranda via Unsplash",
      "nadeel_kort": "industrieterrein, zonder auto lastig",
      "situatie": "...",
      "bezigheden": ["...", "..."],
      "terug": ["...", "..."],
      "eerlijk": ["...", "..."],
      "nog_niet_bekend": "hoe vaak er wordt overgewerkt. Je hoort het voor je eerste gesprek."
    }
  ]
}

   - Neem alleen vacatures met status "open" op (gesloten mogen ook mee, de site negeert ze).
   - Geen veld "voorbeeld": dat staat alleen in de voorbeelddata die nu online staat.
   - geweigerd_dit_kwartaal: het aantal vacatures dat dit kwartaal is geweigerd (vult de [X] op de vacaturepagina). Laat weg als Backstage dat nog niet bijhoudt.
   - Geen kandidaatgegevens, notities of contactpersonen in dit bestand: het is openbaar.

3. Onder de knop een korte uitleg: "Upload dit bestand in GitHub over het oude vacatures.json heen (Add file → Upload files → Commit). Na een paar minuten staat het live."

Later volgt een geplande taak die dit bestand zelf naar GitHub zet. Houd daarom de vacatures in de Backstage-database bij in een eigen collectie "vacatures", één document per vacature met dezelfde velden als hierboven.
