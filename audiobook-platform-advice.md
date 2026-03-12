# Luisterboek Distributie Platform — Advies

## Context

Een klant wil een betaald luisterboek online verkopen. Vereisten:

- Klanten betalen en krijgen dan toegang tot het luisterboek
- Nice to have: inhoud kan niet zomaar worden doorgestuurd of gedeeld tussen gebruikers

---

## Zelf bouwen?

Een basis betaalmuur met streaming is **goed haalbaar** voor een ontwikkelaar (1–2 weken werk). Echte DRM (zoals Netflix gebruikt) is echter zeer complex en vereist licenties van Google, Apple en Microsoft — niet praktisch voor een klein project.

**Praktische alternatieven voor DRM:**
- Ondertekende, aflopende URL's (link werkt maar X minuten)
- Gebruikersgebonden tokens (geen gelijktijdige logins mogelijk)
- Server-side streaming (nooit het volledige bestand versturen)
- Audio-watermarking (verborgen identifier per aankoop om lekken te traceren)

| Aanpak | Inspanning | Kosten | Beschermingsniveau |
|---|---|---|---|
| Basis betaalmuur + streaming | Laag (1–2 weken) | Laag | Gemiddeld |
| + watermarking | Gemiddeld (+1 week) | Laag | Gemiddeld-hoog |
| Echte DRM | Zeer hoog | Hoog | Hoog |
| Soundwise gebruiken | Geen | $19–79/mnd | Hoog |

---

## Platform Opties

### Bandcamp

Primair een muziekplatform, maar ondersteunt ook audiobestanden.

**Land:** Verenigde Staten (eigendom van Songtradr sinds 2022)

**Kosten:**
- 15% commissie op digitale items (daalt naar 10% na $5.000 USD omzet)
- +4–6% betalingsverwerker
- **Totaal: ~19–21% per verkoop**

**Beperkingen:**
- Klanten kunnen het bestand downloaden (MP3/FLAC) — geen controle over verdere verspreiding
- Geen native DRM of streaming-only optie
- Geen luisterboek-specifieke functies (hoofdstukken, voortgang bijhouden)

**Conclusie:** Werkt als basisoplossing, maar biedt weinig bescherming tegen doorsturen.

---

### Gumroad

Een eenvoudig verkoopplatform voor digitale producten.

**Land:** Verenigde Staten (San Francisco)

**Kosten:**
- 10% + $0,50 per transactie (via eigen profiel/links)
- 30% als klant via de Gumroad marketplace ontdekt wordt
- **Totaal: ~10% + $0,50 per verkoop**

**Beperkingen:**
- Klanten ontvangen een downloadlink — bestand kan worden doorgestuurd
- Geen streaming-only optie

**Conclusie:** Eenvoudig in te stellen, lage kosten, maar geen inhoudsbeveiliging.

---

### Lemon Squeezy

Een platform voor digitale producten met merchant-of-record BTW-afhandeling.

**Land:** Verenigde Staten (opgericht 2019, remote team)

**Kosten:**
- 5% + $0,50 per transactie
- Geen maandelijkse kosten
- **Totaal: ~5% + $0,50 per verkoop**

**Voordelen:**
- Regelt BTW/belasting wereldwijd (merchant of record)
- Beveiligde, ondertekende downloadlinks (gelimiteerd)

**Beperkingen:**
- Nog steeds downloadgebaseerd — bestanden kunnen worden gedeeld na download

**Conclusie:** Beste prijs-per-verkoop voor een eenvoudige opzet zonder maandelijkse kosten.

---

### Payhip

Een flexibel platform voor digitale producten met gelaagde prijzen.

**Land:** Verenigd Koninkrijk (Londen)

**Kosten:**

