<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>BukaRuang</h1>
  <p>Prototypes for booking meeting rooms at the Bukalapak office.</p>
</div>

## Install

It was made in Framer Classic, which has been retired, but the booking prototype still opens in a browser:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

## Use

| Prototype | What it shows |
| :-- | :-- |
| `Reservation.framer` | Today's schedule and the steps to book a room |
| `Room Display.framer` | A screen by the door that shows the current meeting |

> [!WARNING]
> Room Display writes sample data to a Firebase database every time it opens. Set your own Firebase project in its `app.coffee` first.

## Develop

Each prototype is in its own `app.coffee`. The screens come from Sketch and are in `imported`.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
