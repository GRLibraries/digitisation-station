# Digitisation Station Dashboard

Interactive web dashboard for Georges River Libraries Hurstville Digitisation Station.

## Overview

This React-based dashboard provides patrons with:
- **Equipment guides** — step-by-step instructions for VHS/DVD and audio equipment
- **User workflow guides** — goal-oriented paths ("I want to convert VHS home movies")
- **AI-powered translation** — 13 community languages via Anthropic API
- **Terms and copyright acknowledgement** — welcome screen with Australian Copyright Act information

## Project Structure

```
digitisation-station/
├── src/
│   ├── App.jsx           # Main React component (all-in-one)
│   └── main.jsx          # Entry point
├── index.html            # HTML shell
├── vite.config.js        # Vite configuration
├── package.json          # Dependencies
├── README.md            # This file
└── .gitignore           # Git exclusions
```

## Setup & Installation

### Prerequisites
- Node.js 16+ and npm/yarn
- A GitHub account (to push to repository)

### Local Development

1. **Clone or download this repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/digitisation-station.git
   cd digitisation-station
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```
   Opens at http://localhost:3000

4. **Build for production**
   ```bash
   npm run build
   ```
   Output in `dist/` directory

## Features

### Equipment Guides
- **VHS / DVD Digitisation Setup** — Blackmagic ATEM Mini Pro ISO + LG 3850R-Z243R
- **Tascam CD-A580** — audio cassettes and CDs to USB MP3

### User Workflows
- Convert VHS home movies
- Save audio cassette recordings
- Copy audio CDs to USB
- Copy home-made DVDs
- Create a family history archive

### Translation
- 13 languages: Chinese (Simplified/Traditional), Arabic, Greek, Korean, Vietnamese, Italian, Hindi, Filipino, Spanish, Nepali, Portuguese
- Uses Anthropic Claude API for high-quality translations
- Preserves brand names and technical labels

### Welcome & Terms
- Station rules (booking, media handling, liability)
- Australian Copyright Act 1968 (Cth) format shifting requirements
- Checkbox acknowledgement before access

## Design System

- **Font**: Work Sans (Google Fonts)
- **Primary color**: #00A99D (teal)
- **Secondary**: #007A70 (dark teal)
- **Page background**: #F9FAFB
- **Cards**: white, 2px solid light teal border
- **Buttons**: pill-shaped (border-radius: 9999px) with smooth transitions

## Data Structure

All equipment, workflows, formats, steps, and tips are embedded in the `MACHINES` and `WORKFLOWS` constants. To update content:

1. Edit the relevant constant in `src/App.jsx`
2. Run `npm run dev` to test
3. Commit and push

## API Integration

Translation uses the Anthropic API endpoint (`/v1/messages`) with `claude-sonnet-4-20250514` model.

**Note**: API calls are made client-side. For production, consider implementing a backend proxy to hide API keys.

## Deployment Options

### Vercel (recommended for React)
```bash
npm install -g vercel
vercel
```

### GitHub Pages
```bash
npm run build
# Follow GitHub Pages setup for static hosting
```

### Docker
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install && npm run build
EXPOSE 3000
CMD ["npm", "run", "preview"]
```

## Copyright & Licensing

Content is specific to Georges River Libraries. Modify brand names, rules, and copyright guidance as needed for your institution.

## Contact & Support

For updates or issues, contact the library's digitisation station coordinator.

---

**Last updated**: May 2026
