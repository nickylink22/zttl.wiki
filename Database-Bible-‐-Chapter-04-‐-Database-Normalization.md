# 🗄️ ZTTL Database Bible

# Part I
## Foundation

# Chapter 04
## Database Normalization

---

# Why This Matters

Normalization keeps the database organized by reducing duplicate data and improving consistency.

A normalized database is easier to maintain, easier to update and less likely to contain conflicting information.

---

# Philosophy

Store every piece of information only once.

Reference existing data instead of copying it.

Clean data creates reliable applications.

---

# Normalization Goals

The database should:

- Reduce Data Duplication
- Improve Data Integrity
- Simplify Maintenance
- Support Future Growth
- Improve Query Accuracy

---

# Normal Forms

The ZTTL database should follow:

## First Normal Form (1NF)

- Atomic values only
- No repeating groups
- Unique rows

---

## Second Normal Form (2NF)

- Every non-key field depends on the entire primary key.

---

## Third Normal Form (3NF)

- Non-key fields depend only on the primary key.
- Avoid indirect dependencies.

---

# Practical Example

❌ Incorrect

Character Table

- Link
- Ocarina of Time
- Twilight Princess
- Breath of the Wild

---

✅ Correct

characters

↓

character_games

↓

games

The relationship stores the connection instead of duplicating data.

---

# When Not To Normalize

In rare situations, controlled denormalization may improve performance.

Examples include:

- Cached statistics
- Search indexes
- Analytics data

Only denormalize with a documented reason.

---

# Documentation

Every exception to normalization should include:

- Reason
- Expected benefit
- Maintenance strategy

---

# 👨‍💻 Database Notes

Normalization is the default.

Performance optimizations should never compromise data integrity without a clear justification.

---

# 📌 Related Chapters

⬅ Previous

Chapter 03

Entity Relationship Design

➡ Next

Chapter 05

Primary Keys & Foreign Keys

---

# ⭐ Golden Rule

Duplicate relationships if needed...

Never duplicate knowledge.

---

# End of Chapter

"A clean database begins with disciplined design."