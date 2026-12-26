---
title: "Worked example: book a vacation"
linkTitle: Worked example
description: Search accommodation, find a flight and book both, across two bundled mocks.
group: Mocking
weight: 20
---

A travel agency has a party of eight who want a week in Spain in September. The two bundled travel mocks cover the whole flow.

## 1. Where can they go?


```bash
curl 'http://localhost:4000/mocks/accommodations/destinations?country=Spain'
# Barcelona (BCN), Palma de Mallorca (PMI)
```

## 2. What sleeps eight in Barcelona?


```bash
curl 'http://localhost:4000/mocks/accommodations/properties?city=Barcelona&maxGuests_gte=8'
# Barceloneta Beach House — 8 guests, 7 beds, 480 EUR/night
```

## 3. Is it free, and what does that week cost?


```bash
curl 'http://localhost:4000/mocks/accommodations/properties/prop-barceloneta-house/availability?available=true&from_gte=2026-09-08&_limit=4'
# 2026-09-08 → 2026-09-15 | 480 EUR | min 7 nights
```

## 4. How do they get there?

The destination's `airportCode` is `BCN`, which is an airport in the other mock:

```bash
curl 'http://localhost:4000/mocks/flightbooking/flights?origin=HAM&destination=BCN&departureDate=2026-09-05&seatsAvailable_gte=8&_sort=priceEur'
# EW7412 Eurowings | 07:15 → 09:50 | 129 EUR | 45 seats
```

## 5. Book both


```bash
curl -X POST http://localhost:4000/mocks/accommodations/bookings \
  -H 'content-type: application/json' \
  -d '{"propertyId":"prop-barceloneta-house","guestName":"Alex Sample","guests":8,
       "checkIn":"2026-09-08","checkOut":"2026-09-15","nights":7,"totalEur":3445,"status":"confirmed"}'

curl -X POST http://localhost:4000/mocks/flightbooking/bookings \
  -H 'content-type: application/json' \
  -d '{"flightId":"flt-EW7412-20260905","bookingReference":"AG9XK2","passengerName":"Alex Sample",
       "passengers":8,"cabin":"economy","totalEur":1032,"status":"ticketed"}'
```

Both bookings are immediately visible through their relations — `/mocks/flightbooking/flights/flt-EW7412-20260905/bookings` and `/mocks/accommodations/properties/prop-barceloneta-house/bookings` — and both are forgotten again after `LEYWN_MOCK_ENTRY_TTL_SECONDS`, so the demo resets itself for the next run.
