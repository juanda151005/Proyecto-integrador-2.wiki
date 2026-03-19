# 🎨 Django Style Guide

Code formatting and lint rules.

Equivalent to Prettier + ESLint for Django.

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| `black` | Code formatter |
| `isort` | Import order |
| `flake8` | Linter |
| `pytest` | Tests |

---

## 📦 Installation

```bash
pip install black isort flake8 pytest
```

---

## 🎯 Formatting Rules

Run before every commit:

```bash
black .
isort .
flake8
```

Rules:

- Line length = 88
- `snake_case` for variables and functions
- `PascalCase` for classes
- No unused imports

---

## 📦 Import Order

1. Python standard library
2. Django
3. Third party
4. Local apps

`isort` must enforce this automatically.

---

## ⚫ Black

Format code automatically.

```bash
black .
```

Never disable black for the project.

---

## 🧹 Flake8

Check for code errors and style violations.

```bash
flake8
```

Detects:

- Unused imports
- Bad practices
- Long lines
- Syntax errors

---

## ⏱️ When to Format

- Before commit
- Before PR
- Before merge to `dev`
- Before merge to `main`
- In CI pipeline

---

## ❌ Forbidden

- Business logic in views
- Secrets hardcoded in code
- Missing migrations
- One monolithic app
- One big `settings.py`
- Unformatted code
- No tests

---

## ✅ Required

- One app per feature
- Services layer
- Serializers
- Tests
- `.env` file
- `black`
- `flake8`
- `isort`
- PR review before merge
