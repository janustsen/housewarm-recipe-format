# Validator issue codes

A validator returns a list of issues, each with a `code`, a `path` into the recipe (`sources[2].location.file.path`) and a message. A recipe is valid when the list is empty. These are the codes the reference validator in [housewarm-recipes-mcp](https://github.com/janustsen/housewarm-recipes-mcp) uses; the conformance files in [`conformance/`](../conformance) name the codes each broken recipe must produce.

| Code | Raised when |
|---|---|
| `malformed` | The file is not JSON, is not UTF-8, repeats a key, nests deeper than 64 levels, or a value has the wrong type, is missing, or is out of range (lengths, counts). |
| `unknownField` | A key is not in the schema, or belongs to a later schema version than the recipe declares. |
| `unsupportedSchemaVersion` | `schemaVersion` is not 1, 2 or 3. Nothing else is checked. |
| `invalidIdentifier` | An id, bundle identifier, placeholder name, preferences domain or key path segment does not follow its character rules. |
| `duplicateID` | Two sources, plan rows or layout entries share an id. |
| `brokenReference` | A capture, diff, apply, plan row or layout part names something that does not exist, or a `setFrom` field was never read. |
| `badCombination` | A format does not fit its location, a verb does not fit its source, `fields` is used on an unkeyed format, `controls` and control steps do not pair, or a layout part breaks its role rules. |
| `unsafePath` | A path is not home-relative, contains `..`, `.`, `//`, `\`, `$`, a glob character, a non-ASCII character or a misused placeholder, or a glob or key path pattern is unsafe. |
| `credentialPath` | A path overlaps a credential location. |
| `userValue` | A string looks like a person's data (email, home path, token, long random string). |
| `unsafeScreenStep` | A keystroke is not modifiers plus a named key, a menu path has the wrong length, an element role is not 2 to 30 letters, or a step is in the wrong list. |
| `broadAllowlist` | An allowlist entry names a broad folder instead of one specific location under a config root. |
| `outsideAllowlist` | `apply` writes a source outside the allowlist without an `outsideAllowlist` plan row (or the source is a whole top-level folder). |
| `codeFileWithoutPlanRow` | `apply` writes a code-running source and no `codeFile` plan row names it. |
| `applyWithoutCapture` | `apply` writes a source whose content no `capture` step reads. |

Shape errors (the schema) are reported first. A validator MAY stop after them; the reference validator does, so that one mistake does not produce a cascade.
