# AIM QBank v1.0

Minimal, mobile-first MBBS MCQ practice website.

## Included
- Subject → topic → MCQ practice flow
- Answer checking and explanation display
- Local tracking: attempted questions and accuracy
- Progress saved in this browser using localStorage
- ZIP import (JSON files inside ZIP) and direct JSON import
- Responsive layout and basic PWA service worker

## Important: question-bank import format
The final Anatomy extraction ZIP has not yet been supplied to this build. The importer currently reads JSON files from a ZIP and expects each question to contain:
```json
{
  "id": "anat-001",
  "subject": "Anatomy",
  "topic": "Upper limb",
  "question": "Which nerve supplies ...?",
  "options": [
    {"value": "A", "label": "Option A"},
    {"value": "B", "label": "Option B"},
    {"value": "C", "label": "Option C"},
    {"value": "D", "label": "Option D"}
  ],
  "correctAnswer": "B",
  "explanation": "Explanation text."
}
```
It also accepts `choices`, `answers`, `stem`, `text`, `answer`, `correct`, `key`, `solution`, `rationale`, `chapter`, and `subtopic` aliases. If the extracted ZIP uses another schema, the importer must be adapted after inspecting the actual ZIP. It deliberately does not claim to have imported or verified the unseen final ZIP.

## Deploy to GitHub Pages (Android-friendly)
1. Create a new public GitHub repository named `aim-qbank` (or your preferred name).
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md` to the repository root.
3. Open repository Settings → Pages → deploy from branch `main`, folder `/ (root)`.
4. Wait for deployment and open the published Pages URL.

## Data and privacy
Question data and progress stay in browser localStorage on this device. Clearing site data can erase them. This version has no login, cloud sync, or cross-device progress sync. Export/backup is not yet implemented; do not clear browser data if you need to preserve progress.

## Current limitations
- ZIP import depends on JSZip CDN being reachable on first load.
- Only JSON question files inside ZIPs are parsed; TXT/PDF files are not imported.
- No timer, bookmark, wrong-answer review, random test or progress export in v1.0.
- Verify answer-key field mapping against the final source dataset before relying on it for exams.


## Anatomy QBank compatibility update
The importer now supports the uploaded Anatomy extraction schema:
- Root-level JSON array of question records
- `stem` as the question text
- `options` as an object keyed A/B/C/D
- `correct_option` as the answer key
- `lesson` as the topic (subject defaults to Anatomy)
- `source_solution_text` / `explanation_from_pdf` as explanation
- `question_number` as part of a stable question ID

Records without at least two options or without an answer matching an option are skipped and counted in the import summary. The supplied final QC report states 858 retained records; the importer does not silently invent missing options or answers.
