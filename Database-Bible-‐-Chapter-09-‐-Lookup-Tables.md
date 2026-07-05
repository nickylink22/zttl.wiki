# 🗄️ ZTTL Database Bible

# Part II
## Core Database

# Chapter 09
## Lookup Tables

---

# Why This Matters

Not all data belongs directly inside entity tables.

Lookup tables provide standardized values that improve consistency, reduce duplication and simplify maintenance across the entire database.

They ensure that the same information is always represented in the same way.

---

# Philosophy

Standardize once.

Reuse everywhere.

Lookup tables should act as shared references for recurring values.

---

# Purpose

Lookup tables store reusable data that is referenced by other tables.

They improve consistency while reducing repeated values throughout the database.

---

# Common Lookup Tables

Examples

- game_genres
- timeline_eras
- character_roles
- enemy_types
- item_categories
- region_types
- dungeon_themes
- article_categories
- media_types
- languages

Each lookup table should represent one reusable category.

---

# Structure

A lookup table should typically contain:

- id
- name
- slug
- description (optional)
- createdAt
- updatedAt

Keep lookup tables lightweight and easy to maintain.

---

# Relationships

Lookup tables should be connected through foreign keys.

Example

characters

↓

characterRoleId

↓

character_roles

This ensures consistency across all records.

---

# Benefits

Using lookup tables provides:

- Consistent values
- Easier updates
- Cleaner queries
- Better data integrity
- Reduced duplication

---

# Documentation

Every lookup table should include:

- Purpose
- Allowed Values
- Referenced Tables
- Example Records

Documentation should clearly define when each value should be used.

---

# 👨‍💻 Database Notes

Lookup tables simplify maintenance.

Changing a single value in one location is far easier than updating hundreds of duplicated records.

---

# 📌 Related Chapters

⬅ Previous

Chapter 08

Relationship Tables

➡ Next

Chapter 10

Metadata & Audit Fields

---

# ⭐ Golden Rule

If the same value appears repeatedly...

...it probably belongs in a lookup table.

---

# End of Chapter

"Consistency begins with shared definitions."