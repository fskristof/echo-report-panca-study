# EchoCore · Panca study

The by-hand Echo report (the public Pyodide version of `echo-report`) with a **patient repository in a shared
OneDrive folder**: several exams per patient, a patient browser, Előzmény (read-only earlier exams), protection
against two computers overwriting each other, and an Excel export. Green look, so it is never confused with the
public version.

Patient data (name, TAJ, reports) is written **only** to the folder chosen in Chrome. The website itself (`docs/`)
holds program code only.

## Setting up each study computer (once)

1. Install OneDrive and sign in with the account that holds the study folder (e.g. `Panca echo`).
2. In File Explorer, right-click the study folder → **Always keep on this device**. Chrome then reads real files,
   not cloud placeholders, and it also works if the internet drops for a moment.
3. Open the study page in **Chrome**: https://fskristof.github.io/echo-report-panca-study/ (bookmark it).
4. **Mappa kiválasztása** → choose the study folder → give this computer a name (e.g. "Echo labor 1").
   When Chrome asks, choose **Allow on every visit**. Otherwise, after a browser restart the page asks once
   (**Hozzáférés engedélyezése**).

Both computers must choose **the same** OneDrive folder.

If the patient list stays on "Betöltés…": Chrome's saved link to the folder can go bad on one computer (seen on a study
PC on 2026-11-25: blank list, nothing in the console; choosing the folder again fixed it). The page now gives every
call on that link 10 s and then asks to choose the folder again (**Mappa kiválasztása**, the same folder: nothing is
lost). If the folder itself is slow to read, after 20 s it shows **"A mappa olvasása szokatlanul sokáig tart"** with
**Mappa kiválasztása újra** (try first) and the OneDrive checks (running, signed in, not paused, step 2 on that
computer and Windows user), then **Újrapróbálás**.

