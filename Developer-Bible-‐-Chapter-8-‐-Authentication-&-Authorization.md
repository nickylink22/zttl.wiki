# 💻 ZTTL Developer Bible

# Part II
## Backend

# Chapter 8
## Authentication & Authorization

---

# Why This Matters

Authentication protects user identities.

Authorization protects what users are allowed to do.

Together they provide the security foundation of ZTTL.

Every protected action should verify both who the user is and what they are permitted to access.

---

# Philosophy

Security should be built into the project from the beginning.

Never assume a request is trustworthy.

Always verify identity before granting access.

---

# Authentication Principles

Authentication should be:

- Secure
- Reliable
- Simple
- Scalable
- Transparent

---

# User Roles

Supported roles:

- Visitor
- Registered User
- Contributor
- Moderator
- Administrator

Each role has clearly defined permissions.

---

# Permissions

Examples

Visitor

- Read public content

Registered User

- Save favorites
- Manage profile

Contributor

- Submit articles
- Suggest edits

Moderator

- Review contributions
- Approve content

Administrator

- Full system access

---

# Login Methods

Future support:

- Email & Password
- Nintendo Account (if available)
- Google
- GitHub

---

# Session Management

Sessions should:

- Expire securely
- Support logout
- Refresh safely
- Prevent unauthorized reuse

---

# Password Security

Always:

- Hash passwords
- Never store plain text
- Enforce strong passwords
- Support password reset

---

# Authorization

Every protected endpoint should verify:

- User identity
- User role
- Required permission

Never trust client-side validation alone.

---

# Security Features

Support:

- Multi-Factor Authentication (future)
- Rate Limiting
- CSRF Protection
- Secure Cookies
- Account Lockout
- Audit Logging

---

# 🎯 ZTTL Implementation

Technology

- NextAuth.js (or successor)
- TypeScript
- Prisma
- PostgreSQL

Security

- JWT or Secure Sessions
- Role-Based Access Control (RBAC)
- Encrypted Secrets

Documentation

- Authentication Guide
- API Documentation
- Developer Bible

---

# 📂 Real Project Example

Purpose

Allow contributors to edit encyclopedia pages while preventing unauthorized changes.

Example

Visitor

→ Can read articles.

Contributor

→ Can submit edits.

Moderator

→ Can approve submissions.

Administrator

→ Can manage the entire platform.

Common Mistakes

- Trusting client-side roles
- Weak password validation
- Missing authorization checks
- Overly broad permissions

Best Practices

- Validate permissions on every request.
- Use least-privilege access.
- Log important security events.
- Keep authentication independent from business logic.

---

# 👨‍💻 Developer Notes

Security decisions should favor protecting user data and project integrity, even if they require a little more implementation effort.

---

# 📌 Related Chapters

⬅ Previous

Chapter 7

API Design

➡ Next

Chapter 9

Database Layer

---

# ⭐ Golden Rule

Authenticate every identity.

Authorize every action.

Trust nothing by default.

---

# End of Chapter

"Security is strongest when it becomes a natural part of every feature."