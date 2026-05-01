# Quick Start Guide

## For Local Development

```bash
# 1. Make sure you have Node.js installed
node --version  # Should be v16 or higher

# 2. Install dependencies
npm install

# 3. Start dev server
npm run dev

# 4. Open http://localhost:3000 in your browser
```

## To Push to GitHub (First Time)

```bash
# 1. Create a repo on github.com/new

# 2. In your project folder:
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main

# Done! Your code is now on GitHub
```

## To Deploy (Vercel)

```bash
# Option 1: Via Vercel website
# 1. Go to vercel.com
# 2. Import your GitHub repo
# 3. Click Deploy

# Option 2: Via Vercel CLI
npm install -g vercel
vercel
```

## File You'll Edit Most

**`src/App.jsx`** — contains all:
- Station rules
- Copyright information
- Equipment guides (VHS, Tascam)
- User workflows
- Translation languages

Everything else (vite.config.js, package.json, index.html) should stay as is.

---

See `GITHUB_SETUP.md` for detailed instructions and troubleshooting.
