# AIM QBank — Mobile-first v2 foundation

A mobile-first MBBS and NEET PG MCQ practice PWA, with responsive tablet layout.

## Included
- Home dashboard with question counts, accuracy and streak
- Subject library and topic selection
- Random Recall, tutor practice and timed exam mode
- Custom tests, question palette, mark/flag and answer navigation
- Saved questions, incorrect questions and unattempted revision
- Overview, subject analysis, weak-topic analysis and study strategy
- Question search, image display where an image URL/data URL is supplied
- JSON and ZIP (JSON-inside-ZIP) question import
- Export and merge-based backup restore
- Local profile name and daily target
- IndexedDB-backed question-bank storage (supports larger banks than the browser's small localStorage quota)
- Automatic one-time migration from the existing `aim_qbank_v1` and `aim_qbank_features_v1` localStorage data; legacy keys are left untouched
- Subject-scoped question IDs to prevent collisions between Anatomy, Physiology, Biochemistry and other subjects
- Subject inference from the JSON root metadata or filename when individual records omit the subject
- Service worker cache version bumped so the updated app shell is fetched
- Service worker cache cleanup restricted to AIM QBank's own cache namespace

## Deploy (Android-friendly)
1. Download and extract the ZIP.
2. In the GitHub repository, upload/replace `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md` in the repository root.
3. Commit the changes and wait for GitHub Pages to deploy.
4. Open the site and refresh. If an older version remains, close the installed PWA/browser tab and reopen after the service worker updates.

## Data safety
- The app retains the existing `aim_qbank_v1` localStorage key and question/attempt structure.
- New bookmarks, flags, session history and preferences are stored separately in `aim_qbank_features_v1`.
- Backup restore merges questions and attempts; it does not clear the existing question bank.
- Export a backup before clearing browser/site data or changing devices. Browser-local data does not automatically sync between devices.

## Import format
JSON may be a root array, `{ "questions": [...] }`, `{ "data": [...] }`, or a subjects/topics object. Each usable question needs question text, at least two labelled options and an answer matching an option. ZIP import reads JSON files inside the archive. ZIP reading currently loads JSZip from a CDN, so the first ZIP import requires internet access; direct JSON import works without it.

## Important limitations
- AI topic simplification is a clearly marked integration placeholder; no AI service or API key is bundled.
- Forum, video library, cloud sync, and generated explanations are not connected.
- Question images display when the imported record contains a usable image URL or data URL. ZIP-relative media extraction is not yet implemented.
- Exam results are recorded per question using the current latest-attempt data model; this is not a full immutable attempt-history analytics engine.
- Streak and accuracy use locally recorded attempts and are device-specific.
- This release is a feature-rich front-end foundation; test thoroughly with a copy of the live data before deploying to a production question bank.


## v2.0.2 responsive layout hotfix
- Subject cards now use one full-width column on phone-sized screens.
- Tablet layouts use two columns; wide desktop layouts use three.
- Service-worker cache version bumped so deployed clients can receive the CSS fix.


## v2.0.3 in-app back navigation
- Added a responsive back arrow in the app header on every non-home screen.
- Back from practice returns to the appropriate in-app section; back from a subject's topic list returns to the subject library.
- Browser/device Back is handled with History API states so it navigates within AIM QBank instead of unexpectedly exiting the app.
- Updated the app-shell cache version.


## Storage and Physiology import fix
This build stores the full question bank and feature state in IndexedDB. The first launch migrates the existing localStorage database into IndexedDB without clearing or overwriting the original localStorage keys. This avoids losing large imports when the combined question banks exceed localStorage quota. Do not clear browser/site data: IndexedDB and localStorage are both browser-local.

Question IDs created during import are namespaced by subject, preventing identical source IDs in different subjects from being treated as duplicates. Import now infers a missing subject from root JSON metadata or the JSON filename (for example, `AIM_Physiology_QBank.json`).

## Image-based QBank import (AIM Image Support v1.0)

AIM supports importing a ZIP containing one or more question-bank JSON files and image assets (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.avif`). Images are stored as blobs in the existing AIM IndexedDB database (`images` object store); the database upgrade is additive and does not clear the existing `state` store, questions, attempts, bookmarks, or history.

### Recommended ZIP layout

```text
AIM_Subject_QBank.zip
├── questions.json
└── images/
    ├── Q001.jpg
    └── Q002-ECG.png
```

A question can reference one or more images using `images` (preferred) or the legacy single `image` / `imageUrl` / `image_path` field. Each `images` entry can be a path string or an object with `src` (or `path` / `url`) and optional `caption` / `alt`.

```json
{
  "id": "CARDIO-001",
  "subject": "Medicine",
  "question": "Identify the ECG finding.",
  "options": ["A", "B", "C", "D"],
  "correctAnswer": "B",
  "explanation": "Source explanation",
  "images": [
    { "src": "images/Q002-ECG.png", "caption": "12-lead ECG" }
  ]
}
```

Absolute `https://` and `data:image/...` references remain supported. Relative paths are resolved against files in the same ZIP (including a basename fallback). Tapping an image opens it in a separate browser tab for closer inspection. Backup export now includes referenced imported image assets; backup restore merges them without clearing existing records.

**Important:** ZIP parsing currently uses the existing JSZip CDN dependency, so the library must have loaded at least once while online before ZIP import. Direct JSON imports with external image URLs do not require ZIP parsing. For fully offline first-time ZIP import, JSZip should later be bundled locally.