One report layout only: **KAEC** (the study's reports go into PBEC, which has the same report box). There is no
place picker and no "Hol dolgozol ma?" question. Elbocsátás has no fixed day, so it gets no expected date.

## Daily use

- **Új beteg**: name, TAJ (checked), visit (Baseline / Elbocsátás / 1 hónap / 1 év / Egyéb), exam date → empty form.
- **Vizsgálat dátuma** (patient list): two days (either may stay empty) or **Ma / 7 nap / Ez a hónap** → only the
  patients with an exam in that period, with a count; in an opened patient the exams outside it are greyed.
- Click a patient → their exams. **Új vizsgálat** suggests the next missing visit and shows the expected date
  (from the baseline). **Megnyitás** = edit, **Előzmény** = view only.
- While editing, the clock button in the header (**Előzmény**) shows the patient's earlier exams next to the
  current values (changed values in bold).
- **Mentés** saves into the folder. The visit and date can be changed in the Fejléc; the file name follows them.
- **Vizsgálati megjegyzés** (green box in the Fejléc): saved with the exam, shown in Előzmény and the export, never
  in the lelet.
- **2 decimals for the study data**: EF, EDV, ESV, SV and every strain value are stored (`precise_values` in the exam
  file) and exported rounded to 2 decimals; the calculated EF / SV are worked out from the typed EDV / ESV. The boxes
  and the lelet keep the main program's rounding (EF 55 %). Exams saved before 2026-11-09 get these values in the
  export too (calculated from their typed numbers).
- **Exportálás (Excel)**: every exam in one table, one row per exam, every value (calculated ones too) as a column.
  A window first asks what goes in, with tick boxes: which visits (rows) and which data (columns, grouped as on the
  form, a whole group or field by field). TAJ, name, visit and exam date are always in it. The choice is remembered on
  that computer; a field that appears later is ticked by default.
  Rows can also be limited by post-processing: all exams, only the complete ones, or only the unfinished ones.
  Excluded exams stay out unless "Kizártak is" is ticked; "Postprocessing" and "Kizárva" columns say why.
- **Postprocessing**: worked out from the boxes, per exam: LV volumenek (EDV, ESV, 3D EDV / ESV),
  LV strain (GLS), LA strain (LASr, LAScd, LASct), RV strain (RV FWLS, RV GLS). "Mi számít késznek?"
  (patient list or the export window) ticks which fields must be filled (default: all but the 3D volumes; remembered
  on that computer). The patient's exam list shows ✓ Kész / Hiányos and each part; the switch "Vizit jelek:
  postprocessing szerint" colours the visit badges (green done, orange unfinished, red struck through excluded) and hides the visits that
  have not happened yet. "Mutat: Mind / Kész / Hiányos" shows only the patients whose exams are all done, or who
  have an unfinished one (excluded exams not counted).
- **Nem mérhető**: ticks on the Kizárva line, at its right end (LV strain, LA strain, RV strain) for a part that could not
  be measured (e.g. poor tracking). Saved with the exam (`not_measurable`), the part counts as done in the
  post-processing (its chip says "n.m."), shown in Előzmény and as a "Nem mérhető" column in the export. The boxes
  stay empty: no "-" is needed (a lone "-" in a strain box is dropped when the exam is opened).
- **RV strain**: the study measures RV FWLS and RV GLS. The RV septal strain box is hidden on the form unless an
  exam has a number in it (it was taken for the GLS; the 31 exams saved that way were moved to RV GLS on 2026-12-18).
- **Kizárva**: an exam (tick + reason under the Vizsgálati megjegyzés, saved with the exam) or a whole patient
  ("Beteg kizárása" in the patient's list, stored in `patient.json`, can be undone). Excluded exams are left out of
  the export and of the post-processing count; nothing is deleted.

## Two computers: what protects you

| Situation | What happens |
|---|---|
| The exam is open on the other computer | Yellow **Szerkesztés: <gép>** in the list; opening asks first (view only / open anyway) |
| The other computer saved the exam after you opened it | Saving stops: **Mégse / Mentés külön vizsgálatként / Felülírás** |
| Both saved within OneDrive's sync delay | OneDrive keeps both files; the list shows a red **Ütközés** with both versions to compare |
| A visit already exists, or the date is far from the expected one | A warning before saving |

**Working rule:** one exam is entered on one computer. Delete OneDrive conflict copies by hand in the folder after
choosing the right version (open it and save).

## Folder layout

```
<study folder>/
  <TAJ>/
    patient.json                  name, TAJ
    2026-11-09_baseline.json      one exam: boxes, texts, all values, report text, visit, date, who/when saved
    2026-11-12_1het.json          Elbocsátás (the file id stays "1het": it was called "1 hét" until 2026-11-09)
    2026-11-16_1het.lock.json     only while the exam is open for editing somewhere
```

## Building / updating

The study site is **separate from echo-report and pinned to one echo-report version** (`echo_pin.txt`, now
885b9d8 of 2026-11-05, the version the study started with). Changes in echo-report never reach the study by
themselves: the study site changes only when it is built here and pushed. Study fixes are developed and tested in
this repo only.

**Study fix** (`study/` changed: patient browser, look, saving; the usual case):

```bash
python3 build_study.py --study-only
```

It refreshes `docs/study` and the version in the study file URLs, and keeps the built page, its echo-report version
and the published password (no echo-report checkout or `gate_password.txt` needed).

**Full build from the pinned version** (e.g. after changing `patches()` or the password):

```bash
python3 build_study.py
```

It checks the pinned commit out into a temporary git worktree of the echo-report checkout (`~/Projects/Echo
dictation` or `~/Projects_cvc/Echo report dictation_CVC`, or `--echo <path>`), runs `build_public.py` there, copies
the result into `docs/`, adds `study/`, applies a few checked patches to `index.html` and removes the worktree.
The echo-report folder itself (its branch, unfinished work) is not touched. Rebuilding with the same pin gives the
same page.

**Taking a change of the main program into the study** (e.g. a calculation fix), on purpose only:

```bash
python3 build_study.py --echo-ref <commit>
```

Test it in test mode (below). If good: run it again with `--save-pin` (writes `echo_pin.txt`), then commit and push.
If not: `python3 build_study.py` puts the pinned version back. If the build stops with "a javítás helye 0× található",
the echo-report page changed where a patch goes: update `patches()` in `build_study.py`.

The study code lives in `study/`: `study.js` (storage, browser, Előzmény, export), `study.css` (look),
`logo.svg` (placeholder logo, replace with the final one).

**Testing without a real folder:** open the page with `?teszt&gep=Gep1` and, in a second tab, `?teszt&gep=Gep2`.
Both use the browser's own private storage as the "folder" (orange TESZT MÓD label). Never use it for study data.

Local preview: `python3 -m http.server 8811 --directory docs`, then http://localhost:8811/.

**Password screen:** the page asks for a password once per computer (then remembers it). It only keeps out
someone who opens the address by accident; patient data is never on the site anyway. The password lives in
`gate_password.txt` in this folder (one line, git-ignored, never published); the build puts only a salted SHA-256
fingerprint into the site. To change it: edit the file, rebuild, push. Every computer then asks for the new one.
`--no-gate` builds without the screen.

**Publishing an update:** rebuild, check locally, then `git add -A && git commit && git push`. GitHub Pages
redeploys in about a minute; the study files' fingerprint in their URLs makes both computers load the new version.
