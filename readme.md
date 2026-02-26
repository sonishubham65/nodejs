# Node.js Express Starter 🚀

A modern Node.js backend setup with:

- ESLint (Flat Config)
- Prettier (separate formatter)
- CSpell (spelling checks)
- Husky + lint-staged (pre-commit enforcement)
- ES Modules

---

## 📦 Requirements

- Node.js >= 18

---

## 📥 Installation

```bash
npm install
```

---

## ▶️ Run the App

```bash
npm start
```

Server runs on:
http://localhost:3000

---

## 🧹 Code Quality

Run lint:

```bash
npm run lint
```

Fix lint issues:

```bash
npm run lint:fix
```

Format code:

```bash
npm run prettier
```

Run spell check:

```bash
npm run spell
```

---

## 🔒 Pre-Commit Checks

Before every commit:

- ESLint runs
- Prettier formats staged files
- CSpell checks spelling

If something fails, the commit is blocked.

---

## 🤖 CI Integration

In your CI pipeline (GitHub, Bitbucket, GitLab, etc.), run:

```bash
npm ci
npm run lint
npm run spell
```

Optional formatting check:

```bash
npx prettier --check .
```

---

## 🧠 Why This Setup?

- Clean separation between formatting and linting
- Modern ESLint Flat Config
- Enforced quality before commit
- CI-ready
- Lightweight and scalable

---

## 📄 License

ISC
