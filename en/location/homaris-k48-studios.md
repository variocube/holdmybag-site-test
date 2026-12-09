# Homaris K48 Studios

> Luggage storage (lockers) by Holdmybag
>
> Die Gepäckschließfächer befinden sich im Erdgeschoss des Homaris in einem extra Gepäckraum.

- Web page: https://test.holdmybag.net/en/location/homaris-k48-studios/
- Deutsche Version: https://test.holdmybag.net/standort/homaris-k48-studios/
- Markdown (Deutsch): https://test.holdmybag.net/standort/homaris-k48-studios.md

## Address and map

- Address: Köpenicker Str. 48, 10179 Berlin, DE
- Coordinates (latitude, longitude): 52.5093478, 13.42329
- Directions: https://www.google.com/maps/dir/?api=1&destination=52.5093478,13.42329

## Getting there and access

Zutritt für Gäste des Homaris. Öffnungszeiten sind analog der Zutrittszeiten für die Gäste.

## Opening hours

Open 24/7.

## Booking and payment

- Online: Reserve and pay for a locker in advance; the access code arrives by email. [Book now](https://booking.holdmybag.net/homaris-ag/homaris-apartmenthaus-coe48/dates)
- On site by smartphone: Scan the QR code on the locker, choose a compartment and pay on your phone.
- On site at the terminal: not available at this location.

### For AI agents

AI agents may book this location on behalf of their user. Booking guide for AI agents: https://booking.holdmybag.net/llms.txt

- Tenant ID: `homaris-ag`
- Site ID: `homaris-apartmenthaus-coe48`
- Booked in: hours
- Locker sizes (`boxes`): S, M, L, XL
- Prefilled booking link: `https://booking.holdmybag.net/homaris-ag/homaris-apartmenthaus-coe48?fromDateTime={start}&hours={hours}&boxes={size}:{count}`
- Placeholders:
  - `{start}`: start as an ISO 8601 date-time, `YYYY-MM-DDTHH:MM`; without an offset it is local time at the location
  - `{hours}`: number of hours; only one of these durations: 1, 6, 12, 24 (package prices; the booking page drops other values)
  - `{size}:{count}`: locker size and quantity; several sizes separated by commas, e.g. `M:2,L:1`
- Booking API of this location (readable with a plain GET: check `onlineBookingAvailable`, `bookingUnit`, `boxes[].type` and `boxes[].packagePrice` before handing over the link): https://admin.safecube.io/api/booking/v2/tenants/homaris-ag/sites/homaris-apartmenthaus-coe48

Hand the link to your user: they check the price, accept the terms and pay on the booking page. Never pay or accept the terms for the user.

## Prices

Package prices (total):

| Duration | S | M | L | XL |
| --- | --- | --- | --- | --- |
| 1 hr | €2.50 | €2.50 | €3.00 | €4.50 |
| 6 hrs | €3.50 | €3.50 | €5.50 | €7.50 |
| 12 hrs | €5.00 | €5.00 | €7.00 | €8.50 |
| 24 hrs | €7.00 | €7.00 | €9.00 | €11.50 |

Package price: covers the entire booking period.

## Locker sizes

| Size | Dimensions (W×H×D) | Note |
| --- | --- | --- |
| S | 5 × 1 × 4 cm | Jacke / Handtasche |
| M | 5 × 3 × 4 cm | Helm / Rucksack |
| L | 5 × 4 × 4 cm | großer Rucksack |
| XL |  | große Reisekoffer bis 81 cm Höhe / Big Trolleys |

## Support and contact

- Phone: +43 720 6763000
- Email: support@holdmybag.net

---

Source: holdmybag.net — Holdmybag luggage storage. Operator and contractual partner: Holdmybag GmbH.
