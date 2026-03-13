# AGENTS.md — XED /Edit (Single Source of Truth für alle AI-Agenten)

> Pflichtlektüre für alle Agenten die an diesem Repo arbeiten.
> Stand: März 2026

---

## PROJEKT

**XED /Edit** — Terminal-Texteditor, geforkt von [microsoft/edit](https://github.com/microsoft/edit) (MIT).
Nano-kompatible Tastenbelegung (Ctrl+X=Quit, Ctrl+K=Kill, Ctrl+U=Unkill).
Wird als `xed-edit` in `~/.local/bin/` installiert.

---

## REGELN (nicht verhandelbar)

1. **Nur innerhalb `scripts/bin/XED-Edit/`** — kein Ausbruch in andere Verzeichnisse.
2. **Kein `cargo publish`**, kein Push ins Upstream-Repo.
3. **Keine Upstream-Dateien anfassen** die XED /Edit nicht verändert hat —
   insbesondere keine Copyright-Header in unberührten `.rs`-Dateien hinzufügen.
4. **Build immer mit:** `cargo build --config .cargo/release-nightly.toml --release`
5. **Nach Build:** Binary nach `~/.local/bin/xed-edit` kopieren.

---

## MIT-LIZENZ — Umgang bei Erweiterungen

### Grundregel: Was MIT verlangt

Die MIT-Lizenz verlangt, dass bei jeder Verbreitung (Distribution) von Kopien
oder wesentlichen Teilen der Software **der Original-Copyright-Hinweis und der
Lizenztext erhalten bleiben**. Konkret für diesen Fork:

```
Das Original-Copyright (Microsoft) darf NIEMALS entfernt oder verändert werden.
```

### LICENSE-Datei — Struktur

Die `LICENSE`-Datei enthält **einen einzigen MIT-Lizenztext** mit **zwei Copyright-Zeilen**:

```
MIT License

Copyright (c) 2025 Microsoft Corporation
Copyright (c) 2026 Collective Context by XED.dev

[MIT-Lizenztext]
```

**Regeln:**
- Microsoft steht chronologisch zuerst (sie sind das Original).
- Kein „All rights reserved" — das widerspricht dem MIT-Geist.
- Der Lizenztext erscheint nur **einmal** — nicht doppelt für jeden Rightholder.
- Kein Fork-Prosa in `LICENSE` (kein „Based on", kein „→", kein Header-Text) —
  das gehört in README und About-Dialog.

### Wenn XED /Edit neue Dateien hinzufügt (eigene, keine Upstream-Kopie)

Neue `.rs`-Dateien die vollständig von XED /Edit erstellt werden, erhalten:

```rust
// Copyright (c) 2026 Collective Context by XED.dev
// Licensed under the MIT License.
```

### Wenn XED /Edit Upstream-Dateien verändert

Geänderte Upstream-Dateien erhalten **zusätzlich** eine Modifications-Zeile
**unter** dem unveränderten Microsoft-Header:

```rust
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.
// Modifications: Copyright (c) 2026 Collective Context by XED.dev
```

**Wichtig:**
- Der Microsoft-Header bleibt **exakt unverändert** — kein Wort daran ändern.
- Die Modifications-Zeile kommt nur in Dateien **die wir tatsächlich verändert haben**.
- Unberührte Upstream-Dateien bekommen **nichts** hinzugefügt.

### Welche Dateien aktuell von XED /Edit verändert wurden

Prüfen mit:
```bash
/usr/bin/git -C scripts/bin/XED-Edit diff --name-only
```

Stand März 2026 sind das:
- `crates/edit/src/bin/edit/main.rs`
- `crates/edit/src/bin/edit/draw_menubar.rs`
- `crates/edit/src/bin/edit/state.rs`
- `crates/edit/src/buffer/mod.rs`
- `crates/edit/src/tui.rs`

Alle anderen `.rs`-Dateien → **nicht anfassen**.

### About-Dialog

Der About-Dialog in `draw_menubar.rs` zeigt:
1. `XED /Edit` (Produktname)
2. Versionsnummer
3. `Copyright (c) 2026 Collective Context / recode@` (unser Copyright)
4. `Based on Microsoft Edit © Microsoft Corporation (MIT)` (Upstream-Würdigung)

Diese Reihenfolge ist bewusst: wir nennen uns, und würdigen danach den Upstream.
Microsoft muss genannt werden — das verlangt MIT. Die Formulierung „Based on" ist
die übliche Praxis bei MIT-Forks.

### Upstream-Updates einspielen

Wenn Änderungen aus `scripts/bin/edit/` (unveränderter Upstream-Klon) übernommen werden:

1. Prüfen ob die zu übernehmende Upstream-Datei bei XED /Edit bereits modifiziert ist.
2. Falls **ja**: Nach dem Merge die Modifications-Zeile erhalten/wiederherstellen.
3. Falls **nein**: Datei unverändert übernehmen, keinen Header hinzufügen.
4. Nach jeder Übernahme: `cargo build --config .cargo/release-nightly.toml --release` ausführen.

---

## GEÄNDERTE DATEIEN — Kurzübersicht

| Datei | Änderung |
|---|---|
| `src/bin/edit/main.rs` | Ctrl+X=Quit, Ctrl+K/U Kill Buffer, --help/--version Branding |
| `src/bin/edit/draw_menubar.rs` | File→Exit Ctrl+X, Cut kein Shortcut, About-Dialog XED /Edit |
| `src/bin/edit/state.rs` | `kill_buffer: Vec<u8>`, `last_action_was_kill: bool` |
| `src/buffer/mod.rs` | `kill_line()`, `unkill()` Methoden |
| `src/tui.rs` | Ctrl+X aus Textarea-Handler entfernt |

---

## BUILD

```bash
cd scripts/bin/XED-Edit
cargo build --config .cargo/release-nightly.toml --release
cp target/release/edit ~/.local/bin/xed-edit
```

Voraussetzung: `rustup component add rust-src --toolchain nightly-x86_64-unknown-linux-gnu`
