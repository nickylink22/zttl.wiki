# 🗄️ ZTTL Database Bible

# Part I
## Foundation

# Chapter 05
## Primary Keys & Foreign Keys

---

# Why This Matters

Primary Keys and Foreign Keys form the backbone of a relational database.

They uniquely identify every record and connect related information throughout ZTTL.

Without them, data integrity cannot be guaranteed.

---

# Philosophy

Every record should have one unique identity.

Relationships should always be explicit.

Connections should never rely on duplicated data.

---

# Primary Keys

Every table must contain a Primary Key.

Standard:

- id

Recommended type:

- UUID

Examples

games

id

characters

id

regions

id

Primary Keys should never change.

---

# Foreign Keys

Foreign Keys connect one table to another.

Examples

gameId

characterId

regionId

dungeonId

timelineEventId

Foreign Keys should always reference an existing record.

---

# Relationship Example

characters

↓

character_games

↓

games

The relationship exists through keys, not duplicated information.

---

# Constraints

Always enforce:

- Primary Key Constraint
- Foreign Key Constraint
- Unique Constraint (when applicable)

These constraints protect the consistency of the database.

---

# Cascade Rules

Use carefully.

Possible actions:

- CASCADE
- RESTRICT
- SET NULL
- NO ACTION

Choose the behavior that best protects the data.

---

# Indexing

Primary Keys should always be indexed.

Foreign Keys should be indexed whenever they are frequently queried.

Efficient indexes improve performance without changing the data model.

---

# Documentation

Every key should document:

- Purpose
- Referenced Table
- Delete Behavior
- Update Behavior

Documentation should clearly explain every relationship.

---

# 👨‍💻 Database Notes

Keys are more than identifiers.

They define how every part of the Zelda universe connects inside the database.

Strong relationships create a strong foundation.

---

# 📌 Related Chapters

⬅ Previous

Chapter 04

Database Normalization

➡ Next

Chapter 06

Table Design Principles

---

# ⭐ Golden Rule

Every record deserves one identity...

...every relationship deserves one clear connection.

---

# End of Chapter

"A database becomes powerful when every connection has a purpose."