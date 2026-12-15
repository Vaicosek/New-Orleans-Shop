# New Orleans Shop

A Discord bot and a website for a shop in a Minecraft community. The currency is gold ingots. It is game money: nothing here can be bought, sold or paid out for real money.

## What it does

- Shop with a catalogue, stock, orders and restock alerts
- Wallets with a full history of every payment
- Auctions, land, loans, bonds and a loyalty programme
- Small betting games with play money, in Discord only. Players can check afterwards that a result was fair

## How it's built

- `core/`: the rules, the money and the database (SQLite)
- `bot/`: Discord commands and panels
- `web/`: the website and Discord login
- `tests/`: 26 test files

Two rules hold everywhere. Money is always a whole number. The website never touches the betting part, and a test checks that.

## Run it

```
pip install -r requirements.txt
cp .env.example .env
python run_all.py
```

Fill in `.env` first. The bot won't start until you set your own `NOLA_GAME_SEED_SECRET`.

Run the tests with `python run_tests.py`.

I set the rules and tested it. AI helped me write the code. The plan it was built from is in `CONTRACT.md`.
