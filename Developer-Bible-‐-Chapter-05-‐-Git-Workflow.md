# 💻 ZTTL Developer Bible

# Part I
## Foundation

# Chapter 5
## Git Workflow

---

# Why This Matters

Version control is the backbone of professional software development.

A well-defined Git workflow ensures that every change is traceable, reversible and collaborative.

Every commit becomes part of the history of ZTTL.

---

# Philosophy

Commit with purpose.

Every commit should represent a meaningful improvement to the project.

Git is not just a backup system.

It is the history of every decision made during development.

---

# Development Branches

Recommended branches:

- main
- develop
- feature/*
- hotfix/*
- release/*

Each branch has a specific responsibility.

---

# Branch Rules

## main

Contains only stable production-ready code.

---

## develop

Contains completed features waiting for release.

---

## feature/*

Used for individual features.

Examples:

- feature/search
- feature/timeline
- feature/characters

---

## hotfix/*

Critical fixes for production.

---

## release/*

Preparation for upcoming releases.

---

# Commit Messages

Use clear and descriptive commits.

Examples:

- Add character search
- Improve timeline filtering
- Fix dungeon gallery layout
- Update API documentation

Avoid vague messages like:

- Update
- Fix
- Changes
- Test

---

# Pull Requests

Every pull request should include:

- Purpose
- Summary
- Testing completed
- Related issue
- Screenshots (if UI changes)

---

# Code Reviews

Every review should verify:

- Readability
- Performance
- Security
- Accessibility
- Documentation
- Coding Standards

---

# Merge Strategy

Prefer:

- Squash Merge for small features
- Merge Commit for larger milestones

Maintain a clean Git history.

---

# Release Process

Each release should include:

- Version Number
- Release Notes
- Tested Features
- Bug Fixes
- Documentation Updates

---

# Versioning

Follow Semantic Versioning.

Examples:

- v1.0.0
- v1.1.0
- v1.2.5
- v2.0.0

---

# 🎯 ZTTL Implementation

Tools

- Git
- GitHub

Documentation

- Release Notes
- Development Log
- Changelog

Automation

- Pull Request Checks
- Linting
- Testing
- Build Verification

---

# 👨‍💻 Developer Notes

Git history should tell the story of the project.

Anyone reviewing the repository should understand how ZTTL evolved over time.

---

# 📌 Related Chapters

⬅ Previous

Chapter 4

Coding Standards

➡ Next

Chapter 6

Backend Architecture

---

# ⭐ Golden Rule

Never commit code you would not be proud to revisit later.

---

# End of Chapter

"Every commit is a page in the story of ZTTL."