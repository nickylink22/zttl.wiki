# 💻 ZTTL Developer Bible

# Part II
## Backend

# Chapter 10
## Services & Business Logic

---

# Why This Matters

Business logic is where the rules of ZTTL live.

The frontend displays information.

The database stores information.

The service layer decides how everything works together.

A clear separation of responsibilities keeps the project maintainable as it grows.

---

# Philosophy

Keep business logic out of controllers and user interfaces.

Services should contain the intelligence of the application.

This keeps code reusable, testable and easier to maintain.

---

# Service Principles

Every service should be:

- Focused
- Reusable
- Testable
- Independent
- Well Documented

---

# Service Examples

Character Service

Retrieve character information.

Link related games.

Connect timeline events.

---

Game Service

Load games.

Retrieve releases.

Connect regions and characters.

---

Timeline Service

Build chronological events.

Resolve timeline relationships.

Support timeline navigation.

---

Search Service

Process search requests.

Generate recommendations.

Handle filters.

---

Media Service

Manage galleries.

Optimize images.

Link media assets.

---

User Service

Profiles.

Favorites.

Permissions.

Settings.

---

# Business Rules

Business rules belong inside services.

Examples

- Only moderators may approve edits.
- Characters must belong to at least one game.
- Timeline events require an era.
- Articles require a category.

---

# Dependencies

Services may communicate with:

- Database Layer
- Cache
- External APIs
- Authentication

Services should never depend directly on the user interface.

---

# Error Handling

Every service should:

- Validate input.
- Handle expected failures.
- Log unexpected exceptions.
- Return consistent results.

---

# Performance

Services should:

- Minimize database calls.
- Reuse shared logic.
- Support caching.
- Avoid unnecessary processing.

---

# Testing

Every service should include:

- Unit Tests
- Integration Tests
- Edge Case Testing

---

# 🎯 ZTTL Implementation

Technology

- TypeScript
- Prisma
- Next.js

Architecture

- Service Layer
- Repository Pattern
- Dependency Injection (future)

Documentation

- Developer Bible
- API Documentation
- Architecture Notes

---

# 📂 Real Project Example

Purpose

Retrieve a Zelda character together with all related information.

Flow

Request

↓

Character Service

↓

Database

↓

Related Games

↓

Timeline Events

↓

Media

↓

Formatted Response

Common Mistakes

- Business logic inside API routes
- Duplicate validation
- Large service classes
- Mixing unrelated responsibilities

Best Practices

- One responsibility per service.
- Reuse existing logic.
- Validate before processing.
- Return consistent data.

---

# 👨‍💻 Developer Notes

Services should describe the language of the project.

Examples:

GetCharacter()

SearchTimeline()

LoadDungeon()

FindRelatedArticles()

The code should read almost like plain English.

---

# 📌 Related Chapters

⬅ Previous

Chapter 9

Database Layer

➡ Next

Part III

Frontend Architecture

Chapter 11

React Architecture

---

# 🧪 ZTTL Checklist

□ Service Created

□ Business Logic Implemented

□ Validation Added

□ Unit Tests Written

□ Integration Tests Passed

□ Documentation Updated

□ Code Reviewed

□ Production Ready

---

# ⭐ Golden Rule

Business logic belongs in services...

...nowhere else.

---

# End of Chapter

"Great software is built from small, focused services working together."