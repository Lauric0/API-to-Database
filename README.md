# API-to-Database

A Python script that pulls stock market data from the [Finnhub API](https://finnhub.io/) and stores it in a local PostgreSQL database.

## What it does

`load_data.py` works through a list of 100 stock symbols, 60 per run:

1. Creates the `stocks_data` and `stocks_candles` tables if they don't exist
2. Fetches the current quote for each symbol and inserts it into `stocks_data`
3. Requests 90 days of daily candles for each symbol, for `stocks_candles`
4. Saves its position in `progress.json`, so the next run picks up where it stopped

## Requirements

- Python 3

- PostgreSQL
- A [Finnhub API key](https://finnhub.io/register). Historical candles require a paid plan.

## Installation

```bash
git clone https://github.com/Lauric0/API-to-Database.git
cd API-to-Database

python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

If `psycopg2` fails to build, install `psycopg2-binary` instead.


## Configuration

Create the database:

```bash
createdb stocks
```

Then create a `.env` file in the project root:

```env
API_KEY=your_finnhub_api_key
DB_HOST=localhost
DB_PORT=5432
DB_NAME=stocks

DB_USER=your_username
DB_PASSWORD=your_password
```

`.env` is listed in `.gitignore`. Never commit it.

## Usage

Reset the saved progress before your first run:

```bash
rm progress.json               # Windows: del progress.json
python load_data.py            # symbols 1–60
python load_data.py            # symbols 61–100
```


Run the script from the project root, where it reads and writes `progress.json`.
Once all 100 symbols are processed, delete that file to start again.

Console messages are in French.

## Database schema

**`stocks_data`**: one row per symbol each time it is fetched

| Column | Type |
|---|---|
| `id` | `SERIAL`, primary key |
| `symbol` | `VARCHAR(10)` |
| `current_price` | `INTEGER` |
| `high_price` | `INTEGER` |
| `low_price` | `INTEGER` |

| `open_price` | `INTEGER` |
| `previous_close` | `INTEGER` |
| `fetched_at` | `TIMESTAMP`, defaults to now |

**`stocks_candles`**: one row per symbol and date

| Column | Type |
|---|---|
| `id` | `SERIAL`, primary key |
| `symbol` | `VARCHAR(10)` |
| `date` | `DATE` |
| `open_price` | `INTEGER` |
| `high_price` | `INTEGER` |
| `low_price` | `INTEGER` |
| `close_price` | `INTEGER` |
| `volume` | `BIGINT` |


`(symbol, date)` is unique.

## Known limitations

- Prices are stored as integers, so decimals are lost.
- Historical candle insertion currently fails because of a SQL typo.
- Progress advances even if some symbols fail.
- Some symbols, especially non-US listings, may not be available on the free Finnhub plan.
