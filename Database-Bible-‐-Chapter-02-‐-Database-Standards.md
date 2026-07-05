# 🗄️ ZTTL Database Bible

# Part I
## Foundation

# Chapter 02
## Database Standards

---

# Why This Matters

Consistency is one of the most important qualities of a well-designed database.

Clear standards improve readability, reduce mistakes and make the database easier to maintain as ZTTL continues to grow.

---

# Philosophy

Every table should follow the same conventions.

Every field should have a clear purpose.

Consistency is more valuable than personal preference.

---

# Naming Standards

Tables

- Plural Names
- Lowercase
- snake_case

Examples

- games
- characters
- timeline_events
- dungeons

---

# Column Standards

Columns should use:

- camelCase

Examples

- releaseDate
- firstAppearance
- createdAt
- updatedAt

Primary Key

- id

Foreign Keys

- gameId
- characterId
- regionId
- dungeonId

---

# Data Types

Choose the simplest appropriate type.

Examples

- UUID
- String
- Integer
- Boolean
- DateTime
- JSON (only when appropriate)

Avoid unnecessary complexity.

---

# Required Fields

Every table should include when applicable:

- id
- createdAt
- updatedAt

These fields improve consistency across the entire database.

---

# Relationships

Relationships should always use foreign keys.

Never duplicate information that already exists elsewhere.

Reference data instead of copying it.

---

# Documentation Standards

Every table must document:

- Purpose
- Fields
- Relationships
- Constraints
- Indexes
- Example Data

Documentation should evolve alongside the database.

---

# Quality Standards

Every database change should be:

- Reviewed
- Tested
- Documented
- Version Controlled

---

# 👨‍💻 Database Notes

A database should feel predictable.

When developers understand one table, they should immediately recognize the structure of every other table.

---

# 📌 Related Chapters

⬅ Previous

Chapter 01

Database Philosophy

➡ Next

Chapter 03

Entity Relationship Design

---

# ⭐ Golden Rule

Follow the standards every time...

...so the database remains simple for everyone.

---

# End of Chapter

"A consistent database is easier to understand, easier to maintain and easier to trust."