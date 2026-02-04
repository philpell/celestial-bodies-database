# Celestial Bodies Database

This project is part of the **freeCodeCamp Relational Database Certification**.

It contains a PostgreSQL database that models celestial bodies in the universe, including galaxies, stars, planets, moons, and related relationships.

## Project Files

- `universe.sql` — A PostgreSQL dump of the database, including:
  - Database creation
  - Table definitions
  - Primary and foreign keys
  - Data inserts

## Database Structure

The database includes the following tables:

- **galaxy**
- **star**
- **planet**
- **moon**
- **element** 

Each table uses appropriate data types and constraints, and relationships are implemented using foreign keys.

## How to Use

To recreate the database locally:

```bash
psql -U postgres < universe.sql
