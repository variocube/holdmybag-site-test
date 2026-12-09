# Radisson Blu Hotel & Conference Centre, Salzburg

> Luggage storage (lockers) by Holdmybag
>
> The Radisson Blu Hotel is located right next to the main train station in Salzburg. The luggage locker is inside the hotel; access is via the lobby or the parking garage.

- Web page: https://test.holdmybag.net/en/location/wyndham-grand-salzburg-conference-centre-hotel/
- Deutsche Version: https://test.holdmybag.net/standort/wyndham-grand-salzburg-conference-centre-hotel/
- Markdown (Deutsch): https://test.holdmybag.net/standort/wyndham-grand-salzburg-conference-centre-hotel.md

## Address and map

- Address: Fanny-von-Lehnert-Straße 7, 5020 Salzburg
- Coordinates (latitude, longitude): 47.8152675, 13.0437085
- Directions: https://www.google.com/maps/dir/?api=1&destination=47.8152675,13.0437085

## Getting there and access

Access is via the hotel's main entrance and the parking garage. Luggage lockers are located in the stairwell. Operating hours correspond to the hotel's opening hours.

## Opening hours

Open 24/7.

## Booking and payment

- Online: Reserve and pay for a locker in advance; the access code arrives by email. [Book now](https://booking.holdmybag.net/wyndham-salzburg/wyndham-hotel-salzburg/dates)
- On site by smartphone: Scan the QR code on the locker, choose a compartment and pay on your phone. Payment methods: Card, Apple Pay, Google Pay, PayPal.
- On site at the terminal: Choose a compartment on the screen and pay by card or contactless at the terminal. Payment methods: Card, Apple Pay, Google Pay.

### For AI agents

AI agents may book this location on behalf of their user. Booking guide for AI agents: https://booking.holdmybag.net/llms.txt

- Tenant ID: `wyndham-salzburg`
- Site ID: `wyndham-hotel-salzburg`
- Booked in: hours
- Locker sizes (`boxes`): S, M, L
- Prefilled booking link: `https://booking.holdmybag.net/wyndham-salzburg/wyndham-hotel-salzburg?fromDateTime={start}&hours={hours}&boxes={size}:{count}`
- Placeholders:
  - `{start}`: start as an ISO 8601 date-time, `YYYY-MM-DDTHH:MM`; without an offset it is local time at the location
  - `{hours}`: number of hours; only one of these durations: 1, 6, 12, 24 (package prices; the booking page drops other values)
  - `{size}:{count}`: locker size and quantity; several sizes separated by commas, e.g. `M:2,L:1`
- Booking API of this location (readable with a plain GET: check `onlineBookingAvailable`, `bookingUnit`, `boxes[].type` and `boxes[].packagePrice` before handing over the link): https://admin.safecube.io/api/booking/v2/tenants/wyndham-salzburg/sites/wyndham-hotel-salzburg

Hand the link to your user: they check the price, accept the terms and pay on the booking page. Never pay or accept the terms for the user.

## Prices

Package prices (total):

| Duration | S | M | L |
| --- | --- | --- | --- |
| 1 hr | €2.50 | €3.50 | €4.50 |
| 6 hrs | €4.50 | €5.50 | €6.50 |
| 12 hrs | €5.50 | €7.50 | €9.50 |
| 24 hrs | €7.50 | €9.50 | €12.50 |

Package price: covers the entire booking period.

## Locker sizes

| Size | Dimensions (W×H×D) | Note |
| --- | --- | --- |
| S | 46 × 28 × 45 cm |  |
| M | 46 × 43 × 45 cm |  |
| L | 46 × 88 × 45 cm |  |

## Amenities

- 24/7 access
- Lighting
- Covered

## Support and contact

- Phone: +43 662 46 88 0
- Email: support@holdmybag.net
- Website: https://www.gchhotelgroup.com/de/hotel/radisson-blu-hotel-conference-centre-salzburg?gad_source=1&gad_campaignid=1330991487&gbraid=0AAAAADxUAX4U0RG021jFkogrl-jkTt_zH&gclid=Cj0KCQjwkt_UBhDMARIsALpnOAzN9osWIOlqzeWuBjYXOeXpn0QunLtOv_dOIqinTwftffeArlvCMvIaAibMEALw_wcB

---

Source: holdmybag.net — Holdmybag luggage storage. Operator and contractual partner: Holdmybag GmbH.
