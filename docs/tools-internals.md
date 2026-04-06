# Tools internals

The C + A support tools are engineered systems — not scripts, not hacks, not toys.  
They exist to make the workflow **safe, deterministic, and repeatable** for human editors.

---

## Technology stack

### **Supabase**
Backend for authentication, storage, and metadata.  
Provides secure, scalable, cloud‑backed infrastructure.

### **Dapper**
High‑performance, low‑magic data access for .NET.  
Deterministic, predictable, and easy to reason about.

### **WPF**
Windows Presentation Foundation for operator‑grade desktop UI.  
Stable, mature, and ideal for Windows‑only editing workflows.

### **Uno Platform Pro**
Cross‑platform UI strategy for future expansion.  
Allows shared logic while keeping Windows as the canonical editing environment.

### **C#**
Primary implementation language.  
Strong typing, long‑term maintainability, and a deep ecosystem.

---

## Design goals

- **Determinism** — Same input → same output, every time.  
- **Stability** — Tools fail loudly, not silently.  
- **Safety** — Linter + dehydrator protect editors from catastrophic mistakes.  
- **Scalability** — Works for solo editors and teams.  
- **Extensibility** — Foundation for v2 features (multi‑tree asset support, advanced metadata).

---

## Core tools

### **Linter**
Validates:

- folder structure  
- naming conventions  
- asset links  
- caption presence  
- multilingual completeness  

### **Name tool**
Enforces consistent, machine‑friendly naming across the project.

### **Folder tool**
Ensures canonical structure:

```
EDIT/
ARCHIVE/
FINAL/
```

### **Dehydrator**
Creates minimal, portable snapshots for long‑term archival.

### **Rehydrator**
Rebuilds full projects from dehydrated snapshots with zero drift.

### **Caption + translation helpers**
Support multilingual workflows and AI‑synthesized audio generation.

---

These tools exist for one purpose:  
**to make the human editor unstoppable.**
