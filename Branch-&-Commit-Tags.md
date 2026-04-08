# Branch General Pattern
**`{user}-{tag}-{context}`**

# Tag Matrix
| Tag | Scope | Pattern | Branch Example | Description |
|-----|-------|---------|---------|-------------|
| **`{user}`** | Branch | `{user}-{tag}-{context}` | `helen-curation-113` | Lead contributor responsible for the branch. |
| **`curation`** | Branch | `{user}-curation-{context}` | `charlie-curation-2024-2` | Content curation work. |
| **`docs`** | Branch / Commit | `{user}-docs-{context}` | `madeline-docs-readme` | Documentation-only changes. |
| **`{issue#}`** | Branch / Commit | `{user}-{tag}-{issue}` | `bob-restructure-94` | GitHub issue reference for commit/PR traceability; <br> supported [Fix*/Close*](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests) prefixes auto-close the issue. |
| **`release`** | Branch | `{user}-release-{version/date}` | `damion-release-2024-03` | Release preparation, finalization, or tagging. |
| **`restructure` / `refactor`** | Branch | `{user}-{restructure/refactor}`<br>`-{context}` | `ben-refactor-cob` | Structural changes, internal cleanup, layout changes, <br> or logic rework. |
| **`testing`** | Branch | `{user}-testing-{context}` | `anoosha-testing-odk` | Isolated testing, experimentation, or validation work. |
| **`{tool}`** | Branch | `{user}-{tool}-{version}` | `rhi-odk-1-6-1` | Updates to tooling; include tool version if useful. |