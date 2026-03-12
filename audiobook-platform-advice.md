# Luisterboek Distributie Platform — Advies

## Context

Er is een luisterboek dat online verkocht moet worden. Wat moet het kunnen:

- Iemand betaalt, en kan dan het luisterboek beluisteren
- Liefst: mensen kunnen het luisterboek niet zomaar doorsturen naar vrienden

**Belangrijk:** Welke optie ook gekozen wordt, er is sowieso een eigen webpagina nodig. Die pagina presenteert het luisterboek en heeft een "Koop nu"-knop die doorlinkt naar het gekozen platform. Daar wordt dan de betaling afgehandeld.

Voor die pagina is hosting nodig. De goedkoopste opties:

| Optie | Kost hosting |
|---|---|
| GitHub Pages | Gratis |
| Netlify | Gratis |
| Hetzner VPS | €4,51/mnd |

Het domein is al gekocht. De hosting van de pagina is dus **gratis** via GitHub Pages of Netlify — je betaalt alleen de jaarlijkse vernieuwing van het domein (~€10/jaar).

---

## Zelf bouwen?

Het is ook mogelijk om een eigen website te bouwen in plaats van een bestaand platform te gebruiken. Dat geeft meer controle en is op termijn goedkoper, maar vraagt wel eenmalig wat tijd om op te zetten.

Echte kopieerbeveiliging (zoals Netflix gebruikt) is te complex voor een klein project. Maar er zijn goede alternatieven die het doorsturen moeilijk maken:
- De luisterlink verloopt automatisch na een paar minuten — een doorgestuurde link werkt dus niet meer
- Elke koper krijgt een eigen beveiligde toegang
- Het audiobestand wordt nooit volledig verstuurd, alleen stukje per stukje afgespeeld

### Tijdsinschatting

| Onderdeel | Tijd |
|---|---|
| Beheerdersomgeving (FilamentPHP) | 1 dag |
| Betaling integreren (Stripe) | ½ dag |
| Streaming + toegangscontrole | 1 dag |
| Server opzetten en live zetten | 1 dag |
| **Totaal** | **±3,5 dagen** |

### Maandelijkse kosten achteraf

| Wat | Kost |
|---|---|
| Server in Duitsland (Hetzner) | €4,51/mnd |
| SSL-certificaat (beveiliging website) | Gratis |
| Betaaldienst Stripe | ~3% per verkoop |
| Domeinnaam (optioneel) | ~€10/jaar |
| **Totaal** | **~€5–6/mnd + ~3% per verkoop** |

**Conclusie:** Zelf bouwen kost eenmalig ±3,5 dagen werk, daarna slechts ~€5/mnd. Interessant als er meer producten bijkomen of als volledige controle belangrijk is. Voor één luisterboek is een bestaand platform de snelste en eenvoudigste keuze.

---

## Platform Opties

