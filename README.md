# Zesty

A restaurant review prototype with a React frontend, an Express REST API and PostgreSQL. Users can create and manage restaurant listings, view ratings and add reviews.

## Architecture

The React client calls the Express API under `/api/v1/restaurants`. Express uses parameterized PostgreSQL queries for writes and joins restaurants with review counts and average ratings for list and detail views.

## Run with synthetic data

Create an isolated PostgreSQL database. The repository does not include a SQL migration. The minimal development schema below is derived from the API queries.

```sql
CREATE TABLE restaurants (
    id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL,
    location text NOT NULL,
    price_range integer NOT NULL
);

CREATE TABLE reviews (
    id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    restaurant_id integer NOT NULL REFERENCES restaurants(id) ON DELETE CASCADE,
    name text NOT NULL,
    review text NOT NULL,
    rating integer NOT NULL CHECK (rating BETWEEN 1 AND 5)
);
```

In a local checkout, configure `server/.env` with `PORT=3000` and the `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and `PGPASSWORD` for the disposable database. Use newly chosen development credentials. The server needs port 3000 for the hardcoded client base URL.

In `server/`, install dependencies and start the API with `npm ci` followed by `node server.js`. In `client/`, run `npm ci` followed by `npm start`. Accept a different client port when the development server detects that the API is using port 3000.

## Review checklist

Create a fictional restaurant, add a synthetic review, and verify that the average rating and review count appear. Try updating and deleting the restaurant as a final local smoke test.

This prototype has no authentication, migration runner or verified CI. The server’s default `npm test` command is a placeholder. Reconcile the existing tracked environment file and committed dependency assets before using the repository as a public demo.
