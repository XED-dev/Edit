# XED-Edit

Ein Terminal-Texteditor mit nano-kompatibler Tastenbelegung — geforkt von
[microsoft/edit](https://github.com/microsoft/edit) (MIT).

Installiert als `xed-edit` unter `~/.local/bin/xed-edit`.

---

## Wozu der Fork?

`microsoft/edit` ist ein moderner, schneller TUI-Editor mit übersichtlicher Oberfläche.
Er verwendet jedoch `Ctrl+Q` für Beenden — das widerspricht der nano-Konvention,
die im Collective-Context-Workflow (XED /TUI) erwartet wird.

**Wichtig: XED /Editor** muss sich nahtlos in einem **Terminal-TAB** vom Zed Editor oder der **XED /IDE** ausführen lassen. Es darf also kein `Ctrl+Q` geben, damit der SysOps nicht irrtümlich den Gast beenden will und dabei den Host beendet!

Dieser Fork ändert genau das: `Ctrl+X` = Beenden, `Ctrl+K`/`Ctrl+U` = Kill Buffer.

---

## Unterschiede zu microsoft/edit

| Funktion | microsoft/edit | XED-Edit |
|---|---|---|
| Beenden | `Ctrl+Q` | `Ctrl+X` |
| Zeile löschen (Kill) | — | `Ctrl+K` (akkumulierend) |
| Einfügen (Unkill) | — | `Ctrl+U` |
| Ausschneiden | `Ctrl+X` | Edit-Menü (`Alt, E, T`) |

Alles andere bleibt identisch mit upstream:

- `Ctrl+S` — Speichern
- `Ctrl+O` — Öffnen
- `Ctrl+W` — Datei schließen
- `Ctrl+Z` / `Ctrl+Y` — Undo / Redo
- `Ctrl+C` / `Ctrl+V` — Kopieren / Einfügen
- `Ctrl+F` / `Ctrl+R` — Suchen / Ersetzen
- `Ctrl+G` — Gehe zu Zeile
- `Ctrl+P` — Schnellöffner (Go to File)
- `Alt+Z` — Zeilenumbruch umschalten
- `F10` / Maus — Menüleiste
- Word Wrap, Encoding-Picker, File Picker, Statusbar, Mausunterstützung

---

## Ctrl+K / Ctrl+U — Kill Buffer

Funktioniert wie in GNU nano:

- `Ctrl+K` — löscht die aktuelle Zeile (inkl. Zeilenumbruch) und legt sie in den Kill Buffer
- Mehrfaches `Ctrl+K` nacheinander — akkumuliert Zeilen (ohne andere Aktion dazwischen)
- `Ctrl+U` — fügt den gesamten Kill Buffer an der Cursorposition ein (Unkill)

Der Kill Buffer ist vom System-Clipboard getrennt und wird pro Editor-Instanz gehalten.

---

## Build

**Voraussetzung:** Rust nightly mit `rust-src`

```bash
rustup install nightly
rustup component add rust-src --toolchain nightly-x86_64-unknown-linux-gnu
```

**Build & Install:**

```bash
cd scripts/bin/XED-Edit
cargo build --config .cargo/release-nightly.toml --release
cp target/release/edit ~/.local/bin/xed-edit
```

Binary-Größe: ~236 KB (nightly, `optimize_for_size`, `panic=immediate-abort`).

---

## Upstream-Updates einspielen

Der unveränderter Upstream-Klon liegt in `scripts/bin/edit/`:

```bash
cd scripts/bin/edit
git pull
```

Danach relevante Änderungen manuell in `scripts/bin/XED-Edit/` übernehmen.
Die Patches sind minimal und auf fünf Stellen konzentriert:

| Datei | Änderung |
|---|---|
| `src/bin/edit/main.rs` | `Ctrl+Q` → `Ctrl+X`; Ctrl+K / Ctrl+U Handler |
| `src/bin/edit/state.rs` | `kill_buffer: Vec<u8>`, `last_action_was_kill: bool` |
| `src/bin/edit/draw_menubar.rs` | Tastenkürzel File→Exit und Edit→Cut angepasst |
| `src/buffer/mod.rs` | `kill_line()` und `unkill()` Methoden |
| `src/tui.rs` | `Ctrl+X` aus Textarea-Handler entfernt |

---

## Upstream

- Upstream-Repo: [github.com/microsoft/edit](https://github.com/microsoft/edit)
- Fork-Basis: v1.2.1 (Stand März 2026)
- Lizenz: MIT — siehe [LICENSE](LICENSE)

---

## Für AI-Agenten

Alle Regeln für Lizenz-Compliance, Build-Prozess und Upstream-Updates:
→ **[AGENTS.md](AGENTS.md)**