### Bandcamp
🔗 [bandcamp.com](https://bandcamp.com)

Bandcamp is eigenlijk een platform voor muzikanten, maar je kan er ook audiobestanden op verkopen.

**Land:** Verenigde Staten

**Kosten:**
- Van elke verkoop gaat 15% naar Bandcamp (daalt naar 10% als je meer dan $5.000 verkoopt)
- De bank/betaaldienst rekent ook nog eens 4–6% aan
- **Dus per €10 verkoop houd je ±€8 over**

**Nadelen:**
- Kopers kunnen het bestand downloaden en daarna zomaar doorsturen
- Geen bescherming tegen delen
- Niet echt gemaakt voor luisterboeken

**Conclusie:** Werkt, maar is duur en biedt geen bescherming.

---

### Gumroad
🔗 [gumroad.com](https://gumroad.com)

Gumroad is een eenvoudig platform om digitale producten te verkopen — foto's, e-books, audio, ...

**Land:** Verenigde Staten

**Kosten:**
- Van elke verkoop gaat 10% + €0,50 naar Gumroad
- **Dus per €10 verkoop houd je ±€8,50 over**

**Nadelen:**
- Kopers krijgen een downloadlink en kunnen het bestand doorsturen
- Geen bescherming tegen delen

**Conclusie:** Heel eenvoudig in te stellen en goedkoper dan Bandcamp, maar nog steeds geen bescherming.

---

### Lemon Squeezy
🔗 [lemonsqueezy.com](https://www.lemonsqueezy.com)

Lemon Squeezy is vergelijkbaar met Gumroad maar goedkoper. Ze regelen ook automatisch de BTW — handig als je aan mensen in verschillende landen verkoopt.

**Land:** Verenigde Staten

**Kosten:**
- Van elke verkoop gaat 5% + €0,50 naar Lemon Squeezy
- Geen maandelijks abonnement
- **Dus per €10 verkoop houd je ±€9 over**

**Nadelen:**
- Kopers kunnen het bestand nog steeds downloaden en doorsturen

**Conclusie:** De goedkoopste optie zonder maandelijkse kost. Goed startpunt als beveiliging minder belangrijk is.

---

### Payhip
🔗 [payhip.com](https://payhip.com)

Payhip werkt gelijkaardig aan Lemon Squeezy, maar heeft drie prijsplannen. Hoe meer je betaalt per maand, hoe minder commissie ze aanrekenen per verkoop.

**Land:** Verenigd Koninkrijk (Londen)

**Kosten:**

| Plan | Maandelijkse kost | Commissie per verkoop | Per €10 verkoop houd je over |
|------|------------------|-----------------------|------------------------------|
| Gratis | €0 | 8% | ±€9,20 |
| Plus | $29/mnd | 5% | ±€9,50 |
| Pro | $99/mnd | 3% | ±€9,70 |

Het Pro-plan is alleen interessant als je heel veel verkoopt. Voor een enkel luisterboek volstaat het gratis plan.

**Nadelen:**
- Kopers kunnen het bestand downloaden en doorsturen

**Conclusie:** Goed alternatief voor Lemon Squeezy. Gratis plan is voldoende voor een klein volume.

---

### Soundwise
🔗 [soundwise.co](https://soundwise.co)

Soundwise is speciaal gemaakt voor luisterboeken en audiocursussen. Het grote verschil met de andere platforms: kopers kunnen het bestand **niet** downloaden. Ze kunnen alleen luisteren via de browser of de app — net zoals bij Spotify.

**Land:** Verenigde Staten

**Kosten:**
- Maandelijks abonnement van ~$19 tot $79 (afhankelijk van het plan)
- Controleer de actuele prijzen op hun website

**Voordelen:**
- Kopers kunnen het luisterboek **niet** downloaden of doorsturen
- Speciaal gemaakt voor audio — werkt meteen goed

**Conclusie:** De beste keuze als je wil vermijden dat mensen het luisterboek doorsturen. Nadeel is de maandelijkse kost.

---

### Digistore24
🔗 [digistore24.com](https://www.digistore24.com)

Digistore24 is een Duits platform voor digitale producten. Voordeel: het is een Europees bedrijf, wat beter is voor de privacywetgeving (GDPR).

**Land:** Duitsland / Ierland

**Kosten:**
- Van elke verkoop gaat ~7,9% + €1 naar Digistore24
- Geen maandelijks abonnement
- **Dus per €10 verkoop houd je ±€8,10 over**

**Voordelen:**
- Europees bedrijf — voldoet aan Europese privacyregels
- Regelt BTW automatisch

**Nadelen:**
- Meer gericht op cursussen en infoproducten, niet specifiek op luisterboeken
- Kopers kunnen het bestand nog steeds downloaden

**Conclusie:** Goede keuze als Europese privacyregels belangrijk zijn, maar geen extra beveiliging.

---

### SendOwl
🔗 [sendowl.com](https://www.sendowl.com)

SendOwl is opgericht in Londen en heeft een interessant verschil met de andere platforms: ze rekenen **geen commissie per verkoop**. In plaats daarvan betaal je een vast bedrag per maand. Ze ondersteunen ook streaming en kunnen een onzichtbaar watermerk in bestanden zetten zodat je kan traceren wie iets heeft doorgestuurd.

**Land:** Verenigd Koninkrijk

**Kosten:**

| Plan | Maandelijkse kost | Commissie per verkoop | Geschikt voor |
|------|------------------|-----------------------|---------------|
| Launch | $39/mnd | 0% | Tot $10.000/jaar omzet |
| Grow | $87/mnd | 0% | Tot $36.000/jaar omzet |
| Scale | $159/mnd | 0% | Tot $100.000/jaar omzet |

**Voordelen:**
- Klanten kunnen direct luisteren in de browser — geen download nodig
- Je kan instellen hoe vaak iemand een bestand mag downloaden
- Geen commissie per verkoop — bij veel verkopen voordeliger

**Nadelen:**
- Maandelijkse kost, ook als je weinig verkoopt

**Conclusie:** De sterkste optie met Europese roots: streaming + beveiliging zonder commissie per verkoop.

---

## Vergelijkingstabel

| Platform | Land | Maandelijkse kost | Commissie | Inhoudsbeveiliging |
|----------|------|------------------|-----------|-------------------|
| Bandcamp | VS | €0 | ~19–21% | Geen |
| Gumroad | VS | €0 | ~10% + $0,50 | Geen |
| Lemon Squeezy | VS | €0 | ~5% + $0,50 | Geen |
| Payhip (Free) | UK | €0 | ~8% | Geen |
| Payhip (Plus) | UK | $29 | ~5% | Geen |
| Payhip (Pro) | UK | $99 | ~3% | Geen |
| Digistore24 | DE/IE | €0 | ~7,9% + €1 | Geen |
| **SendOwl (Launch)** | **UK** | **$39** | **0%** | **Streaming + watermark** |
| Soundwise | VS | $19–79 | variabel | Ja (streaming only) |

---

## Aanbeveling

| Wat is het belangrijkst? | Kies dan voor |
|--------------------------|---------------|
| Zo goedkoop mogelijk, snel starten | **Lemon Squeezy** → [lemonsqueezy.com](https://www.lemonsqueezy.com) |
| Mensen kunnen het niet doorsturen | **Soundwise** → [soundwise.co](https://soundwise.co) |
| Europees bedrijf + streaming | **SendOwl** → [sendowl.com](https://www.sendowl.com) |
| Europees bedrijf, geen maandelijkse kost | **Digistore24** → [digistore24.com](https://www.digistore24.com) |

**Kort samengevat:**

- Wil je het **eenvoudig en goedkoop** houden? → kies **Lemon Squeezy**. Geen maandelijkse kost, lage commissie, snel ingesteld.
- Wil je zeker zijn dat mensen het luisterboek **niet kunnen doorsturen**? → kies **Soundwise**. Kopers kunnen alleen luisteren, niet downloaden.
- Wil je een **Europees platform met streaming**? → kies **SendOwl**.
