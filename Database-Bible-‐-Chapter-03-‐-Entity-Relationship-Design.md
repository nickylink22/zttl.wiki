# 🗄️ ZTTL Database Bible

# Part I
## Foundation

# Chapter 03
## Entity Relationship Design

---

# Why This Matters

The strength of a relational database lies in its relationships.

Every game, character, dungeon and item within ZTTL should be connected through meaningful and well-defined relationships.

A strong relationship model prevents duplicate data and makes the encyclopedia easier to expand.

---

# Philosophy

Everything is connected.

Store entities independently.

Connect them through relationships.

The database should reflect the Zelda universe, not duplicate it.

---

# Relationship Types

Support:

- One-to-One
- One-to-Many
- Many-to-Many

Choose the relationship that best represents the real-world connection.

---

# Core Entities

Primary entities include:

- Games
- Characters
- Regions
- Dungeons
- Items
- Bosses
- Enemies
- Timeline Events
- Articles
- Media
- Users

Every entity should have a clearly defined responsibility.

---

# Relationship Rules

Relationships should:

- Use Foreign Keys
- Enforce Referential Integrity
- Prevent Orphan Records
- Be Clearly Documented

---

# Junction Tables

Use junction tables for Many-to-Many relationships.

Examples:

- character_games
- game_regions
- dungeon_items

Keep junction tables focused on relationships only.

---

# Data Integrity

Protect relationships with:

- Foreign Key Constraints
- Cascade Rules (when appropriate)
- Validation
- Unique Constraints

---

# Documentation

Every relationship should define:

- Parent Table
- Child Table
- Relationship Type
- Business Purpose

Documentation should explain *why* the relationship exists.

---

# 👨‍💻 Database Notes

Good relationships reduce complexity.

A well-connected database allows developers to retrieve powerful information with simple queries.

---

# 📌 Related Chapters

⬅ Previous

Chapter 02

Database Standards

➡ Next

Chapter 04

Normalization

---

# ⭐ Golden Rule

Store relationships...

...not duplicate information.

---

# End of Chapter

"A great database is not defined by its tables...

...but by how those tables work together."