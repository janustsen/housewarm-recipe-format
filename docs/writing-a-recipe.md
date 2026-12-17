# Writing a recipe

A good recipe is small, says only what you checked, and leaves everything personal out.

1. **Look at the app, not at your own settings.** Find where it keeps its configuration: a file under `~/.config` or `~/Library/Application Support`, a preferences domain (`defaults read <domain>`), or only its settings window. Note key names and paths. Never copy values into the recipe.
2. **Pick the format and location of each source.** One file is one source. A folder of files is a `tree` source with `include` globs. A preferences domain is `defaults`. If nothing but the window holds a setting, use a `screen` source.
3. **Name the keys you carry.** Put them in `fields`. Leaving `fields` out carries the whole file, including things you did not look at. Put anything secret in `secretFields` (`env`, `tokens`, `headers`).
4. **Capture first.** Every source you want to write needs a `capture` step that reads its content. Then add `diff` (`keys` for keyed files, `bytes` for opaque files, `names` for folders) and, if you want it writable, `apply` (`setKeys` merges keys, `replace` swaps the file or folder).
5. **Keep the allowlist narrow.** Name the app's own config file or folder. If the app keeps everything inside its container or preferences domain, the allowlist can be empty.
6. **Mark code.** If a source holds a program the machine runs (a hook, an MCP server entry, a startup file, a plug-in), set `runsCode` and add a `planRows` entry that says why the person should confirm it.
7. **Tag categories.** Set `category` on each source, and `categories` for fields that belong elsewhere (a shortcuts block in a settings file is `keyboard`).
8. **Explain in `note`.** Units, ranges and quirks (`restart required`, `reloads on Cmd-Shift-comma`) belong in `note`, not in any value.
9. **Validate.** Run the recipe through a validator and fix every issue. With the [Claude plugin](https://github.com/janustsen/housewarm-recipes-mcp) this is the `recipe_validate` tool.

Start from the closest file in [`examples/`](../examples).
