---
name: plan-transfer
description: Price a private transfer in Cancun or the Riviera Maya with CancunBookings and get the link to book it, with the traveler's details filled in if they want. Use when the user asks for a ride between Cancun or Tulum airport, a hotel or a town in the area, or asks how a CancunBookings pickup, delay or cancellation works.
---

# Plan a transfer with CancunBookings

The `cancunbookings` connector gives prices, booking links and travel rules, and can fill in the booking page. It cannot book, charge, or open an existing reservation.

## Price a trip

1. Work out the trip from what the user already said: pickup, drop-off, one way or round trip, adults and children. Ask only for what is missing, in one message.
2. If they say only "the airport", ask whether it is Cancun (CUN) or Tulum (TQO).
3. Call `get_transfer_price`. The answer names the places it matched. If the match is not the hotel the user meant, look at `other_matches` or call `search_places`, then price it again.
4. Give the total in the currency the user uses (US dollars or Mexican pesos). It is for the whole group in a private vehicle, not per person.

If there is a discount or an included gift in the answer, report it as it comes. A gift is not a discount.

## Get the booking link

1. You also need the date, the return date for a round trip, and the exact hotel or address. A town alone is enough only for a price. For an address, write it as "street and number, town".
2. If the user wants to book, offer to fill in the page for them. Ask in one message for what is missing: name, email or phone, flight and time, and any request such as a baby seat. Only the email or the phone is needed; the page asks for the rest.
3. With those details, call `prepare_booking`. If the user prefers not to give them, call `get_booking_link`: it needs no personal details. Use `language: "es"` if the user writes in Spanish.
4. Share the link and say that the trip is not booked yet: the user checks it and pays on cancunbookings.com. A link from `prepare_booking` shows the traveler's details to anyone who opens it.

Use only details the user gave for this trip. Never ask for card details.

## Rules and existing bookings

- For the meeting point, delays, cancellations, child seats, pets or the islands, call `get_travel_info` and answer only what was asked.
- To change or cancel a booking, send the user to https://cancunbookings.com/manage-booking.
- If a trip has no online price, or for a special request, send them to https://cancunbookings.com/contact.
