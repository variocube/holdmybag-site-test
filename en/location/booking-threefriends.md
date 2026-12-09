# HeyMi Apartments Mondscheingasse

> Luggage storage (lockers) by Holdmybag
>
> Die Gepäckschließfächer (Luggage Locker) befinden sich im Untergeschoss der Heymi Appartments Mondscheingasse.

- Web page: https://test.holdmybag.net/en/location/booking-threefriends/
- Deutsche Version: https://test.holdmybag.net/standort/booking-threefriends/
- Markdown (Deutsch): https://test.holdmybag.net/standort/booking-threefriends.md

## Address and map

- Address: Mondscheingasse 16, 1070 Wien, AT
- Coordinates (latitude, longitude): 48.2012334, 16.3500876
- Directions: https://www.google.com/maps/dir/?api=1&destination=48.2012334,16.3500876

## Getting there and access

Zugang über den Eingang zum Apartment Haus (Haupteingang) von der Mondescheingasse aus. Dann auf der Treppe in das Untergeschoss.

## Opening hours

Open 24/7.

## Booking and payment

- Online: Reserve and pay for a locker in advance; the access code arrives by email. [Book now](https://booking.holdmybag.net/three-friends/heymi-apartments/dates)
- On site by smartphone: Scan the QR code on the locker, choose a compartment and pay on your phone. Payment methods: Card, Apple Pay, Google Pay, PayPal.
- On site at the terminal: Choose a compartment on the screen and pay by card or contactless at the terminal. Payment methods: Card, Apple Pay, Google Pay.

### For AI agents

AI agents may book this location on behalf of their user. Booking guide for AI agents: https://booking.holdmybag.net/llms.txt

- Tenant ID: `three-friends`
- Site ID: `heymi-apartments`
- Booked in: hours
- Locker sizes (`boxes`): S, M, L, XL, XXL
- Prefilled booking link: `https://booking.holdmybag.net/three-friends/heymi-apartments?fromDateTime={start}&hours={hours}&boxes={size}:{count}`
- Placeholders:
  - `{start}`: start as an ISO 8601 date-time, `YYYY-MM-DDTHH:MM`; without an offset it is local time at the location
  - `{hours}`: number of hours; only one of these durations: 3, 6, 12 (package prices; the booking page drops other values)
  - `{size}:{count}`: locker size and quantity; several sizes separated by commas, e.g. `M:2,L:1`
- Booking API of this location (readable with a plain GET: check `onlineBookingAvailable`, `bookingUnit`, `boxes[].type` and `boxes[].packagePrice` before handing over the link): https://admin.safecube.io/api/booking/v2/tenants/three-friends/sites/heymi-apartments

Hand the link to your user: they check the price, accept the terms and pay on the booking page. Never pay or accept the terms for the user.

## Prices

Package prices (total):

| Duration | S | M | L | XL | XXL |
| --- | --- | --- | --- | --- | --- |
| 3 hrs | €2.00 | €3.00 | €3.50 | €4.00 | €6.00 |
| 6 hrs | €4.00 | €5.00 | €6.00 | €7.00 | €10.00 |
| 12 hrs | €6.00 | €8.00 | €9.00 | €10.00 | €12.00 |

Package price: covers the entire booking period.

## Locker sizes

| Size | Dimensions (W×H×D) | Note |
| --- | --- | --- |
| S | 46 × 13 × 45 cm | Jacke / Handtasche |
| M | 46 × 28 × 45 cm | Helm / Rucksack |
| L | 46 × 43 × 45 cm | großer Rucksack |
| XL | 46 × 58 × 45 cm | mittelgroßer Trolley bis 23” / 58cm Höhe |
| XXL | 46 × 73 × 45 cm | großer Trolley bis 28” / 71cm Höhe |

## Amenities

- 24/7 access
- Covered
- Wi-Fi

## Support and contact

- Phone: +43 1 310 23 29
- Email: support@holdmybag.net

---

Source: holdmybag.net — Holdmybag luggage storage. Operator and contractual partner: Holdmybag GmbH.
