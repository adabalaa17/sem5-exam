# Sem 5 Exam Space

A standalone exam-notes website for Ajay — Osmania University BSc MECs,
Semester 5, December 2026 examinations.

Everything is in **one file**: `index.html` (inline CSS + JavaScript,
no external assets). It works fully offline.

## What's inside

- Exam timetable (all papers 2:00–5:00 PM) with a live countdown to the next paper
  - English — Tue 15 Dec 2026
  - Second Language — Thu 17 Dec 2026
  - Generic Elective — Sat 19 Dec 2026
  - Electronics — Mon 21 Dec 2026
  - Mathematics (Linear Algebra) — Wed 23 Dec 2026
  - Computer Science (Programming in Java) — Mon 28 Dec 2026
- A tab for each of the six subjects
- Revision topic checklists (ticks are saved in the browser via localStorage)
- A notes box at the bottom of every subject (auto-saved in localStorage)
- English book-style reader with page turning (side arrows, page numbers, swipe):
  - *The Lotus* by Toru Dutt — 5 pages + exam notes
  - *Solitude* by Henry David Thoreau — 5 pages + exam notes
- English syllabus (Units 1–3) and Maths Linear Algebra unit-wise syllabus

## How to run

### Option 1 — just open the file

Double-click `index.html`, or open it in any browser. No server needed.

### Option 2 — serve it on your own server

```bash
cd sem5-exam-repo
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.
(On your server, use your server's IP/domain and the port you choose,
e.g. `python3 -m http.server 8080`.)

Any static host also works — copy `index.html` to your web root
(nginx, Apache, GitHub Pages, etc.). No build step, no dependencies.

## Notes

- Checklist ticks and notes are stored per-browser in `localStorage`,
  so they stay on the device/browser where you wrote them.
- The Maths syllabus summary came from Gemini Hydrogen (12 Dec 2026);
  match it once with the official college syllabus.
