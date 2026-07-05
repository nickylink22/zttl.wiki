# 💻 ZTTL Developer Bible

# Part IV
## Data

# Chapter 16
## Database Design

---

# Why This Matters

Every feature in ZTTL depends on well-designed data.

Characters, games, timelines, items and relationships all rely on a database that is accurate, scalable and easy to maintain.

A strong database design allows the encyclopedia to grow without unnecessary complexity.

---

# Philosophy

Design data around relationships.

The database should reflect the Zelda universe rather than the user interface.

Store information once.

Reference it everywhere.

---

# Core Design Principles

The database should be:

- Normalized
- Consistent
- Scalable
- Type Safe
- Easy to Maintain
- Well Documented

---

# Core Entities

Primary entities include:

- Games
- Characters
- Regions
- Dungeons
- Bosses
- Enemies
- Items
- Quests
- Timeline Events
- Articles
- Media
- Users

---

# Relationship Design

Support:

- One-to-One
- One-to-Many
- Many-to-Many

Every relationship should be documented before implementation.

---

# Naming Standards

Tables

Plural nouns

Examples

- games
- characters
- items

Columns

camelCase

Examples

- releaseDate
- firstAppearance
- timelineEra

Primary Keys

id

Foreign Keys

characterId

gameId

timelineId

---

# Index Strategy

Create indexes for:

- Search
- Foreign Keys
- Frequently Queried Fields
- Slugs

Avoid unnecessary indexes.

---

# Data Integrity

Always enforce:

- Primary Keys
- Foreign Keys
- Unique Constraints
- Required Fields

Maintain referential integrity.

---

# Documentation

Every table should document:

- Purpose
- Relationships
- Constraints
- Example Records

---

# 🎯 ZTTL Implementation

Technology

- PostgreSQL
- Prisma ORM

Architecture

- Relational Database
- Strong Relationships
- Type Safety

Documentation

- Database Bible
- ER Diagrams
- Prisma Schema

---

# 📂 Real Project Example

Purpose

Connect Link to every related entity.

Example

Character

↓

Games

↓

Timeline

↓

Items

↓

Regions

↓

Dungeons

↓

Bosses

↓

Articles

Everything remains connected through relationships.

Common Mistakes

- Duplicate data
- Weak relationships
- Poor naming
- Missing indexes
- Overly complex tables

Best Practices

- Normalize data.
- Use foreign keys.
- Design relationships first.
- Document every table.

---

# 🧪 ZTTL Checklist

□ Tables Designed

□ Relationships Verified

□ Naming Standards Applied

□ Indexes Added

□ Constraints Implemented

□ Documentation Updated

□ ER Diagram Reviewed

□ Production Ready

---

# 👨‍💻 Developer Notes

Database design should remain independent from frontend implementation.

The database represents the world of Zelda.

The interface simply presents it.

---

# 📌 Related Chapters

⬅ Previous

Chapter 15

Forms & Validation

➡ Next

Chapter 17

Prisma ORM

---

# ⭐ Golden Rule

Design the data model once...

...so every future feature becomes easier to build.

---

# End of Chapter

"A legendary application begins with legendary data."