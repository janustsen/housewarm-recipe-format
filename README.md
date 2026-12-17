# Housewarm recipe format

The open format for **recipes**: small JSON files that describe where an app keeps its settings and how to read, compare and write them, without carrying any values, secrets or code.

Published by the [Housewarm](https://housewarm.ai) project: move settings between Mac apps (coming soon). This repository publishes the format only: a written specification, a JSON Schema, worked examples and a conformance test set. It contains no Housewarm application code.

```json
{
  "schemaVersion": 3,
  "id": "com.example.Termix",
  "app": { "name": "Termix", "bundleIdentifier": "com.example.Termix" },
  "find": { "appPaths": ["/Applications/Termix.app"] },
  "allowlist": ["~/.config/termix/config"],
  "sources": [{
    "id": "config",
    "label": "Termix settings",
    "kind": "config",
    "format": "keyValue",
    "location": { "file": { "path": "~/.config/termix/config" } },
    "fields": ["theme", "font-family", "font-size"],
    "category": "appearance"
  }],
  "capture": [{ "source": "config", "method": "parse" }],
  "diff": [{ "source": "config", "by": "keys" }],
  "apply": { "steps": [{ "source": "config", "write": "setKeys" }] }
}
```

## What is here

| Path | What |
|---|---|
| [`SPEC.md`](SPEC.md) | The specification of schema version 3: files, sources, the four verbs (find, capture, diff, apply), plan rows, categories, screen steps, layout, validity rules, versions. |
| [`schema/recipe.v3.schema.json`](schema/recipe.v3.schema.json) | JSON Schema (2020-12) for the shape of a recipe. |
| [`examples/`](examples) | Six worked recipes for imaginary apps: a key-value config, a JSON settings file with secrets and agent rules, a browser with profiles, a preferences domain with crawled controls and a layout, an agent editor's MCP server list, and a screen flow. |
| [`conformance/`](conformance) | Valid and invalid recipes, and the issue codes each invalid one must produce. Run them against any validator. |
| [`docs/`](docs) | The safety model, every validator issue code, a guide to writing a recipe, and design notes. |

## Use it

- **Write recipes with an agent.** The [Housewarm recipes plugin for Claude](https://github.com/janustsen/housewarm-recipes-mcp) is an MCP server that reads, validates, scaffolds and writes recipes in this format.
- **Validate in your own tool.** Check the shape with `schema/recipe.v3.schema.json`, then apply the rules in SPEC.md section 11. Test your validator against `conformance/`.

## Status

Schema version 3 is the current version. Versions 1 and 2 are described in SPEC.md section 12. Changes to the format are made by adding a version, never by changing an old one.

## Licence

MIT, see [`LICENSE`](LICENSE). The Housewarm name and app are not part of the licence.
