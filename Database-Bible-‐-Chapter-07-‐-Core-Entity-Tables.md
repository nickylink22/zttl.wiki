# 🗄️ ZTTL Database Bible

# Part II
## Core Database

# Chapter 07
## Core Entity Tables

---

# Why This Matters

Every piece of information inside ZTTL begins with an entity.

Games, characters, regions and items all exist as independent entities connected through relationships.

Designing these core tables correctly creates a stable foundation for the entire encyclopedia.

---

# Philosophy

Every entity represents one real concept.

Keep entities independent.

Connect them through relationships rather than duplication.

---

# Core Entity Tables

The first version of the database should include:

- games
- characters
- regions
- dungeons
- bosses
- enemies
- items
- quests
- timeline_events
- articles
- media
- users

Each table has one clearly defined responsibility.

---

# Shared Structure

Every entity table should include:

- id
- slug
- name
- description
- createdAt
- updatedAt

Optional fields may be added when appropriate.

---

# Entity Independence

Each entity should exist independently.

For example:

A character should not directly contain game information.

Instead:

characters

↓

character_games

↓

games

This keeps the data flexible and reusable.

---

# Relationships

Core entities should connect through relationship tables whenever a many-to-many relationship exists.

Examples:

- character_games
- game_regions
- dungeon_items
- character_items

---

# Scalability

The database should support future Zelda titles without requiring structural redesign.

New entities should follow the same design standards.

---

# Documentation

Every entity table should include:

- Purpose
- Fields
- Relationships
- Constraints
- Example Data

Documentation is part of the database.

---

# 👨‍💻 Database Notes

Core entity tables define the language of the database.

Every future table should naturally connect to these foundations.

---

# 📌 Related Chapters

⬅ Previous

Chapter 06

Table Design Principles

➡ Next

Chapter 08

Relationship Tables

---

# ⭐ Golden Rule

Create entities that describe the world...

...not the user interface.

---

# End of Chapter

"The strongest databases begin with strong entities."