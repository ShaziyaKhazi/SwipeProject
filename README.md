# Swipe AI Interview Assistant

A small React + Vite app implementing an AI-powered interview assistant prototype.

Features
- Interviewee tab: upload PDF resume, auto-extract name/email/phone, timed interview (2 Easy/2 Medium/2 Hard), per-question timers, pause/resume, and final AI-based scoring (mock scorer included).
- Interviewer tab: list of candidates, search, sort by score, candidate detail with per-question breakdown.
- Local persistence: state saved with `redux-persist` and `localforage` (IndexedDB). "Welcome Back" modal restores unfinished interviews.

Getting started

Prerequisites
- Node.js 18+ recommended
- npm (comes with Node)

Install

```powershell
npm install
```

Run in dev mode

```powershell
npm run dev
```

Build for production

```powershell
npm run build
```

Run tests

```powershell
npm test
```

Project notes
- The scorer provided in `src/services/scorer.js` is a mock heuristic scorer for local testing and demonstration. To integrate a real LLM (OpenAI, etc.), replace or wrap this module and store API keys securely.
- Large PDF parsing code can inflate bundle size. The app dynamically imports the resume parser when a user uploads a resume to reduce initial load. Consider moving parsing to a serverless endpoint for further optimization.

CI
- A sample GitHub Actions workflow is provided under `.github/workflows/ci.yml` to run `npm ci`, `npm run build`, and `npm test` on push.

License
- MIT
