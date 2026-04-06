# Stable C + A workflow

The goal: a workflow that is **easy, stable, repeatable, and safe**.

---

## 1. Build

- Create a new project under `EDIT/`.
- Ingest recordings (Windows, Mac ZIP, or Linux capture).
- Set up tracks, markers, and basic structure.

---

## 2. Edit

- Perform normal editing in Camtasia (Windows).
- Use Audiate for transcript‑based editing where appropriate.
- Keep changes small and deliberate.

---

## 3. Validate

Run the linter to check:

- Folder structure  
- Asset links  
- Naming conventions  
- Caption presence/placement  

**Validation beats debugging.**

---

## 4. Dehydrate

- Run the dehydrator to create a minimal, portable snapshot.
- Store the dehydrated package in `ARCHIVE/`.

This snapshot is your “last known good” state.

---

## 5. Export

Export final deliverables into `FINAL/`:

- MP4  
- MP4 + Smart Player  
- Caption bundles  
- Multilingual variants  

`FINAL/` contains **only** deliverables.

---

## 6. Wipe

- Delete the entire `EDIT/` project folder.
- Prove that the working copy is disposable because ARCHIVE/ is correct.

---

## 7. Rehydrate

- Run the rehydrator using the dehydrated snapshot in `ARCHIVE/`.
- Rebuild the project into `EDIT/`.
- Open in Camtasia and confirm everything loads cleanly.

---

## 8. Edit again

- Make a small change (e.g., fix a typo, adjust timing).
- Re‑run the linter.
- Confirm no structural issues.

---

## 9. Export again

Rebuild `FINAL/` assets:

- MP4  
- Smart Player  
- Captions  
- Multilingual variants  

Confirm outputs match expectations.

---

## 10. Archive

- Store the new dehydrated snapshot in `ARCHIVE/` with a clear version label.
- Optionally keep prior snapshots for rollback.

If you can do this cycle repeatedly without surprises,  
your workflow **just works**.
