# ATMIA Education — Scholarship Quiz

Live event scholarship lead capture quiz for ATMIA Education.

**"Excellence is our Passion" — ISO 9001:2008 Certified Education Consultancy**

## What it does

- 7-question randomized quiz across 3 courses (BBA, MBA, MBBS)
- Students score 50%+ → win a randomized scholarship between $950 and $1,700
- Headline advertises "Scholarship Worth up to $10,000"
- Form submissions auto-flow to your Google Sheet (already configured)
- Sound effects, confetti, leaderboard, timer — full event-grade experience

## Quick start (run locally)

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Deploy to Vercel (recommended for live events)

See **DEPLOY-VERCEL.md** for step-by-step instructions.

## Admin shortcuts (during event)

- `Ctrl + Shift + R` — instant reset (between students)
- `Ctrl + Shift + L` — download all leads as CSV (local backup)
- `Ctrl + Shift + B` — toggle leaderboard sidebar

## Lead capture

Submissions automatically POST to the Google Apps Script webhook configured in `src/AtmiaQuiz.jsx` (line 144). Leads appear in your linked Google Sheet in real-time.

To change the destination Google Sheet, update the `SUBMISSION_WEBHOOK` constant.

## File structure

```
.
├── index.html              # HTML entry point
├── package.json            # Dependencies
├── vite.config.js          # Build configuration
├── public/
│   └── favicon.svg         # ATMIA-branded favicon
└── src/
    ├── main.jsx            # React mount point
    └── AtmiaQuiz.jsx       # The entire quiz application
```

---

ATMIA Education · Your trusted partner for global education
