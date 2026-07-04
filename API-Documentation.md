# 🔌 ZTTL API Documentation

> Official API specification for Zelda The True Legend (ZTTL)

---

# Overview

The ZTTL API provides access to all Zelda encyclopedia data.

All data is returned as JSON.

Base URL

/api/

---

# Authentication

Currently:

Public Read Access

Future:

User authentication

Admin authentication

Rate limiting

API keys

---

# Characters

GET

/api/characters

Returns all characters.

---

GET

/api/characters/{id}

Returns one character.

---

Search

GET

/api/characters/search

Query Parameters

name

race

game

timeline

---

# Games

GET

/api/games

Returns all games.

---

GET

/api/games/{id}

Returns one game.

---

# Items

GET

/api/items

Returns every item.

---

GET

/api/items/{id}

Returns one item.

---

# Weapons

GET

/api/weapons

---

GET

/api/weapons/{id}

---

# Armor

GET

/api/armor

---

GET

/api/armor/{id}

---

# Enemies

GET

/api/enemies

---

GET

/api/enemies/{id}

---

# Bosses

GET

/api/bosses

---

GET

/api/bosses/{id}

---

# Dungeons

GET

/api/dungeons

---

GET

/api/dungeons/{id}

---

# Locations

GET

/api/locations

---

GET

/api/locations/{id}

---

# Timeline

GET

/api/timeline

Returns every timeline event.

---

# Search

GET

/api/search

Searches entire database.

Example

/api/search?q=link

Searches:

Characters

Items

Games

Bosses

Locations

Dungeons

Timeline

---

# Response Format

{
"id": 1,
"name": "Link",
"game": "Ocarina of Time",
"race": "Hylian"
}

---

# Error Responses

200

Success

---

400

Bad Request

---

401

Unauthorized

---

404

Not Found

---

500

Internal Server Error

---

# Future Features

Favorites

User accounts

Community submissions

Admin dashboard

Image uploads

Localization

Achievements

Statistics API

---

Status

🟢 API structure designed

Implementation starts after development environment is complete.