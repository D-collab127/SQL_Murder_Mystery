# SQL Murder Mystery — My Solution

My walkthrough of the [SQL Murder Mystery](https://mystery.knightlab.com/) puzzle, solved using SQLite.

## About This Repo

This is a personal project revisiting SQL Murder Mystery — the first project I ever did when learning SQL. Solving it again now was a fun way to see how much I've improved since then.

## Files

- [`sql-murder-mystery.db`](./sql-murder-mystery.db) — the original SQLite dataset, unmodified
- [`SQL_Murder_Mystery.ipynb`](./SQL_Murder_Mystery.ipynb) — my full query walkthrough and solution
- [`LICENSE`](./LICENSE) — original MIT license

> ⚠️ **Spoiler warning:** the notebook above contains my full solution, including the killer's identity. If you want to solve it yourself first, head to [mystery.knightlab.com](https://mystery.knightlab.com/) before opening it.

## Tools Used

- **SQLite** — the database engine (via the original `.db` file)
- **Google Colab** — for writing and running queries in a notebook
- **`ipython-sql` / `%%sql` magic** — to run SQL directly in notebook cells instead of wrapping every query in Python

## SQL Concepts Used

- `SELECT` with multiple `WHERE` conditions (`AND`, `LIKE` pattern matching)
- `JOIN` across multiple tables (`person`, `drivers_license`, `interview`, `get_fit_now_member`, `get_fit_now_check_in`, `facebook_event_checkin`, `income`)
- `UNION` to combine two separate result sets into one query
- Subqueries (`SELECT * FROM (...)`) for nested filtering
- `ORDER BY` + `LIMIT` to narrow down results (e.g. finding the highest house number on a street, or top incomes)
- `COUNT(*)` for aggregate checks
- `INSERT INTO` to submit the final answer into the `solution` table

## How to Run It

```bash
sqlite3 sql-murder-mystery.db
```

or open with any SQLite client of your choice (e.g. [SQLiteStudio](https://sqlitestudio.pl/), DB Browser for SQLite, or a Python/Colab notebook using the built-in `sqlite3` module).

## Credits

This dataset and puzzle were created by [NUKnightLab](https://github.com/NUKnightLab/sql-mysteries).
Original game: https://mystery.knightlab.com/

**Authors:**
- [Joon Park](https://twitter.com/JoonParkMusic)
- [Cathy He](https://twitter.com/Cathy_MeiyingHe)

**License:**
- Original code released under the MIT License (see [`LICENSE`](./LICENSE))
- Original text and other content released under [Creative Commons CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
