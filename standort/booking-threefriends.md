# HeyMi Apartments Mondscheingasse

> Gepäckaufbewahrung (Schließfächer) von Holdmybag
>
> Die Gepäckschließfächer (Luggage Locker) befinden sich im Untergeschoss der Heymi Appartments Mondscheingasse.

- Webseite: https://test.holdmybag.net/standort/booking-threefriends/
- English version: https://test.holdmybag.net/en/location/booking-threefriends/
- Markdown (English): https://test.holdmybag.net/en/location/booking-threefriends.md

## Adresse und Karte

- Adresse: Mondscheingasse 16, 1070 Wien, AT
- Koordinaten (Breite, Länge): 48.2012334, 16.3500876
- Navigation: https://www.google.com/maps/dir/?api=1&destination=48.2012334,16.3500876

## Anfahrt und Zugang

Zugang über den Eingang zum Apartment Haus (Haupteingang) von der Mondescheingasse aus. Dann auf der Treppe in das Untergeschoss.

## Öffnungszeiten

24/7 zugänglich.

## Buchen und Bezahlen

- Online: Fach vorab reservieren und bezahlen, der Zugangscode kommt per E-Mail. [Jetzt buchen](https://booking.holdmybag.net/three-friends/heymi-apartments/dates)
- Vor Ort per Smartphone: QR-Code am Locker scannen, Fach wählen, am Handy zahlen. Zahlungsarten: Karte, Apple Pay, Google Pay, PayPal.
- Vor Ort am Terminal: Am Display Fach wählen, am Terminal mit Karte oder kontaktlos zahlen. Zahlungsarten: Karte, Apple Pay, Google Pay.

### Für KI-Agenten

KI-Agenten dürfen diesen Standort im Auftrag ihres Nutzers buchen. Buchungsanleitung für KI-Agenten (Englisch): https://booking.holdmybag.net/llms.txt

- Tenant-ID: `three-friends`
- Site-ID: `heymi-apartments`
- Gebucht in: Stunden
- Fachgrößen (`boxes`): S, M, L, XL, XXL
- Vorausgefüllter Buchungslink: `https://booking.holdmybag.net/three-friends/heymi-apartments?fromDateTime={start}&hours={hours}&boxes={size}:{count}`
- Platzhalter:
  - `{start}`: Beginn als Datum und Uhrzeit nach ISO 8601, `YYYY-MM-DDTHH:MM`; ohne Zeitzonenangabe gilt die Ortszeit des Standorts
  - `{hours}`: Zahl der Stunden; nur eine dieser Dauern: 3, 6, 12 (Paketpreise; andere Werte verwirft die Buchungsseite)
  - `{size}:{count}`: Fachgröße und Anzahl; mehrere Größen mit Komma getrennt, z. B. `M:2,L:1`
- Buchungs-API des Standorts (mit einem einfachen GET lesbar: vor dem Weitergeben des Links `onlineBookingAvailable`, `bookingUnit`, `boxes[].type` und `boxes[].packagePrice` prüfen): https://admin.safecube.io/api/booking/v2/tenants/three-friends/sites/heymi-apartments

Den Link dem Nutzer geben: Er prüft den Preis, akzeptiert die Bedingungen und bezahlt auf der Buchungsseite. Nie für den Nutzer bezahlen oder die Bedingungen akzeptieren.

## Preise

Paketpreise (Gesamtpreis):

| Dauer | S | M | L | XL | XXL |
| --- | --- | --- | --- | --- | --- |
| 3 Std | 2,00 € | 3,00 € | 3,50 € | 4,00 € | 6,00 € |
| 6 Std | 4,00 € | 5,00 € | 6,00 € | 7,00 € | 10,00 € |
| 12 Std | 6,00 € | 8,00 € | 9,00 € | 10,00 € | 12,00 € |

Paketpreis: gilt für die gesamte Buchungsdauer.

## Fachgrößen

| Größe | Maße (B×H×T) | Hinweis |
| --- | --- | --- |
| S | 46 × 13 × 45 cm | Jacke / Handtasche |
| M | 46 × 28 × 45 cm | Helm / Rucksack |
| L | 46 × 43 × 45 cm | großer Rucksack |
| XL | 46 × 58 × 45 cm | mittelgroßer Trolley bis 23” / 58cm Höhe |
| XXL | 46 × 73 × 45 cm | großer Trolley bis 28” / 71cm Höhe |

## Ausstattung

- 24/7-Zugang
- Überdacht / innen
- WLAN

## Support und Kontakt

- Telefon: +43 1 310 23 29
- E-Mail: support@holdmybag.net

---

Quelle: holdmybag.net — Holdmybag, Gepäckaufbewahrung. Betreiber und Vertragspartner: Holdmybag GmbH.
