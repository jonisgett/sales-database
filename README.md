# Sales Database

Python SQLite database for storing and querying sales data.

## Setup

1. Create virtual environment: `python -m venv venv`
2. Activate: `source venv/bin/activate`
3. Install dependencies: `pip install -r requirements.txt`

## Usage
```bash
python src/database_builder.py
```

## Database Schema

- **customers**: customer_id, customer_name, first_seen_date
- **products**: product_id, product_name, category
- **orders**: order_id, customer_id, product_id, quantity, unit_price, total_amount, order_date