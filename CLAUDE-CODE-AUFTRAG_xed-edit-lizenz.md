# Claude Code Auftrag: XED /Edit — Lizenz bereinigen

> **Verzeichnis:** `scripts/bin/XED-Edit/`
> **Ziel:** Saubere MIT-Lizenz ohne "All rights reserved", Copyright-Header in geänderten Dateien

---

## Aufgabe 1 — LICENSE-Datei ersetzen

Ersetze den **gesamten Inhalt** von `scripts/bin/XED-Edit/LICENSE` durch:

```
MIT License

Copyright (c) 2025 Microsoft Corporation
Copyright (c) 2026 Collective Context by XED.dev

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Was sich ändert gegenüber der aktuellen Datei:**

- "All rights reserved" entfernt (widerspricht MIT)
- Microsoft Copyright zuerst (chronologisch — sie sind das Original)
- Collective Context direkt darunter (gleiche Ebene, auf Augenhöhe)
- Lizenztext nur EINMAL (nicht doppelt — selbe Lizenz)
- Kein "XED /Edit Header", kein "Based on", kein "Fork" in LICENSE —
  das steht im About-Dialog und in der README

### Commit:

```
fix(license): clean MIT — single text, no "All rights reserved"
```

---

## Aufgabe 2 — Copyright-Header in geänderten .rs-Dateien ergänzen

In **jeder .rs-Datei die von XED /Edit verändert wurde**, füge UNTER
dem bestehenden Microsoft-Header eine Zeile hinzu.

**Aktueller Header (in allen .rs-Dateien):**

```rust
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.
```

**Neuer Header (NUR in Dateien die wir verändert haben):**

```rust
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.
// Modifications: Copyright (c) 2026 Collective Context by XED.dev
```

### Welche Dateien betroffen sind:

Prüfe mit `git log --name-only` welche .rs-Dateien seit dem Fork
verändert wurden. Stand jetzt sind das mindestens:

- `src/main.rs` — Ctrl+X Quit, Ctrl+K/U Kill/Unkill, --help/--version
- `src/tui.rs` — Ctrl+X Cut entfernt
- `src/draw_menubar.rs` — File→Exit Ctrl+X, Edit→Cut kein Shortcut, About-Dialog
- `src/state.rs` — kill_buffer, last_action_was_kill
- `src/buffer/mod.rs` — kill_line(), unkill() Methoden

**Regel:** Wenn `git log -- src/datei.rs` Commits von uns zeigt → Header hinzufügen.
Wenn die Datei nur Microsoft-Commits hat → NICHT anfassen.

**Der Microsoft-Header bleibt in ALLEN Dateien exakt erhalten.**
Wir fügen nur eine Zeile DARUNTER hinzu, wir ändern oder löschen nichts.

### Commit:

```
chore(license): add XED.dev copyright to modified source files
```

---

## Was NICHT geändert werden soll

- **Unveränderte .rs-Dateien** — kein Copyright-Header hinzufügen
- **About-Dialog** in `draw_menubar.rs` — bleibt wie er ist
- **Cargo.toml** — bleibt wie er ist
- **Keybindings** — keine Änderung an Ctrl+X, Ctrl+K, Ctrl+U
- **Kein anderer Code** — nur LICENSE + Header-Zeilen

---

## Checkliste

- [ ] LICENSE: Kein "All rights reserved" mehr
- [ ] LICENSE: Zwei Copyright-Zeilen, ein Lizenztext
- [ ] LICENSE: Microsoft zuerst, Collective Context darunter
- [ ] Geänderte .rs-Dateien: `// Modifications: Copyright (c) 2026 Collective Context by XED.dev`
- [ ] Unveränderte .rs-Dateien: nur Microsoft-Header (nichts hinzugefügt)
- [ ] `cargo build --release` — kompiliert ohne Fehler
