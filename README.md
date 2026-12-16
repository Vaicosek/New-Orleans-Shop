# New Orleans Shop

An online shop for a virtual community: a website and a Discord bot. It uses virtual currency only. Nothing here can be bought, sold or paid out for real money.

## What it does

- Shop with a catalogue, stock, orders and restock alerts
- Wallets with a full history of every payment
- Auctions, land, loans, bonds and a loyalty programme
- Chance-based mini-games with virtual currency, in Discord only. Users can verify afterwards that a result was fair

## How it's built

- `core/`: the rules, the money and the database (SQLite)
- `bot/`: Discord commands and panels
- `web/`: the website and Discord login
- `tests/`: 26 test files

Two rules hold everywhere. Money is always a whole number. The website is fully separated from the mini-games, and a test checks that.

## Run it

```
pip install -r requirements.txt
cp .env.example .env
python run_all.py
```

Fill in `.env` first. The bot won't start until you set your own `NOLA_GAME_SEED_SECRET`.

Run the tests with `python run_tests.py`.

Requirements, business rules and testing are mine. The code was developed with AI agents, based on the specification in `CONTRACT.md`.
