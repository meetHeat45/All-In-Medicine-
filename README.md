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


## Safe QBank import
Imports now preview the number of valid, new, duplicate, and invalid questions before saving. Duplicate detection checks both question IDs and normalized question text plus option content, including duplicates within the same import. Existing questions and study progress are preserved; duplicate records are skipped.


## PWA installation and Android APK
- The web app is configured as an installable PWA with 192px and 512px icons, maskable icon metadata, standalone display, and service-worker precaching.
- Deploy the files to GitHub Pages over HTTPS, then open the canonical site URL in Chrome on Android and use the browser menu > Install app (or Add to Home screen).
- To create a proper Android APK/AAB, use PWABuilder at https://www.pwabuilder.com/ with the deployed PWA URL. Choose Android > Generate Package and create a signed package. Keep the signing keystore and passwords private and backed up.
- For full-screen Trusted Web Activity verification, deploy the generated `assetlinks.json` at the domain root under `/.well-known/assetlinks.json`. Its package name and SHA-256 certificate fingerprint must exactly match the generated APK signing certificate. GitHub Pages supports this only if the repository serves the `.well-known/assetlinks.json` path from the site root; verify the final URL returns the JSON directly.
- The APK build/signing step is performed by PWABuilder; this repository does not contain a prebuilt APK or signing key.


## Confirmed duplicate cleanup
- Profile > Duplicate Manager scans exact matching question text/options/answer within the same subject.
- Cleanup requires a preview confirmation and a second final confirmation in the app.
- A pre-cleanup JSON backup download is triggered before deletion.
- The most complete duplicate record is retained, prioritising an attached image and explanation. Attempt records are merged where possible; bookmark and flag references are remapped.
- Near-duplicates with different wording are not automatically deleted. Review the backup before cleanup and keep it safe.


## Tutor feedback and session resume
- In tutor mode, selecting an option immediately marks the selected answer correct/incorrect and highlights the correct option.
- `Check answer` now reveals the detailed explanation; answer checking and explanation display are separate actions.
- The active session question sequence, current index, answers, and explanation state are saved locally and restored on app reopen/refresh.
- Completed sessions clear the resume point. Exiting an unfinished session preserves it for the next launch.
- Exam mode retains delayed feedback until test submission.


## Session resume fix
- Re-entering the same subject/topic after exiting practice now restores the saved question position, answers, and explanation state instead of starting at question 1.
- Starting a different topic or question sequence starts a new session; existing saved resume state is not applied to a different topic.


## Home-first session resume behaviour
- App launch always opens the Home screen; saved practice sessions are not opened automatically.
- The Home screen Continue studying card reads the saved in-progress session and its Resume button restores the exact saved question position.
- Choosing a topic from the library starts a fresh session at question 1.


## Temporary subject deletion
- Profile > Temporary subject removal lets the user select and delete one subject deck from this device.
- Requires two confirmations and starts a pre-deletion JSON backup download.
- Removes that subject's questions, question-level attempts, bookmarks and flags; filters deleted question IDs from session history and clears a saved resume session if it contains deleted questions.
- Other subjects and their records are retained. This is a local-device action and does not sync to other devices.

## Image-aware QBank import and complete subject deletion (v1.6)
- ZIP imports now read PNG, JPG/JPEG, WebP and GIF assets and embed the matching figure in its question record.
- Figure matching supports `figure_assets` paths and `source_pdf_pages` using `figures/source_page_###.png` (or root-level `source_page_###.png`).
- The import preview reports images included with new questions and images that will be attached to existing duplicate questions.
- Re-importing a question already present can now enrich that record with a missing image without duplicating it or replacing its answer/progress.
- Deleting a subject removes all its question records (including embedded images), attempt records, bookmarks, flags, matching history and active resume data, plus subject-scoped import metadata when present. Other subjects are retained.
- A safety backup is downloaded before deletion. Re-importing the deleted subject is treated as a fresh deck because its question IDs and fingerprints are no longer present in the active database.


## v1.13 — Separate Step and Arrow MCQ libraries
- Library now has two independent sections: **Step MCQs** and **Arrow MCQs**.
- Importing from the Library targets the currently selected bank; importing from Profile uses its explicit destination selector.
- Imported question records carry a `bank` field, and their IDs are bank-prefixed so the same MCQ can exist in both banks without sharing attempt records.
- Subject/topic browsing and coverage counts are scoped to the selected bank. Dashboard and overall analytics continue to show combined totals.
- Existing records without a bank label are assigned to **Step MCQs** on first load. Existing question IDs and attempt history are not rewritten or cleared.
- Older backup records without a bank label are restored into Step; records with bank labels retain their bank.
- Service-worker cache key updated to v1.13 to trigger the new app shell.
