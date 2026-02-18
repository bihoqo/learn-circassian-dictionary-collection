# learn-circassian-dictionary-collection

Circassian dictionary SQLite database for the [learn-circassian](https://github.com/bihoqo) apps.

## Download

Download `dictionary.db` from the [latest release](https://github.com/bihoqo/learn-circassian-dictionary-collection/releases/latest).

The database is ~242 MB and contains 35+ bilingual Circassian dictionaries covering West Circassian (Adyghe) and East Circassian (Kabardian).

## Schema

```sql
-- Dictionaries metadata
CREATE TABLE dictionaries (
  id       INTEGER PRIMARY KEY,
  title    TEXT,
  from_lang TEXT,   -- e.g. "Ady", "Kbd", "Ady/Kbd"
  to_lang  TEXT
);

-- Words and their entries
CREATE TABLE words (
  word    TEXT PRIMARY KEY,
  entries TEXT  -- JSON array of {id, html}
);
```

## Usage

Used by:
- [learn-circassian-mobile](https://github.com/bihoqo/learn-circassian-mobile) — Expo mobile app
- [learn-circassian-desktop](https://github.com/bihoqo/learn-circassian-desktop) — Electron desktop app
