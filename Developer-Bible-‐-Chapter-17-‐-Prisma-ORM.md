# 💻 ZTTL Developer Bible

# Part IV
## Data

# Chapter 17
## Prisma ORM

---

# Why This Matters

Prisma is the bridge between the application and the database.

It provides type-safe database access, simplifies development and reduces the chance of runtime errors.

A well-designed Prisma layer makes ZTTL easier to maintain and expand.

---

# Philosophy

The database defines the structure.

Prisma represents that structure safely inside the application.

Keep the schema clean, expressive and closely aligned with the database.

---

# Prisma Principles

Every model should be:

- Clear
- Type Safe
- Well Related
- Easy to Query
- Easy to Maintain

---

# Schema Organization

The schema should describe:

- Models
- Fields
- Relationships
- Constraints
- Indexes
- Enums

Every model should have a clear purpose.

---

# Model Design

Examples

Game

Character

Region

Dungeon

Boss

Enemy

Item

Quest

TimelineEvent

Article

Media

User

---

# Relationships

Use Prisma relations to define:

- One-to-One
- One-to-Many
- Many-to-Many

Relations should mirror the actual Zelda data model.

---

# Migrations

Every schema change should:

- Be version controlled
- Be tested
- Be reversible
- Be documented

Never modify production data manually.

---

# Query Principles

Queries should be:

- Efficient
- Predictable
- Type Safe
- Reusable

Avoid unnecessary nested queries.

---

# Performance

Optimize through:

- Proper indexing
- Selective field loading
- Pagination
- Query optimization

Retrieve only the data required.

---

# Error Handling

Handle:

- Missing records
- Validation failures
- Constraint violations
- Database connection issues

Return meaningful errors whenever possible.

---

# 🎯 ZTTL Implementation

Technology

- Prisma ORM
- PostgreSQL
- TypeScript

Development

- Prisma Studio
- Prisma Migrate
- Prisma Client

Documentation

- Database Bible
- Prisma Schema
- ER Diagrams
- Developer Bible

---

# 📂 Real Project Example

Purpose

Retrieve a character together with all related games.

Example

Character

↓

Games

↓

Timeline

↓

Items

↓

Media

↓

Related Articles

One Prisma query should efficiently return the required relationships.

Common Mistakes

- Overfetching data
- Missing relations
- Unused indexes
- Large nested queries

Best Practices

- Select only required fields.
- Reuse query helpers.
- Keep models simple.
- Review performance regularly.

---

# 🧪 ZTTL Checklist

□ Models Created

□ Relations Verified

□ Migration Generated

□ Migration Tested

□ Prisma Client Updated

□ Queries Optimized

□ Documentation Updated

□ Production Ready

---

# 👨‍💻 Developer Notes

Prisma should reflect the database, not replace database design.

A good schema makes the rest of the application easier to build.

---

# 📌 Related Chapters

⬅ Previous

Chapter 16

Database Design

➡ Next

Chapter 18

Search Engine

---

# ⭐ Golden Rule

Design the schema carefully...

...and the application becomes simpler.

---

# End of Chapter

"Strong models create strong software."