# Safety principles

These principles define Version 1.  
They are the guardrails that make multi‑folder, multi‑source, multi‑platform workflows safe.

---

## 1. Small changes

- Make tiny, deliberate edits.  
- Avoid giant, unvalidated changes.  
- Every step should be reversible.

Small steps prevent catastrophic drift.

---

## 2. Validation over debugging

- Run the linter early and often.  
- Catch structural issues before they become corruption.  
- Treat validation as part of editing, not an afterthought.

Validation is cheaper than repair.

---

## 3. No surprises

- Prefer explicit steps over hidden automation.  
- Avoid “magic” features that hide state.  
- Make every important action visible and repeatable.

Surprises are the enemy of reproducibility.

---

## 4. Reproducibility

You must be able to:

1. Dehydrate  
2. Wipe `EDIT/`  
3. Rehydrate  
4. Rebuild `FINAL/`  
5. Get the same result  

If you can’t reproduce it, you can’t trust it.

---

## 5. Drift elimination

- Keep Camtasia + Audiate on latest versions.  
- Never edit on unsupported platforms (Mac, Parallels).  
- Use Zipped Project for all cross‑machine transfers.  
- Keep folder structures identical across machines.

Drift is silent corruption.

---

## 6. Archival integrity

- `ARCHIVE/` is sacred.  
- Dehydrated snapshots are the long‑term truth.  
- Never “clean up” ARCHIVE/ casually.  
- Label snapshots clearly for rollback.

Your archive *is* your safety net.

---

## 7. Human‑first, tool‑assisted

- Editors (humans) make decisions.  
- Tools enforce structure and catch mistakes.  
- The goal is not automation — it’s **fearless editing**.

Tools amplify humans; they don’t replace them.
