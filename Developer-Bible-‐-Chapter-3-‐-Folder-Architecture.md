# 💻 ZTTL Developer Bible

# Part I
## Foundation

# Chapter 3
## Folder Architecture

---

# Why This Matters

As ZTTL grows, thousands of files will eventually become part of the project.

A clear folder structure ensures that every developer knows where code belongs, reduces complexity and makes the project easier to maintain.

Folder organization is an investment in the future.

---

# Philosophy

Every folder should have one clear responsibility.

If a folder serves multiple unrelated purposes, it should be divided into smaller, more focused folders.

Organization creates clarity.

---

# Architecture Principles

The project structure should be:

- Modular
- Predictable
- Scalable
- Easy to Navigate
- Easy to Maintain

---

# Recommended Folder Structure

/app

/components

/features

/lib

/services

/database

/public

/assets

/styles

/hooks

/types

/utils

/config

/scripts

/tests

/docs

---

# Folder Responsibilities

## /app

Application routes and pages.

---

## /components

Reusable UI components.

---

## /features

Feature-specific functionality.

Example:

- Search
- Timeline
- Characters
- Dungeons

---

## /lib

Shared libraries and helper logic.

---

## /services

Business logic.

External APIs.

Data processing.

---

## /database

Database schema.

Migrations.

Seed data.

---

## /public

Static files.

Images.

Icons.

Fonts.

---

## /assets

Project assets used during development.

---

## /styles

Global styling.

Theme configuration.

---

## /hooks

Reusable React hooks.

---

## /types

Shared TypeScript types.

---

## /utils

Utility functions.

Formatting.

Validation.

---

## /config

Application configuration.

Environment settings.

Constants.

---

## /scripts

Automation scripts.

Maintenance tools.

Build helpers.

---

## /tests

Unit tests.

Integration tests.

End-to-end tests.

---

## /docs

Technical documentation.

Developer Bible.

Architecture diagrams.

---

# Folder Rules

Always:

- Keep folders focused.
- Use descriptive names.
- Avoid unnecessary nesting.
- Group related functionality.

Never:

- Mix unrelated code.
- Create duplicate folders.
- Store temporary files.

---

# Naming Convention

Folders

lowercase

Examples

characters

timeline

search

components

Files

PascalCase for React components.

camelCase for utilities.

---

# 🎯 ZTTL Implementation

Architecture

- Feature Based
- Component Driven
- Modular Structure

Standards

- TypeScript
- React
- Next.js
- Prisma

Documentation

Every major folder should contain documentation where appropriate.

---

# 👨‍💻 Developer Notes

Folder organization should evolve only when it improves clarity.

Avoid restructuring without a clear benefit.

Consistency is more valuable than novelty.

---

# 📌 Related Chapters

⬅ Previous

Chapter 2

Repository Structure

➡ Next

Chapter 4

Coding Standards

---

# ⭐ Golden Rule

A developer should know where to place a new file without needing to ask.

---

# End of Chapter

"Well-organized folders create well-organized thinking."