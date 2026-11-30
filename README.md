# big-bounce-frontend
Static booking + payment frontend (Authorize.Net; the retired pages are kept as checkout_payment.html and stripe_payment.html) (copied from ts-frontend). No build step, no npm deps.

Run: `npm start` (or `node server.js`) -> http://127.0.0.1:5502/events.html (use 127.0.0.1, not localhost: the backend CORS allows 127.0.0.1:5502/5500 and localhost:3000)
Tests: `npm test`

Flow: events.html -> booking.html?event_id=<uuid> -> authorizenet_payment.html?booking_id=<uuid>
index.html is the organizer/ticket page.

Config (no env vars): the backend defaults to https://146.190.141.95. Override per page with `?api=https://host`
(passed along between pages), or set `window.PAYMENT_API_BASE` in a script loaded before the page script.
The Authorize.Net public keys are returned by the backend's /api/v1/payments/authorizenet/config/; none is stored here.
Never put the Transaction Key or Signature Key in this repo.
Add-on listing is public; no token is needed.
