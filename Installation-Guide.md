# 📦 ZTTL Installation Guide

> Official installation guide for Zelda The True Legend (ZTTL)

---

# Requirements

Before starting, install the following software:

- Git
- Node.js (Latest LTS)
- Visual Studio Code

Recommended

- GitHub Desktop
- Google Chrome
- Postman (optional)

---

# Clone Repository

```bash
git clone https://github.com/NickyLink22/zttl.git
```

Open the project folder.

---

# Install Dependencies

```bash
npm install
```

or

```bash
pnpm install
```

---

# Start Development Server

```bash
npm run dev
```

Open:

http://localhost:3000

---

# Project Structure

```
app/
components/
public/
styles/
data/
lib/
hooks/
types/
docs/
```

---

# Required Environment Variables

Create a file:

.env.local

Example

```
DATABASE_URL=

NEXT_PUBLIC_SITE_URL=

NEXTAUTH_SECRET=

NEXTAUTH_URL=
```

---

# Build Project

```
npm run build
```

---

# Production Preview

```
npm run start
```

---

# Code Style

- TypeScript
- ESLint
- Prettier

Always format before committing.

---

# Git Workflow

Create branch

↓

Develop feature

↓

Commit changes

↓

Push to GitHub

↓

Create Pull Request

↓

Review

↓

Merge

---

# Commit Convention

Examples

```
feat: add character page

fix: repair search

docs: update roadmap

style: improve homepage

refactor: optimize API
```

---

# Troubleshooting

Problem

Dependencies won't install

Solution

Delete:

node_modules

package-lock.json

Run:

```
npm install
```

---

Problem

Development server won't start

Solution

Verify:

Node.js version

Dependencies

Environment variables

---

# Recommended Extensions

Visual Studio Code

- ESLint
- Prettier
- GitLens
- Error Lens
- Tailwind CSS IntelliSense
- GitHub Pull Requests

---

# First Startup Checklist

☐ Clone repository

☐ Install dependencies

☐ Configure environment

☐ Start development server

☐ Open localhost

☐ Verify homepage

☐ Begin development

---

Status

🟢 Installation guide completed.

Waiting for development laptop.