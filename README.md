# ostracon-demo

Static live demo for [Ostracon](https://github.com/cgsaxto/ostracon), hosted at
**[https://cgsaxto.github.io/ostracon-demo/](https://cgsaxto.github.io/ostracon-demo/)**.

**All corpus data in this repository is generated** by `ostracon export` from local SQLite indexes
(schema v5, parent-aware lineage, zero LLM):

```bash
ostracon export --db <index.db> --out <dir> --label <corpus-label>
```

These ~38 MB of static artifacts live in a separate repository so installing `ostracon` itself
remains lightweight. Each corpus (`vuejs-core/`, `create-t3-app/`, `osiris/`) is pinned to a fixed
commit snapshot rather than mirrored live.

## Walkthrough GIF

`ostracon-w4.gif` (10 seconds) walks through the Evolution Workspace: all declarations → ostracised
approaches → filtering → opening a declaration's timeline and verbatim evidence. All figures on the
landing page are loaded dynamically from each corpus's `api/summary.json`.
