# DeepaData

**The significance layer for AI memory.**

AI memory systems store what was said.  
They don't know what mattered.

When someone says *"when did I first feel ready to move on?"* — 
keyword search finds nothing. Vector similarity finds the wrong thing.  
The answer requires knowing what was significant, not what was recent.

EDM encodes significance at capture time:
- **arc_type** — what kind of moment this was (grief, threshold, bond, transformation)
- **emotional_weight** — how much it mattered (0.0–1.0)
- **identity_thread** — the pattern this is part of
- **anchor, wound, bridge** — the structure of meaning

Every memory system gets a richer signal to work with.

## What We Build

| | |
|---|---|
| [EDM Spec](https://github.com/emotional-data-model/edm-spec) | Open standard — the schema. MIT licensed. |
| [MCP Server](https://github.com/deepadata/deepadata-edm-mcp-server) | 8 tools for agents — extract, seal, activate, wiki |
| [Platform](https://deepadata.com) | Extraction API, significance routing, governance |

## Quick Start

```bash
npx deepadata-edm-mcp-server
```

Build a significance wiki from any text:
```bash
npx deepadata-edm-mcp-server wiki generate ./journal/
```

## Open Standard

The EDM schema is open (MIT):  
[emotional-data-model/edm-spec](https://github.com/emotional-data-model/edm-spec)

The intelligence (extraction, routing) is commercial:  
[deepadata.com](https://deepadata.com)

---

*Solo founder. Building the governance layer AI memory needs.*  
*Jason Harvey — [deepadata.com](https://deepadata.com)*
