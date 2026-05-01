# How to Push This Project to GitHub

Follow these steps to get your Digitisation Station dashboard on GitHub.

## Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. **Repository name**: `digitisation-station` (or your preferred name)
3. **Description**: "Interactive dashboard for Georges River Libraries Hurstville Digitisation Station"
4. Choose **Public** or **Private**
5. Do NOT initialize with README, .gitignore, or license (we already have these)
6. Click **Create repository**

## Step 2: Clone This Project Locally

If you haven't already:
```bash
# Download the project files from the outputs folder
# Extract them into a folder on your computer
cd digitisation-station
```

## Step 3: Initialize Git & Connect to GitHub

```bash
# Initialize git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: Digitisation Station dashboard"

# Add your GitHub repo as the remote origin
# Replace YOUR_USERNAME and REPO_NAME with your actual GitHub username and repository name
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

## Step 4: Install Dependencies Locally (Optional)

To test locally before deployment:

```bash
npm install
npm run dev
```

This opens http://localhost:3000 in your browser.

## Step 5: Deploy to Vercel (Recommended)

Vercel makes it easy to deploy React apps from GitHub:

1. Go to [vercel.com](https://vercel.com)
2. Sign up with your GitHub account
3. Click **New Project**
4. Select your `digitisation-station` repository
5. Click **Import**
6. No special configuration needed — Vercel auto-detects Vite
7. Click **Deploy**

Your live dashboard will be available at `https://YOUR_PROJECT.vercel.app`

## Step 6: Update Content

To update equipment guides, rules, or workflows:

1. Edit `src/App.jsx` in your GitHub repo (online editor or local)
2. Modify the `MACHINES`, `WORKFLOWS`, or `LANGUAGES` constants
3. Commit and push:
   ```bash
   git add src/App.jsx
   git commit -m "Update equipment guides"
   git push
   ```
4. Vercel auto-redeploys when you push

## Troubleshooting

### Git not found?
Install Git: https://git-scm.com/download

### npm not found?
Install Node.js: https://nodejs.org (includes npm)

### Error: "fatal: remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
```

### Vercel build fails?
1. Check that `package.json` exists in the root
2. Ensure `npm run build` works locally: `npm install && npm run build`
3. Check Vercel deployment logs for specific errors

## File Overview

```
digitisation-station/
├── src/App.jsx              # Main React component (all equipment, workflows, translation)
├── src/main.jsx             # React entry point
├── index.html               # HTML shell
├── package.json             # Node dependencies (React, Vite)
├── vite.config.js           # Vite build config
├── README.md                # Project documentation
├── .gitignore               # Files to exclude from Git
├── .github/workflows/       # GitHub Actions (optional CI)
└── GITHUB_SETUP.md          # This file
```

## Next Steps

- **Customize**: Edit rules, add your library's specific policies
- **Translation API**: Update Anthropic API call if you change the model or max tokens
- **Domain**: Set up a custom domain on Vercel for a professional URL
- **Styling**: Modify the design tokens in `ICONS` and `T` object if you want different colors

## Support

For issues with GitHub, Vercel, or deployment:
- GitHub Help: https://docs.github.com
- Vercel Docs: https://vercel.com/docs
- Node/npm: https://nodejs.org

---

Happy deploying! 🚀
