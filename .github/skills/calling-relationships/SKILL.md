---
name: calling-relationships
description: Generate precise call relationships as Mermaid flowchart with exact source links (file#Lline) for each function/macro call site.
license: MIT
---

# Calling Relationships

## Output format
- Always output Mermaid `flowchart LR`
- Node label must include:
  - Symbol name (function/macro)
  - Short Chinese description
  - Clickable source link like: <a href='../path/file.c#L123'>foo()</a>

## Precision requirements
- Include only the primary call chain(s) relevant to the entry function(s)
- For every edge, attach call-site link to the exact location

## Link rules
- Use repo-relative links: ../<file>#L<line>
- If multiple call sites exist, split edges or annotate with labels

## Example
./template.mmd