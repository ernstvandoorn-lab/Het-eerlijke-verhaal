# Het Eerlijke Verhaal — website

Gewone HTML-bestanden, geen installatie nodig. Zet de hele map online. `index.html` is de home.

## Pagina's

| Bestand | Pagina |
|---|---|
| index.html | Home |
| vacatures.html | Vacature-overzicht |
| vacatures-leeg.html | Vacature-overzicht zonder vacatures (gebruik deze zolang er niks open staat) |
| vacature-voorbeeld.html | Voorbeeld van een vacaturepagina in het vaste format |
| voor-bedrijven.html | Voor bedrijven |
| voor-kandidaten.html | Voor kandidaten |
| cases.html | Cases |
| over.html | Over |
| reageren.html | Reageerformulier |
| verstuurd.html | Bevestiging na reageren |
| 404.html | Pagina niet gevonden |
| img/ | Foto's (Unsplash, gratis te gebruiken) |

## Engelse versie

De map `en/` bevat dezelfde pagina's in Brits Engels (heteerlijkeverhaal.com/en/). Het vlaggetje rechtsboven wisselt tussen de twee talen, op dezelfde pagina. Zet de map `en/` mee online. Plekken die je invult, staan in het Engels als `[NUMBER]`, `[email address]`, `[Street and number]`: vervang die ook in `en/`.

## Koppeling met Backstage

- Vacatures komen live uit Backstage, via het Google Apps Script. Reageert dat niet binnen 4 seconden, dan gebruikt de site `vacatures.json` uit de repository als reserve.
- De formulieren (Reageren, Voor bedrijven, Over) gaan naar hetzelfde script. Ze verschijnen vanzelf op 1 januari 2027. Vooraf testen: zet `?formulier=test` achter de link, bijvoorbeeld `voor-bedrijven.html?formulier=test`. Een testbericht komt echt in Backstage terecht.

## Beveiliging

Elke pagina heeft een beveiligingsregel (Content-Security-Policy) die alleen scripts toelaat waarvan de inhoud precies bekend is. Pas je zelf iets aan binnen een `<script>`-blok, bijvoorbeeld het telefoonnummer, dan blokkeert de browser dat script en werken vacatures en het reageerformulier niet meer. Laat zulke wijzigingen via een nieuwe build lopen. Tekst buiten de scripts kun je wel zelf aanpassen.

## Invullen voor je live gaat

Zoek in alle bestanden op `[` om alle open plekken te vinden.

- **Contact:** WhatsApp-, bel- en mailknoppen staan nu op een voorbeeldnummer en -adres. Zoek en vervang:
  - `31600000000` → je eigen nummer, zonder 0 en met 31 ervoor (zowel `wa.me/` als `tel:+`)
  - `info@heteerlijkeverhaal.com` → je eigen mailadres
  - `06-[NUMMER]`, `[Straat en huisnummer]`, `[Postcode]`, `[e-mailadres]`, `KvK [NUMMER]`, `Btw [NUMMER]`
- **LinkedIn-link** in de onderbalk: staat nu op `#`.
- **Afspraakscore (home):** het taartdiagram staat op 92% voorbeelddata. Haal de sectie weg of vul echte cijfers in.
- **Quotes en cases:** citaten van opdrachtgevers en kandidaten zijn nog leeg. Vraag eerst toestemming om bedrijfsnamen te noemen.
- **Vacatures:** de drie vacatures zijn voorbeelden. Gebruik `vacatures-leeg.html` als `vacatures.html` zolang er geen echte vacatures zijn.
- **Fotoplekken:** de headshots en de foto op Over zijn nog grijze vlakken met een omschrijving.
- **Privacyverklaring, algemene voorwaarden en cookies:** links staan op `#`. Die pagina's bestaan nog niet. De privacyverklaring is nodig voordat het formulier live gaat.

## Wat nog niet werkt

- **Het reageerformulier verstuurt niets.** Koppel het aan een formulierdienst van je hosting, of laat mensen voorlopig via WhatsApp reageren.
- **Filters op de vacaturepagina** (sector, regio) zijn alleen nog vormgeving.
- **Vacatures uit Backstage** worden nog niet automatisch geplaatst. Ook de gegevens voor Google for Jobs zitten er nog niet in.
