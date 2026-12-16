# FreeSynergy Writers – data package

fs-writers is a **data package**: it holds no program code. Documents are served by the module `document` (repo `fs-module-document`, owner of the Document kind, AS2 `Document`); the author comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `writers`, capability `document`, modules `document` and `person`, type `Document`, two frontends.
- `forms/` – D-F1 list of documents, D-F2 one document in the editor (CommonMark).
- Opens as `fs-writers`.

Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Working version 0.0.1: descriptions and sample data only, only lightly tested, may change. With fs-starter 0.9.0 and sample data the list opens; the editor does not show its document yet (the editor block cannot draw the AI mark). Open items: `CHECKLIST.md`.
