# Checklist fs-writers

- [x] (15.12.2026) Check D-F1/D-F2 against the real block catalog (grid, code-editor, single-record@1.1.0, rows@1.0.0): done on paper against fs-components 1aae9bea (block contract 0.18.0) and fs-kernel-forms 0a5eb44; fixed the trigger `save` (no such word; now the page trigger `submit`), dropped `document.trash` (the module serves no delete) and the unknown `set` on the editor place, sample scope key now `single-record@1.3.0`
- [ ] Run `fs-starter --sample-data --picture` on both descriptions once a host with the layout check is released (not run yet: the host is not released)
- [ ] Card for the block contract of fs-components: block `code-editor` has `accepts = []`, so it has no command slot; Save is a page trigger (`submit`) until the editor reports a save (or gets a `save` slot)
- [ ] Card for the catalog of fs-tool-release (`crates/fs-blueprint/catalog/fs.toml`, list `capabilities`): the key `document` is missing (it is in fs-kernel-interfaces next/0.7.0 41db408e, `data/capabilities.txt` line 199), so the blueprint check says `capability-unknown` for `capability = "document"` in scaffold.toml
- [x] (15.12.2026) Add `[contract]` block of scaffold.toml (version 0.1, own file id, provides empty: the catalog knows no contract `document` to provide)
- [ ] Add the `[ci]` block of scaffold.toml (key `release`, as in fs-calendars) once the CI pin of the release caller is decided; the pin in `.github/workflows` is e701f1c1
- [ ] Contract `document` of fs-module-document is `contract_version` 0.1.0 while the forms ask the module range `document@>=0.0.1, <0.1.0` (module version 0.0.1): re-check the range when the module gets its first tag
- [ ] Host: command with input from a form action (H1: `document.create` has name, media-type, content) and row opens the editor (H2: `document.get` on `activate`): if missing, show list and editor in two windows
- [ ] Reading view with formatted text and clickable links needs form `document@1` (H5); block `text-view` exists in the contract but has no form
- [ ] Capability `document` in the host (H6): it is in fs-kernel-interfaces next/0.7.0; confirm the host pins that line, then the key in scaffold.toml is known to the starter
- [ ] Shared texts: `menu-new` ("New") is a program text here (as in fs-calendars); move to the shared set `common.new` when the shared text catalog exists
- [ ] Delete of a document: no command in fs-module-document yet (its checklist, delete/restore undecided); add a menu entry `document.trash` here when it exists
- [ ] Windows: release caller keeps `windows-targets` empty as in fs-calendars (data package, no binary); confirm with the starter owner that the rule "Windows always on" is met by the module service
