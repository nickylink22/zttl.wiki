# 🗄️ ZTTL Database Bible

# Part II
## Core Database

# Chapter 08
## Relationship Tables

---

# Why This Matters

Not every relationship can be stored directly inside a single table.

Relationship tables allow ZTTL to accurately represent the many connections between games, characters, items, regions and timeline events.

They are essential for a flexible and scalable database.

---

# Philosophy

Entities store information.

Relationship tables store connections.

Never combine the two.

---

# Purpose

Relationship tables define how entities interact with one another.

They prevent duplicate data and allow information to be reused throughout the database.

---

# Common Relationship Tables

Examples

- character_games
- character_items
- character_regions
- game_regions
- dungeon_items
- game_dungeons
- timeline_games
- article_characters

Each relationship table should represent one specific connection.

---

# Table Structure

A relationship table should typically contain:

- id
- firstEntityId
- secondEntityId
- createdAt

Additional fields should only be added when they describe the relationship itself.

---

# Relationship Types

Support:

- Many-to-Many
- One-to-Many (when appropriate)

Every relationship should be intentional and documented.

---

# Avoid Duplication

Do not store duplicate relationships.

Each connection should exist only once unless versioning requires otherwise.

---

# Constraints

Relationship tables should use:

- Foreign Keys
- Unique Constraints
- Indexed Foreign Keys

These constraints help maintain data integrity.

---

# Documentation

Every relationship table should include:

- Connected Tables
- Relationship Purpose
- Constraints
- Example Records

Documentation should clearly explain why the relationship exists.

---

# 👨‍💻 Database Notes

Relationship tables are the bridges between entities.

A clean relationship model makes complex queries simple and keeps the database flexible as new Zelda content is added.

---

# 📌 Related Chapters

⬅ Previous

Chapter 07

Core Entity Tables

➡ Next

Chapter 09

Lookup Tables

---

# ⭐ Golden Rule

Store the connection...

...not the duplicate.

---

# End of Chapter

"Strong relationships turn individual records into a connected world."