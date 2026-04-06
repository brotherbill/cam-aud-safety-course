# Recording and editing topologies

This workflow supports four stable recording/editing topologies.  
Each topology is safe, repeatable, and validated by the linter + dehydrator pipeline.

---

## Topology 1 — Record on Windows → Edit on same Windows machine

- Record with Camtasia Recorder (Windows).
- Edit in Camtasia (Windows).
- Round‑trip with Audiate (Windows).
- Dehydrate, export, and archive from the same machine.

This is the **gold standard**: simplest, most stable, least friction.

---

## Topology 2 — Record on Windows → Edit on different Windows machine

- On Machine A, record with Camtasia Recorder (Windows).
- In Camtasia on Machine A:  
  **File → Export → Zipped Project**.
- Transfer the ZIP to Machine B.
- On Machine B: unzip into `EDIT/`, open in Camtasia, and edit.
- Use dehydrator, linter, and exporter on Machine B.
- Archive dehydrated snapshots in `ARCHIVE/`.

**Never** copy raw project folders between machines.  
Always use **Zipped Project**.

---

## Topology 3 — Record on Mac → Edit on Windows

- Use **Camtasia Recorder for Mac** to capture.
- On Mac Camtasia:  
  **File → Export → Zipped Project**.
- Transfer the ZIP to Windows.
- On Windows: unzip into `EDIT/`, open in Camtasia (Windows), and edit.
- All editing, Audiate round‑trip, and exports happen on Windows.

**Mac = recorder only.**  
Editing on Mac is not supported.

---

## Topology 4 — Record on Linux → Edit on Windows

- Use **any stable Linux capture app**:
  - OBS Studio (popular)
  - SimpleScreenRecorder
  - Kooha
  - GNOME recorder
  - ffmpeg CLI
- Export clean MP4 or MKV.
- Transfer to Windows.
- Import into Camtasia (Windows) and edit.
- Use Audiate, dehydrator, linter, and exporter on Windows.

**Linux = capture only.**  
Editing happens on Windows.

---

## Unsupported / unsafe topologies

### ❌ Parallels on Mac  
Not viable for C + A tools:

- Timing jitter  
- GPU virtualization drift  
- Audio latency  
- File system inconsistencies  
- Broken Audiate round‑trip  
- Corrupted Smart Player exports  

### ❌ Camtasia for Mac as an editor  
Not the right tool:

- Missing features  
- Different timeline semantics  
- Different metadata  
- No stable Audiate round‑trip  
- Drift‑prone  

---

## Platform doctrine summary

- Record anywhere.  
- **Edit only on Windows.**  
- Use **Zipped Project** for cross‑machine transfer.  
- Keep Windows Camtasia + Audiate on **latest versions**.
