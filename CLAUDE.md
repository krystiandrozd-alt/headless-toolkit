# Headless Map: Salesforce AIforce learning hub (content)

Internal Enxoo learning material on Salesforce AIforce (formerly Headless 360), Agentforce, MCP and the Headless Toolkit.
This repository holds the content; the website is built from it.

## Build

```
pip install markdown pyyaml
python tools/hub-builder/build.py . hub.html
```

`hub.html` is build output. Do not commit it.

## Content rules

Full rules: `00-start-here/rules-for-writing-content.md`.

- Every content file starts with the YAML frontmatter block defined there.
- Official Salesforce documentation is the primary source; every fact links to it.
- Mark our own interpretations **(Interpretation)**.
- `status` describes the product, not the page. Use `mixed` when a page covers items with different statuses.
- Change `last_verified` only after re-checking facts against official Salesforce documentation, not for wording changes.
- Never present `beta`, `pilot`, `developer-preview` or `announced` items as commitments to clients.
- Headless 360 was renamed AIforce; some product names still use the old name.
- Files ending in `-official-pages.md` are link lists to official documentation.
