# Ecommerce API (FastAPI)

The start of an ecommerce backend in FastAPI. The user module is built. Products, cart, orders and auth are empty packages for now.

## Stack

FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations, and Argon2 password hashing through Passlib.

## Structure

Each feature is a package under `ecommerce/`. The user module shows the pattern:

| File | Responsibility |
| --- | --- |
| `router.py` | HTTP endpoints |
| `schema.py` | Pydantic request and response models |
| `services.py` | Business logic and queries |
| `validator.py` | Checks that need the database, such as duplicate emails |
| `models.py` | SQLAlchemy tables |
| `hashing.py` | Password hashing |

## Run it

The pinned dependencies are from early 2022, so use Python 3.9. You also need a PostgreSQL database named `ecommerce`.

```bash
git clone https://github.com/Kenny-Rogers/ecommerce-FastAPI.git
cd ecommerce-FastAPI
python3.9 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

alembic upgrade head
uvicorn main:app --reload
```

Interactive docs are at `http://127.0.0.1:8000/docs`.

Set these environment variables to change the database connection:

| Variable | Default |
| --- | --- |
| `DATABASE_USERNAME` | `postgres` |
| `DATABASE_PASSWORD` | `postgres` |
| `DATABASE_HOST` | `localhost` |
| `DATABASE_NAME` | `ecommerce` |

## Endpoints

| Method | Path | Action |
| --- | --- | --- |
| POST | `/user/` | Register a user |
| GET | `/user/` | List users |
| GET | `/user/{user_id}` | Get one user |
| DELETE | `/user/{user_id}` | Delete a user |

## Not included yet

Authentication on the endpoints, automated tests, and the product, cart and order modules.
