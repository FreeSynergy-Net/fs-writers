# Changelog

Version = tag.

## 0.0.2

Working version, not tried, may change.

- The release caller pins the tool at 44720852 (its release run knows the capability `document`; the run of 0.0.1 failed on it, so 0.0.1 was never published). Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.1

Working version, only lightly tested, may change.

- Known limits (fs-starter 0.9.0, sample data): the list opens with raw field names as column headers; the editor is locked (`mark-not-drawn`) and shows no document.
- The repo has the generated `windows` check job; the generated files (check caller, `.gitattributes`, packaging metadata) are current. Written with the help of Claude Sonnet 5.5 (Anthropic).
- The release caller builds the Windows x86_64 MSI beside the noarch RPM and pins the tool at d987828f; `scaffold.toml` has the `[ci]` block. Written with the help of Claude Sonnet 5.5 (Anthropic).
- Slice D0: data package with two forms descriptions (list, editor), sample data. Written with the help of Claude (Anthropic).
