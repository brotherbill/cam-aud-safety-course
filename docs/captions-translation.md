# Captions, translation, and multilingual audio

This document defines the safe, repeatable workflow for captions, translation, and AI‑synthesized audio.

---

## 1. Remove Dynamic Captions

Dynamic Captions are visually attractive but structurally unsafe:

- inconsistent styling  
- fragile timing  
- poor translation behavior  
- difficult to lint  
- difficult to rehydrate  

**Rule:** remove all Dynamic Captions from the timeline.  
Replace them with standard captions driven by Audiate + Camtasia.

---

## 2. Generate clean English captions

English captions are the **source of truth** for all languages.

Steps:

- Use Audiate to generate the transcript.  
- Clean filler words and transcription errors.  
- Ensure timing aligns with the spoken audio.  
- Export SRT/VTT as needed.  
- Validate in Camtasia.

---

## 3. Translate captions (EN → ES → DE)

- Translate English captions into Spanish and German.  
- Preserve timing; only text changes.  
- Validate line breaks and readability.  
- Store translated files in a predictable location.

Once EN → ES → DE works, additional languages follow the same pattern.

---

## 4. Rehydrate multilingual captions

When rehydrating a project:

- Place EN/ES/DE caption files in the correct folder locations.  
- Run the linter to confirm:
  - all expected languages exist  
  - naming conventions are correct  
  - no missing or orphaned files  

---

## 5. Fixing a caption months later

This is the **real test** of workflow stability.

1. Rehydrate from `ARCHIVE/`.  
2. Fix the typo in English.  
3. Re‑export English captions.  
4. Re‑translate to Spanish and German.  
5. Re‑import ES/DE captions.  
6. Run the linter.  
7. Rebuild FINAL assets (MP4, Smart Player, captions).  
8. Archive a new dehydrated snapshot.

You can safely make changes forever without drift.

---

## 6. AI‑synthesized Spanish and German audio

Using the English captions as the source:

- Generate Spanish AI audio.  
- Generate German AI audio.  
- Align synthesized audio with the timeline.  
- Validate sync against captions.

This enables multilingual playback without re‑recording.

---

## 7. Rebuilding multilingual FINAL assets

Export into `FINAL/`:

- MP4 (English audio + captions)  
- MP4 (Spanish audio + captions)  
- MP4 (German audio + captions)  
- Smart Player packages  
- Caption bundles (EN/ES/DE)

Multilingual support becomes a **repeatable, safe, deterministic** process.
