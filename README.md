# Timetable Maker

A frontend-only web app. Upload a photo of a class schedule (like the BISU table), review the subjects, and download a weekly timetable (Mon–Sat grid, like the BEED 1 layout) as a **JPG**.

No backend, no database, no build step. Everything runs in the browser.

## Features

- Upload a schedule image (PNG/JPG)
- In-browser OCR (Tesseract.js) to pull out times and days
- Editable subject table to correct anything OCR misses
- Auto-generated weekly timetable: Monday–Saturday, 8:00–5:00, lunch band at 12:00–1:00
- Color-coded subjects, overlapping classes shown side by side
- Editable section title and class adviser
- One-click **Download JPG**
- "Load sample" button with the BEED 1 schedule

## Tech stack

| Need | Choice | Why |
|---|---|---|
| UI | Plain HTML + CSS + JavaScript (one `index.html`) | Fastest to build, zero setup, deploys as a static site |
| Image reading | [Tesseract.js](https://github.com/naptha/tesseract.js) (CDN) | OCR in the browser, no server |
| Timetable drawing | HTML Canvas | Draws the exact grid and exports a real JPG with `toBlob` |
| Hosting | Vercel (static) | Free, auto-deploys from GitHub |

**Growing the project later:** move to **Vite + React + Tailwind CSS**. Keep the same OCR and Canvas logic, and split it into components (`Uploader`, `SubjectTable`, `TimetableCanvas`).

## Project structure

```
schedule-maker/
├── index.html   # the whole app
└── README.md
```

## Run locally

Open `index.html` in a browser. Or run a local server:

```bash
npx serve .
```

## How to use

1. Click **Choose file** and select your schedule image, then **Read image**.
2. Check the subject table. Fix codes, rooms, teachers and meetings.
3. Meeting format: `M 8:00-10:00 AM, TH 1:00-2:00 PM`
   - Days: `M`, `T`, `W`, `TH`, `F`, `SAT`
   - Times without AM/PM: 1–6 are treated as PM, 7–11 as AM. Use `NN` for noon.
4. Set the title (e.g. `BEED 1`) and adviser, then **Generate timetable**.
5. Click **Download JPG**.

## Push to GitHub

```bash
cd schedule-maker
git init
git add .
git commit -m "Initial commit: Timetable Maker"
git branch -M main
# create an empty repo named schedule-maker on github.com first, then:
git remote add origin https://github.com/<your-username>/schedule-maker.git
git push -u origin main
```

## Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New → Project** and import `schedule-maker`.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Click **Deploy**. Every `git push` to `main` redeploys automatically.

Or with the CLI:

```bash
npm i -g vercel
vercel --prod
```

## Notes and limits

- OCR on photos of tables is approximate (angled shots, glare, merged cells). Always review the table before generating.
- OCR needs an internet connection the first time (it downloads the language data).
- Your image never leaves your device.

## Roadmap

- Auto-crop and straighten photos before OCR
- Save/load schedules with localStorage
- PNG/PDF export, more color themes
- Vite + React + Tailwind rewrite
