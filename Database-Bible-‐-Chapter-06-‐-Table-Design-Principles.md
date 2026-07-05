# 🗄️ ZTTL Database Bible

# Part I
## Foundation

# Chapter 06
## Table Design Principles

---

# Why This Matters

Every table represents a specific part of the Zelda universe.

A well-designed table improves readability, reduces maintenance and makes future development significantly easier.

Strong tables create a strong database.

---

# Philosophy

One table.

One responsibility.

Every table should represent a single concept and nothing more.

---

# Table Principles

Every table should be:

- Clear
- Focused
- Consistent
- Scalable
- Well Documented

---

# Naming Standards

Tables should:

- Use plural names
- Use lowercase
- Use snake_case

Examples

- games
- characters
- timeline_events
- media_assets

Names should describe exactly what the table contains.

---

# Required Fields

Every table should include where appropriate:

- id
- createdAt
- updatedAt

Optional:

- deletedAt

Maintain consistency across the database.

---

# Table Structure

Organize fields logically.

Recommended order:

- Primary Key
- Foreign Keys
- Core Data
- Metadata
- Timestamps

A predictable structure improves readability.

---

# Keep Tables Focused

Avoid tables that attempt to solve multiple unrelated problems.

If a table grows beyond its responsibility, consider splitting it into smaller tables.

---

# Avoid Duplicate Data

Reference existing information through relationships.

Never store identical information in multiple tables unless there is a documented reason.

---

# Documentation

Every table should describe:

- Purpose
- Fields
- Relationships
- Constraints
- Indexes
- Example Record

Good documentation makes maintenance easier.

---

# 👨‍💻 Database Notes

Tables are the building blocks of the database.

Simple, focused tables create a flexible and maintainable system.

---

# 📌 Related Chapters

⬅ Previous

Chapter 05

Primary Keys & Foreign Keys

➡ Next

Part II

Chapter 07

Core Entity Tables

---

# ⭐ Golden Rule

If a table has more than one purpose...

...it probably needs to be redesigned.

---

# End of Chapter

"A well-designed table is easy to understand today and easy to extend tomorrow."