# Restful-Booker API Tests

Automated API test suite for the [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html) API, built with **Postman** and run from the command line with **Newman**.

## What this suite tests

The collection runs the full booking lifecycle in order. It chains values between requests: the auth token and the new booking ID are saved to collection variables and reused by later requests.

| # | Request | Method | Checks |
|---|---------|--------|--------|
| 0 | Health check | `GET /ping` | Returns `201` |
| 1 | Create auth token | `POST /auth` | Returns `200` with a non-empty token, saved for later requests |
| 2 | Create booking | `POST /booking` | Returns `200`, a numeric `bookingid` and the data that was sent |
| 3 | Get booking IDs | `GET /booking` | Returns a non-empty array of objects with `bookingid` |
| 3b | Filter bookings by name | `GET /booking?firstname=&lastname=` | The results include the booking just created |
| 4 | Get booking by ID | `GET /booking/{id}` | Returns the stored booking data |
| 5 | Full update | `PUT /booking/{id}` | Fields are updated (requires token) |
| 6 | Partial update | `PATCH /booking/{id}` | Only the fields sent change; the others stay the same |
| 7 | Delete booking | `DELETE /booking/{id}` | Returns `201` |

### Negative tests

| # | Scenario | Expected |
|---|----------|----------|
| 8 | Get a booking after it was deleted | `404 Not Found` |
| 9 | Update a booking without a token | `403 Forbidden` |
| 10 | Authenticate with invalid credentials | `200` with `reason: "Bad credentials"` (this is how the API reports a failed login) |

**Total:** 12 requests, 21 assertions.

## Requirements

- [Node.js](https://nodejs.org/) 18 or later
- Or [Postman](https://www.postman.com/downloads/), to run the collection from its interface

## Run the tests

```bash
git clone https://github.com/ClaudiaFigueroa546/restful-booker-api-tests.git
cd restful-booker-api-tests
npm install
npm test
```

To also create an HTML report in `reports/report.html`:

```bash
npm run test:report
```

To run it without installing anything:

```bash
npx newman run Restful-Booker.postman_collection.json
```

### Run it in Postman

1. Open Postman and select **Import**.
2. Choose `Restful-Booker.postman_collection.json`.
3. Open the collection and select **Run**.

## Configuration

The collection sets all of its variables itself, so you don't need a separate environment file:

| Variable | Default | Description |
|----------|---------|-------------|
| `baseUrl` | `https://restful-booker.herokuapp.com` | API base URL |
| `token` | *(empty)* | Set by request 1 |
| `bookingId` | *(empty)* | Set by request 2 |

The credentials in the auth request (`admin` / `password123`) are the public demo credentials from the Restful-Booker documentation.

## Notes

- Restful-Booker is a public practice API that resets regularly, so its data is temporary.
- Run the requests in order, because later requests use values saved by earlier ones.
