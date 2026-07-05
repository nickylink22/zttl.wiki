# 🗄️ ZTTL Database Bible

# Part III
## Performance

# Chapter 11
## Indexing Strategy

---

# Why This Matters

As ZTTL grows, database performance becomes increasingly important.

Indexes allow the database to locate information quickly without scanning every record.

A well-planned indexing strategy keeps the encyclopedia fast, responsive and scalable.

---

# Philosophy

Index with purpose.

Every index should solve a real performance need.

Avoid creating indexes that provide little or no benefit.

---

# Indexing Goals

Indexes should:

- Speed up searches
- Improve filtering
- Optimize sorting
- Reduce query time
- Support scalability

Performance should improve without unnecessary overhead.

---

# Common Indexed Fields

Examples

- id
- slug
- name
- gameId
- characterId
- regionId
- timelineEventId
- createdAt

These fields are commonly used in searches and relationships.

---

# Composite Indexes

Use composite indexes when queries frequently combine multiple fields.

Example

(gameId, characterId)

Only create composite indexes based on real query patterns.

---

# Unique Indexes

Use unique indexes for fields that must remain unique.

Examples

- slug
- email

This protects data integrity while improving lookup speed.

---

# Performance Reviews

Regularly review:

- Slow queries
- Missing indexes
- Unused indexes
- Query execution plans

Indexes should evolve with the application.

---

# Documentation

Every index should document:

- Purpose
- Related Table
- Indexed Fields
- Expected Benefit

Good documentation prevents unnecessary indexes.

---

# 👨‍💻 Database Notes

Indexes improve performance, but they also increase storage requirements and write operations.

Only create indexes that solve measurable problems.

---

# 📌 Related Chapters

⬅ Previous

Chapter 10

Metadata & Audit Fields

➡ Next

Chapter 12

Query Optimization

---

# ⭐ Golden Rule

Every index should earn its place.

---

# End of Chapter

"The fastest query is the one supported by the right index."