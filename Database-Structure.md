# 🗄️ ZTTL Database Structure

> Official database architecture for Zelda The True Legend (ZTTL)

---

# Overview

The database is designed to be modular.

Every entity has its own collection of information while remaining connected to other entities.

---

# Main Tables

## Characters

Stores every character.

Fields

- id
- name
- race
- gender
- age
- firstAppearance
- description
- image
- games
- locations
- timeline
- quotes

---

## Games

Stores every Zelda game.

Fields

- id
- title
- releaseDate
- platform
- chronology
- description
- artwork
- logo

---

## Items

Stores every obtainable item.

Fields

- id
- name
- category
- rarity
- description
- image
- games

---

## Weapons

Fields

- id
- name
- attackPower
- durability
- description
- image

---

## Armor

Fields

- id
- name
- defense
- bonus
- image

---

## Enemies

Fields

- id
- name
- species
- weakness
- description
- image

---

## Bosses

Fields

- id
- name
- dungeon
- weakness
- reward
- image

---

## Dungeons

Fields

- id
- name
- game
- difficulty
- boss
- map
- description

---

## Locations

Fields

- id
- name
- region
- coordinates
- image
- description

---

## Timeline Events

Fields

- id
- title
- era
- description
- relatedGames
- relatedCharacters

---

## Quests

Fields

- id
- title
- game
- reward
- walkthrough

---

## NPCs

Fields

- id
- name
- location
- game
- dialogue

---

## Collectibles

Fields

- id
- name
- type
- game
- reward

---

# Relationships

Characters → Games

Games → Dungeons

Games → Items

Games → Bosses

Locations → Characters

Timeline → Games

Timeline → Characters

Items → Characters

Weapons → Characters

Armor → Characters

---

# Search Index

Search by

- Name
- Game
- Timeline
- Item
- Dungeon
- Region
- Race
- Enemy
- Boss

---

# Future Expansion

The database is built so future Zelda games can be added without changing the database structure.

---

Status

✅ Database architecture approved.