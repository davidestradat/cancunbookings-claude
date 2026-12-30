# CancunBookings

Private transfers between the airports, hotels and towns of Cancun and the Riviera Maya. Ask Claude about your trip and get the current price and a link to our booking page with the trip filled in, and your details too if you want.

## What you can ask

- "How much is a private transfer from Cancun airport to Hotel Xcaret Mexico for 2 adults and 1 child?"
- "I land in Cancun on March 14 at 2:30 pm and fly home on March 21. Get me a round trip to Playa del Carmen for 4 people."
- "Fill in the booking page for me: Ana Perez, ana@example.com, flight AA1234."
- "Where does my driver wait at Terminal 3, and what happens if my flight is late?"

## What is inside

- **A connector** to `https://cancunbookings.com/mcp`, with five tools. Four only read: find a place, get a price, get a booking link, and read the pickup and cancellation rules. One, `prepare_booking`, saves the details you give it and returns a private booking page with them filled in. No account or key is needed.
- **A skill**, `plan-transfer`, that tells Claude how to use them.

The plugin runs no code on your computer. It cannot book, charge, or open an existing reservation: you check everything and pay on cancunbookings.com.

## Install in Claude Code

```
/plugin install cancunbookings --marketplace davidestradat/cancunbookings-claude
```

## Privacy

For a price, Claude sends us only the trip: places, dates, times and number of passengers. We use it to answer and do not save it. If you ask Claude to fill in the booking page, it also sends the name, contact, flights and requests you give it, and we save them to prepare your page. Anyone with the link to that page can see them, so keep it private. Never write card details in the chat. See our [privacy policy](https://cancunbookings.com/privacy) and [terms](https://cancunbookings.com/terms).

## Help

[How it works](https://cancunbookings.com/claude) · bookings@cancunbookings.com
