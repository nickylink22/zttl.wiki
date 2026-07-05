# 🗄️ ZTTL Database Bible

# Part II
## Core Database

# Chapter 10
## Metadata & Audit Fields

---

# Why This Matters

Data is more valuable when its history is known.

Metadata and audit fields provide context about when records were created, updated and maintained, improving traceability, accountability and long-term reliability.

---

# Philosophy

Every record has a story.

Metadata records that story.

Audit fields help developers understand not only what exists, but also how the data has evolved.

---

# Purpose

Metadata should provide information about a record without becoming part of the record itself.

Audit fields should support maintenance, debugging and future development.

---

# Standard Metadata Fields

Recommended fields:

- id
- slug
- createdAt
- updatedAt

Optional:

- deletedAt
- publishedAt

These fields should remain consistent across the database.

---

# Audit Fields

Where appropriate, include:

- createdBy
- updatedBy
- deletedBy

These fields improve accountability and support future moderation features.

---

# Soft Deletes

Whenever appropriate, prefer:

deletedAt

instead of permanently removing records.

This preserves historical data while allowing records to be excluded from normal queries.

---

# Version Tracking

Future support may include:

- Record History
- Change Logs
- Version Numbers
- Revision Notes

Historical information should never compromise data integrity.

---

# Documentation

Every metadata field should document:

- Purpose
- Data Type
- Default Value
- Usage

Developers should immediately understand why each field exists.

---

# 👨‍💻 Database Notes

Metadata should remain lightweight.

Only collect information that provides long-term value for the project.

---

# 📌 Related Chapters

⬅ Previous

Chapter 09

Lookup Tables

➡ Next

Part III

Chapter 11

Indexing Strategy

---

# ⭐ Golden Rule

Store the history...

...without complicating the data.

---

# End of Chapter

"Good data tells the present.

Great data also remembers the past."