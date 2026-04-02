# Branch General Pattern
`{user}-{tag}-{context}`

# Tag Matrix (V3)
| Tag | Scope | Pattern | Branch Example | Description |
|-----|-------|---------|---------|-------------|
| **`docs`** | Branch / Commit | **`{user}-docs-{context}`** | `madeline-docs-readme` | Documentation-only changes. |
| **`release`** | Branch | **`{user}-release-{version/date}`** | `damion-release-2024-03` | Release preparation, finalization, or tagging. |
| **`{tool}`** | Branch | **`{user}-{tool}-{version}`** | `rhi-odk-1-6-1` | Updates to tooling; include tool version if useful. |
| **`restructure` / `refactor`** | Branch | **`{user}-{restructure/refactor}`<br>`-{context}`** | `ben-refactor-cob` | Structural changes, internal cleanup, layout changes, <br> or logic rework. |
| **`curation`** | Branch | **`{user}-curation-{context}`** | `charlie-curation-2024-2` | Content curation work. |
| **`testing`** | Branch | **`{user}-testing-{context}`** | `anoosha-testing-odk` | Isolated testing, experimentation, or validation work. |
| **`{user}`** | Branch | **`{user}-{tag}-{context}`** | `helen-curation-113` | Lead contributor responsible for the branch |
| **`{issue#}`** | Branch / Commit | **`{user}-{tag}-{issue}`** | `bob-restructure-94` | GitHub issue reference for commit/PR traceability; <br> supported [Fix*/Close*](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests) prefixes auto-close the issue. |

# Tag Matrix (V2)
| Tag | Scope | Description | Pattern | Branch Example |
|-----|-------|-------------|---------|---------|
| `docs` | Branch / Commit | Documentation-only changes. | `{user}-docs-{context}` | `madeline-docs-readme` |
| `release` | Branch | Release preparation, finalization, or tagging. | `{user}-release-{version/date}` | `damion-release-2024-03` |
| `{tool}` | Branch | Updates to tooling; include tool version if useful. | `{user}-{tool}-{version}` | `rhi-odk-1-6-1` |
| `restructure` / `refactor` | Branch | Structural changes, internal cleanup, layout changes, <br> or logic rework. | `{user}-{restructure/refactor}-{context}` | `ben-refactor-cob` |
| `curation` | Branch | Content curation work. | `{user}-curation-{context}` | `charlie-curation-2024-2` |
| `testing` | Branch | Isolated testing, experimentation, or validation work. | `{user}-testing-{context}` | `anoosha-testing-odk` |
| `{user}` | Branch | Lead contributor responsible for the branch | `{user}-{tag}-{context}` | `helen-curation-113` |
| `{issue#}` | Branch / Commit | GitHub issue reference for commit/PR traceability; <br> supported [Fix*/Close*](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests) prefixes auto-close the issue. | `{user}-{tag}-{issue}` | `bob-restructure-94` |

# Tag Matrix (V1)
_Note: "Required" only when applicable._
| Tag | Scope | Required | Description | Pattern | Branch Example |
|-----|-------|----------|-------------|---------|---------|
| `docs` | Branch / Commit | No | Documentation-only changes. | `{user}-docs-{context}` | `madeline-docs-readme` |
| `release` | Branch | Yes | Release preparation, finalization, or tagging. | `{user}-release-{version/date}` | `damion-release-2024-03` |
| `{tool}` | Branch | Yes | Updates to tooling; include tool version if useful. | `{user}-{tool}-{version}` | `rhi-odk-1-6-1` |
| `restructure` / `refactor` | Branch | Yes | Structural changes, internal cleanup, layout changes, or logic rework. | `{user}-{restructure/refactor}-{context}` | `ben-refactor-cob` |
| `curation` | Branch | Optional | Content curation work. | `{user}-curation-{context}` | `charlie-curation-2024-2` |
| `testing` | Branch | Optional | Isolated testing, experimentation, or validation work. | `{user}-testing-{context}` | `anoosha-testing-odk` |
| `{user}` | Branch | Yes | Lead contributor responsible for the branch | `{user}-{tag}-{context}` | `helen-curation-113` |
| `{issue#}` | Branch / Commit | Recommended | Context tag for a Github issue number; links commits/PRs for traceability. Close issue by prefacing commits with “Fixes”, “Fixed”, “Fix”, “Closes”, “Closed”, or “Close”. | `{user}-{tag}-{issue}` | `bob-restructure-94` |



