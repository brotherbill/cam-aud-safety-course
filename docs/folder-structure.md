# Folder structure and asset trees

A clean, predictable folder structure is the backbone of a stable C + A workflow.  
If the structure is correct, the tools can protect you.  
If the structure is wrong, nothing can.

---

## Canonical project structure (v1)

Every project follows this exact layout:

```text
PROJECT_ROOT/
  EDIT/
  ARCHIVE/
  FINAL/
```

### **EDIT/**
- Active working files  
- Safe to delete at any time  
- Recreated during rehydration  
- Contains *no* long‑term truth  

### **ARCHIVE/**
- Dehydrated, versioned snapshots  
- This is the **source of truth**  
- Must be stable, clean, and permanent  
- Never “tidy up” casually  

### **FINAL/**
- Deliverables only  
- MP4  
- Smart Player packages  
- Caption bundles (EN/ES/DE)  
- Multilingual audio variants  

Nothing else belongs here.

---

## Version 1 — Single asset tree

v1 uses a **single asset tree**:

- One root per project  
- One EDIT/  
- One ARCHIVE/  
- One FINAL/  

This keeps the workflow deterministic and easy to reason about.

---

## Version 2 — Multi‑tree (future)

v2 may support:

- SSD/HDD splits  
- NAS or network storage  
- Cloud‑backed asset pools  
- Multiple asset trees per project  

But v1 discipline is the foundation that makes v2 possible.

---

## Naming conventions

- Use clear, machine‑friendly names  
- Avoid spaces where possible  
- Include language codes where relevant (`en`, `es`, `de`)  
- Keep FINAL outputs clearly labeled by version and language  

A clean structure enables clean automation.
