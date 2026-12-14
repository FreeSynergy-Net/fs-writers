# Checklist fs-writers

- [ ] Check D-F1/D-F2 against the real block catalog (grid, code-editor, single-record@1.1.0, rows@1.0.0) and run `fs-starter --sample-data --picture`
- [ ] Capability `documents` in fs-kernel-interfaces `schema/capabilities.txt` (card H6); then check the key in scaffold.toml
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once fs-module-document has its contract id and the CI pin is chosen
- [ ] Host: command with input from a form action (H1) and row opens the editor (H2): if missing, show list and editor in two windows
- [ ] Reading view with formatted text and clickable links needs form `document@1` (H5)
- [ ] Windows: release caller keeps `windows-targets` empty as in fs-calendars (data package, no binary); confirm with the starter owner that the rule "Windows always on" is met by the module service
