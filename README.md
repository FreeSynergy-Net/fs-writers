# FreeSynergy Writers – data package

fs-writers is a **data package**: it holds no program code. Documents are served by the module `document` (repo `fs-module-document`, owner of the Document kind, AS2 `Document`); the author comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `writers`, capability `documents`, modules `document` and `person`, type `Document`, two frontends.
- `forms/` – D-F1 list of documents, D-F2 one document in the editor (CommonMark).
- Opens as `fs-writers`.

Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Slice D0: descriptions and sample data only; not run against the host yet, not released (no tag). Open items: `CHECKLIST.md`.