| Plan | Maandelijkse kost | Transactiekosten | Betalingsverwerker | Effectief totaal |
|------|------------------|------------------|--------------------|------------------|
| Free | €0 | 5% | +~2,9% + $0,30 (Stripe/PayPal) | ~8% |
| Plus | $29/mnd | 2% | +~2,9% + $0,30 | ~5% |
| Pro | $99/mnd | 0% | +~2,9% + $0,30 | ~3% |

**Beperkingen:**
- Downloadgebaseerd — geen inhoudsbeveiliging

**Conclusie:** Pro-plan is interessant bij hoog volume; anders is Free of Plus voldoende.

---

### Soundwise

Een audio-specifiek platform voor podcasts, luisterboeken en audiocursussen.

**Land:** Verenigde Staten

**Kosten:**
- Betaalde plannen vanaf ~$19–79/maand (controleer soundwise.co voor actuele prijzen)

**Voordelen:**
- Klanten **streamen via app of browser** — geen downloadmogelijkheid
- Inhoud kan niet eenvoudig worden doorgestuurd of gedeeld
- Ingebouwde betaalmuur en toegangscontrole

**Conclusie:** Beste optie als inhoudsbeveiliging een prioriteit is. Het enige platform hier dat bestandsdeling by design voorkomt.

---

### Digistore24

Een all-in-one verkoopplatform voor digitale producten, opgericht in Duitsland.

**Land:** Duitsland / Ierland (Europese entiteit in Dublin)

**Kosten:**
- ~7,9% + €1 per verkoop (als merchant of record)
- Geen maandelijkse kosten
- **Totaal: ~7,9% + €1 per verkoop**

**Voordelen:**
- Volledig GDPR-compliant
- EU BTW wordt automatisch afgehandeld
- Europees bedrijf

**Beperkingen:**
- Meer gericht op info-producten en cursussen, niet specifiek op luisterboeken
- Geen content-beveiliging of streaming
- Interface voelt wat verouderd

**Conclusie:** Goede keuze als GDPR/Europese hosting een harde eis is, maar biedt geen audioboek-specifieke functies.

---

### SendOwl

Een platform voor digitale producten, opgericht in Londen.

**Land:** Verenigd Koninkrijk (Londen) — Europese roots, vergelijkbare privacywetgeving als GDPR

**Kosten:**
- **Geen commissie per verkoop**
- Vaste maandelijkse kost:

| Plan | Maandelijkse kost | Max. omzet/jaar |
|------|------------------|-----------------|
| Launch | $39/mnd | $10.000 |
| Grow | $87/mnd | $36.000 |
| Scale | $159/mnd | $100.000 |

**Voordelen:**
- **Streaming ingebouwd** — klanten kunnen direct in de browser luisteren
- **PDF-stamping / watermarking** — unieke koperidentificatie per download
- **Download-limieten** — stel in hoe vaak een bestand gedownload kan worden
- Geen commissie per verkoop → voordelig bij hogere volumes

**Beperkingen:**
- Niet puur EU (UK-based), maar vergelijkbare privacywetgeving
- Maandelijkse kost ook bij lage volumes

**Conclusie:** Sterkste Europese optie voor een luisterboek: streaming + watermarking zonder commissie per verkoop.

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

| Prioriteit | Aanbevolen platform |
|------------|---------------------|
| Laagste kosten, eenvoudige opzet | **Lemon Squeezy** |
| Inhoudsbeveiliging + Europese roots | **SendOwl** |
| Inhoudsbeveiliging, VS-platform | **Soundwise** |
| GDPR harde eis, Europees bedrijf | **Digistore24** |
| Hoog volume, laagste %-commissie | **Payhip Pro** |

Als de voornaamste zorg het voorkomen van doorsturen is, zijn **SendOwl** en **Soundwise** de enige platforms die dit by design aanpakken — via streaming en/of watermarking.

Als inhoudsbeveiliging minder kritisch is en eenvoud/kostprijs primeert, biedt **Lemon Squeezy** de beste deal zonder maandelijkse kosten en met de laagste commissie per transactie.
