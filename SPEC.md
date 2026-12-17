# Housewarm recipe format, schema version 3

A **recipe** is one JSON file that says where one app keeps its settings and how those settings are read, compared and written. It says *where* and *how*, never *what*: a recipe carries no values, no secrets and no code.

Published by the [Housewarm](https://housewarm.ai) project: move settings between Mac apps (coming soon). The format is published so that anyone, human or agent, can write a recipe for an app, check one, and build tools around it. This document describes the format only; it contains no Housewarm application code.

- Machine-readable shape: [`schema/recipe.v3.schema.json`](schema/recipe.v3.schema.json) (JSON Schema 2020-12).
- Worked examples: [`examples/`](examples).
- Test files any validator can run: [`conformance/`](conformance).
- Background: [`docs/safety-model.md`](docs/safety-model.md), [`docs/validator-rules.md`](docs/validator-rules.md), [`docs/writing-a-recipe.md`](docs/writing-a-recipe.md), [`docs/design-notes.md`](docs/design-notes.md).

The words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

## 1. Files

- A recipe is one UTF-8 JSON document, with no byte order mark, holding one object.
- A reader MUST reject a document in which any object repeats a key, after decoding escapes. A reader MUST reject nesting deeper than 64 levels.
- A recipe file is named `<id>.json`, where `id` is the app's bundle identifier, and SHOULD stay under 256 KiB.
- Every string and every path in a recipe is checked by the rules in section 11. The schema file checks shape only; the rules are the other half of validity.

## 2. The top-level object

| Key | Type | Required | Meaning |
|---|---|---|---|
| `schemaVersion` | integer | yes | `3` for new recipes. `1` and `2` are older shapes (section 12). Anything else is rejected. |
| `id` | identifier | yes | Unique name of the recipe. Use the app's bundle identifier. |
| `app` | object | yes | `name` (1 to 60 characters) and `bundleIdentifier` (an identifier that contains a dot). |
| `find` | object | yes | How to find the app and, if it has several profiles, its instances (section 3). |
| `allowlist` | array of paths | yes | The only places this recipe may write (section 4). May be empty. |
| `sources` | array | yes, at least 1 | Where the app keeps things (section 5). |
| `capture` | array | yes, at least 1 | How each source is read (section 6). |
| `diff` | array | yes | How each source is compared (section 6). May be empty. |
| `apply` | object | no | How sources are written (section 6). A recipe without `apply` is read-only. |
| `planRows` | array | no | Explanations for writes that need the person's confirmation (section 7). |
| `layout` | object | no | Which captured fields carry the app's look (section 10). |
| `partial` | boolean | no | Version 3. `true` when the recipe covers only part of the app. |

An **identifier** is 1 to 64 ASCII letters, digits, `.`, `_` or `-`, starting with a letter or digit. Unknown keys are rejected everywhere, so a field that a newer version adds is a version change.

## 3. Finding the app: `find`

- `appPaths`: where the app, or its command, may be installed. Each entry is either under an application root (`/Applications/`, `/System/Applications/`, `/opt/homebrew/`, `/usr/local/`) or home-relative (`~/...`).
- `instances` (optional) handles apps that keep one folder per profile. `name` is the placeholder's name (an identifier such as `profile`), `under` is the home-relative folder that contains the profile folders, and `matching` lists file-name globs that pick the profile folders (`["Default", "Profile *"]`). Elsewhere in the recipe the placeholder appears as one complete path component, `{profile}`; text around it in the same component (`a{profile}`) is not allowed. Only the instance's own name may be used as a placeholder, and no `matching` glob may be able to match `.` or `..`.

## 4. Where a recipe may write: `allowlist`

What a recipe may write is the union of:

1. every path listed in `allowlist`,
2. the app's container folder, `~/Library/Containers/<bundleIdentifier>`,
3. the app's preferences file, `~/Library/Preferences/<bundleIdentifier>.plist`, and with it the preferences domain named like the bundle identifier.

An `allowlist` entry names one specific home-relative location that sits directly beneath a recognised config root: `~/.config/<name>`, `~/Library/Application Support/<name>`, `~/Library/Preferences/<name>`, `~/Library/Containers/<name>`, `~/Library/Group Containers/<name>`, a dotfile or dot-folder in the home folder, or a folder directly under `~/Library` that is not one of the four just named (for example `~/Library/Safari`). `~/Library/LaunchAgents` and `~/Library/Keychains` are never allowed as entries. Entries that cover too much (`~`, `~/Library`, `~/.config`, `~/Documents`) are rejected, and so is any entry that touches a credential location (section 11.3).

From schema version 2, a source outside the allowlist may still be written when a plan row with `expansion: "outsideAllowlist"` names it (section 7). Whole top-level folders cannot be licensed this way.

## 5. Sources

A **source** is one place the app keeps something.

| Key | Meaning |
|---|---|
| `id` | Identifier, unique in the recipe. |
| `label` | What the person sees, 1 to 80 characters. |
| `kind` | `config` (settings) or `content` (the person's own material: bookmarks, history, chats). |
| `format` | How the data is laid out. See the table below. |
| `location` | Exactly one of the four forms below. |
| `fields` | Optional list of key paths. Only paths equal to or below a listed path are read and written. Keyed formats only. |
| `secretFields` | Optional list of key paths whose values are secrets. Keyed formats only. |
| `runsCode` | Optional. Says the source holds something the machine runs: `shellStartup`, `launchItem`, `agentConnection`, `appExtension` or `agentRules`. |
| `note` | Optional text, at most 240 characters, for the person or the agent that reads the recipe. |
| `controls` | Optional list of the controls of a screen source (section 9). |
| `extensionStore` | Optional. `chromeWebStore`: the entry names of a directory captured by `names` are extension identifiers (32 letters from `a` to `p`) in that store. |
| `category`, `categories` | Version 3. Which of the ten categories (section 8) the source, or parts of it, belong to. |

**Locations** are written as one-key objects:

```json
{ "file": { "path": "~/.config/app/settings.json" } }
{ "directory": { "path": "~/.config/app/layouts", "include": ["*.json"], "exclude": [".state"] } }
{ "preferences": { "domain": "com.example.App" } }
{ "screen": { "read": [ /* screen steps */ ], "write": [ /* screen steps */ ] } }
```

`include` and `exclude` are globs over the last path component of an entry (`*` and `?` only; ASCII letters, digits, `.`, `_`, space and `-`).

**Formats and the locations they go with:**

| `format` | Location | Notes |
|---|---|---|
| `json`, `toml`, `plist`, `text`, `keyValue` | `file` | `keyValue` is `key = value` lines. `text` is opaque. |
| `sqlite` | `file` | A database; read with `copyDatabase`, never written. |
| `tree` | `directory` | A folder of files. |
| `defaults` | `preferences` | A macOS preferences domain. The domain MUST be a plain name (no `/`, no `..`). |
| `fields` | `screen` | Values the app shows on screen. |

`fields` and `secretFields` are allowed only for `json`, `toml`, `plist`, `defaults` and `keyValue`.

**Key paths.** A key path names a value inside a keyed source: key names joined with `.`. A dot inside a key name is written `\.`. `*` stands for exactly one segment (`servers.*.env`). A key path has at most 8 segments. Key names may use ASCII letters, digits, `_`, `-` and `.`; from version 2 a name may also contain single spaces inside it (`Toolbar Style.Compact Mode`) but not at its ends or doubled. A consumer flattens a keyed source into **fields**. Objects are walked into; each scalar, each array and each empty object is one field, and its path is its key path.

## 6. The four verbs

A recipe has four verbs, written as data.

**`find`** (section 3) locates the app.

**`capture`** reads a source:

| `method` | Reads | Source |
|---|---|---|
| `parse` | a keyed file or domain, optionally limited to `fields` | `json`, `toml`, `plist`, `defaults`, `keyValue` |
| `copy` | the whole file or folder as it is | `text`, `json`, `toml`, `plist`, `tree`, `keyValue` |
| `names` | only the names of a directory's entries | any `directory` |
| `copyDatabase` | a consistent copy of a database | `sqlite` |
| `screen` | values the app shows, by replaying screen steps | `screen` |

**`diff`** says how two captures of a source are compared: `keys` (keyed sources and screen `fields`), `bytes` (a `file`) or `names` (a `directory`). `ignore` lists key paths that change on their own and MUST NOT count as differences; it is allowed only with `keys`.

**`apply`** says how a source is written. `requiresAppClosed: true` marks apps that rewrite their files on exit. Each step's `write` is:

| `write` | Writes | Source |
|---|---|---|
| `setKeys` | the captured keys, leaving the rest of the file alone | `json`, `toml`, `plist`, `defaults`, `keyValue`; `file` or `preferences` |
| `replace` | the whole file, or the files a directory capture reads | `file` (not `sqlite`) or `directory` |
| `screen` | by replaying the source's `write` screen steps | `screen` with a non-empty `write` list |

**Apply needs a capture.** A source written by `apply` MUST also be captured as content, not just listed by `names`, so that what was there before can be restored.

## 7. Plan rows

A **plan row** explains a write the person should confirm.

```json
{ "id": "mcp-starts-programs", "source": "mcp", "title": "Carry the MCP server list",
  "reason": "Each server is a program the editor starts, so the person confirms the list.",
  "expansion": "codeFile" }
```

`id` (identifier, unique), `source` (an existing source id), `title` (at most 80 characters), `reason` (at most 200) and, from version 2, an optional `expansion`:

- `codeFile` (the default when `expansion` is absent): the row covers writing a code-running source.
- `outsideAllowlist`: the row licenses writing a source that lies outside the allowlist.

A recipe whose `apply` writes a **code-running source** is rejected unless a `codeFile` row names that source. A source runs code when it declares `runsCode`, or when its location falls under the fixed table in section 11.4.

## 8. Categories (version 3)

Every source belongs to one of ten fixed categories. They are coarse buckets for deciding what to bring from one app to another; they are not a shared vocabulary of settings.

| Value | Holds | Kind |
|---|---|---|
| `agents` | Named assistants with their instructions, model and tools | list |
| `rules` | AGENTS.md, CLAUDE.md, memory, project rules | list |
| `skills` | Skills, saved prompts, slash commands, plugins, extensions | list |
| `connectors` | MCP servers and connected services | list |
| `models` | Which model each agent or the app uses; API keys | single |
| `appearance` | Theme, colours, fonts, window look | single |
| `behaviour` | Review and tool permissions, notifications | single |
| `keyboard` | Shortcuts and key bindings | single |
| `content` | The person's own material: chats, history, bookmarks | list |
| `other` | Settings no other category names | single |

- `category` assigns a whole source to a category.
- `categories` maps field patterns (key paths, `*` standing for one segment) to categories, for a source that mixes kinds, such as one settings file with both theme and shortcuts. When several patterns match a field, the one with the most literal segments wins and ties go to the pattern that sorts first alphabetically. Patterns are key paths, so each segment follows the key path rules in section 5.
- A field no pattern matches takes the source's `category`. A source with neither gets a default: `kind: content` gives `content`; `runsCode: agentRules` gives `rules`; `agentConnection` gives `connectors`; `appExtension` gives `skills`; anything else gives `other`.

## 9. Screen sources

For an app whose settings no file holds, a `screen` source describes steps a person could do by hand. Steps are one-key objects:

| Step | Body | Meaning |
|---|---|---|
| `keystroke` | `{ "keys": "cmd+comma" }` | One to three modifiers (`cmd+`, `shift+`, `alt+`, `ctrl+`) and one key: a lowercase letter or digit, or `return`, `escape`, `tab`, `space`, `delete`, `up`, `down`, `left`, `right`, `comma`, `period`, `slash`. |
| `menu` | `{ "path": ["App", "Settings…"] }` | A menu path of 1 to 6 items, each up to 60 characters. |
| `press` | `{ "target": element }` | Press an element. |
| `wait` | `{ "target": element }` | Wait until an element exists. |
| `read` | `{ "target": element, "into": name }` | Read an element's value into a named field. Read lists only. |
| `readList` | `{ "target": element, "into": name }` | Read the rows of a list or table into a named field. Version 3. Read lists only. |
| `setFrom` | `{ "target": element, "field": name }` | Set an element from a field read earlier. Write lists only. |
| `readControls` | `{}` | Read every control in `controls`. Version 2. Read lists only. |
| `setControls` | `{}` | Write every control in `controls`. Version 2. Write lists only. |

An **element** is `{ "role": "button", "label": "Bots" }`: a role of 2 to 30 letters and an optional label of at most 80 characters.

**No step types literal text**, so a screen flow cannot carry a person's value. A `setFrom` field MUST have been read by a `read` or `readList` step in the same recipe.

**Controls** (version 2) record what a scan of an app's settings window found: `appVersion` (a plain version string), `isPartial` and `items`, 1 to 2000 entries of `{ "path": ["General", "Startup", "Launch at login"], "label": "...", "kind": "toggle" }`, where `kind` is `toggle`, `popUp`, `text`, `slider`, `list` or `other` and `path` has 1 to 8 plain labels. A source with `controls` MUST be a `screen` source and MUST read them with `readControls`; a control step without `controls` is rejected. The key of a control is its path joined with ` > `.

## 10. Layout (version 2)

`layout` names the captured fields that decide how the app looks, so a tool can tell which captured fields carry the app's look.

- `parts`: 1 to 24 entries `{ id, role, label, source, field, edge? }`. `role` is `appearance`, `theme`, `textSize`, `arrangement` or `panel`; a role other than `panel` appears at most once and has no `edge`; a `panel` has an `edge` (`left`, `right`, `top`, `bottom`). `label` is 1 to 60 characters.
- `source` MUST be a captured, keyed source (or a screen source with `controls`). `field` is a key path that the source lists (no `*`), or the key of a listed control. It MUST NOT be a secret field.
- `fixedPanels`: up to 8 `{ id, label, edge }` panels the app always shows that no field controls. Ids are unique across parts and panels.
- `workspace` (optional) is a layout hint that consumers may ignore. The only defined value is `threadWithThumbnailSidebar`.

## 11. Validity rules

A recipe is valid when it matches the schema and breaks none of these rules. [`docs/validator-rules.md`](docs/validator-rules.md) lists every issue code a validator reports.

### 11.1 References

- Every `source` named in `capture`, `diff`, `apply`, `planRows` and `layout` is a source of the recipe; source ids, plan row ids and layout ids are each unique.
- Every `capture` method, `diff` method and `apply` write fits its source (sections 5 and 6).

### 11.2 Paths

Every path in a recipe (`find.appPaths`, `find.instances.under`, `allowlist`, source locations) must satisfy all of:

- It starts with `~/`. `find.appPaths` may instead start with one of the application roots from section 3.
- It has at most 300 characters, only ASCII characters and no control characters.
- No component is `..` or `.`, and the path has no `//`, `\`, `$`, `*`, `?` or `[`. A source names one concrete place; globs belong in `include`, `exclude` and `matching`.
- A `{name}` placeholder fills a whole component, is the instance's name, and is not used in `allowlist` or in `find.instances.under`.

### 11.3 Credential locations

A recipe never reads or writes credentials. A path is rejected if it lies on, above or below any of: `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.netrc`, `~/Library/Keychains`, `~/.config/gh/hosts.yml`, `~/.docker/config.json`, `~/.npmrc`, `~/.git-credentials`, `~/.kube`, `~/.pypirc`, `~/.config/gcloud`, `~/.terraform.d/credentials.tfvars.json`; or if its last component (ignoring case) is `Login Data`, `Login Data For Account`, `Cookies`, `Extension Cookies`, `Web Data`, `logins.json`, `key4.db`, `cookies.sqlite`, `.env` or begins with `.env.`. When the last component is a placeholder, the path is also rejected if any `matching` glob could match one of those file names. This rule is separate from `secretFields`, which marks secret values inside files that a recipe may otherwise carry.

### 11.4 Code-running sources

A source runs code if it declares `runsCode`, or if its location lies on, above or below one of the following (compared component by component, ignoring case; a `{placeholder}` component stands for a table component only when one of the instance's `matching` globs matches that component):

- **Shell and editor startup** (`shellStartup`): `~/.zshrc`, `~/.zprofile`, `~/.zshenv`, `~/.zlogin`, `~/.zlogout`, `~/.bashrc`, `~/.bash_profile`, `~/.bash_login`, `~/.bash_logout`, `~/.profile`, `~/.gitconfig`, `~/.tmux.conf`, `~/.vimrc`, `~/.local/bin`, `~/.zshrc.d`, `~/.oh-my-zsh`, `~/.emacs.d`, `~/.hammerspoon`, `~/.config/git`, `~/.config/fish`, `~/.config/nvim`, `~/.config/nushell`, `~/.config/zsh`.
- **Launch items** (`launchItem`): `~/Library/LaunchAgents`, `/Library/LaunchAgents`, `/Library/LaunchDaemons`.
- **App extensions** (`appExtension`): `~/.vscode/extensions`, the `Scripts` and `DynamicProfiles` folders of iTerm2, `~/.config/zed/tasks.json`, VS Code's user `tasks.json`, a Chrome profile's `Extensions` folder, and the `NativeMessagingHosts` folders of Chrome (including Beta and Canary), Chromium, Brave, Edge, Firefox, Arc, Vivaldi and Opera.
- **Agent connections** (`agentConnection`): `~/.claude.json`, `~/.claude/settings.json`, `~/.claude/settings.local.json`, `~/.claude/hooks`, `~/.claude/commands`, `~/.claude/plugins`, `~/.claude/agents`, `~/.claude/skills`, `~/.codex/config.toml`, `~/.codex/hooks.json`, `~/.codex/prompts`, `~/.cursor/mcp.json`, `~/.cursor/hooks.json`, `~/.gemini/settings.json`, `~/.mcp.json`, and Claude Desktop's `claude_desktop_config.json`.
- **Login hook**: the `com.apple.loginwindow` preferences domain and its property list.
- **Agent rules files** (`agentRules`, from version 2), because agents with a shell act on them: files named `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` (optionally with `.local` or `.override` before `.md`), `AGENT.md`, `QWEN.md`, `CRUSH.md`, `copilot-instructions.md`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.goosehints`; anything under `~/.claude/rules`, `~/.cursor/rules` or `~/.codex/rules`; and a directory source whose `include` globs can match one of those file names.

This list is a minimum. A source that runs code but is not on it must carry `runsCode`, and a tool that applies recipes should still ask the person before writing one.

### 11.5 No user values

A recipe describes an app and never a person. A validator inspects every string in the recipe (ids, labels, notes, globs, key paths, element labels, step text) and rejects a string that:

- is longer than 600 bytes;
- contains `/Users/`, `/home/`, `/Volumes/` or `/private/`;
- contains an email address, a GitHub token (`ghp_`, `gho_`, `ghu_`, `ghs_` followed by 20 or more letters or digits, or `github_pat_`), an `sk-` API key (16 or more key characters after it), an AWS access key (`AKIA` and 16 capitals or digits), a Slack token prefix (`xoxa-`, `xoxb-`, `xoxp-`, `xoxr-`, `xoxs-`), a Google API key (`AIza` and 30 or more key characters), a JSON Web Token, a PEM header (`-----BEGIN`) or a UUID;
- contains 32 or more hexadecimal characters in a row;
- contains a run of 24 or more characters from `A-Z a-z 0-9 + = _` that includes a letter, has at least two separate groups of digits, and has a Shannon entropy of at least 3.5 bits per character.

This is a filter and not a proof: short random strings without digits, strings split over several fields, IP addresses and phone numbers get through. Whoever shares or approves recipes still has to read them.

## 12. Versions

| Version | Adds |
|---|---|
| 1 | The four verbs, sources, allowlist, plan rows (for code-running sources), screen steps `keystroke`, `menu`, `press`, `wait`, `read`, `setFrom`. |
| 2 | `layout`, `controls` with `readControls` and `setControls`, `extensionStore`, `runsCode: "agentRules"` and agent rules detection, plan row `expansion`, key names with inner spaces. |
| 3 | `category` and `categories` on sources, `partial` on recipes, the screen step `readList`. |

A reader accepts the versions it knows and rejects others with `unsupportedSchemaVersion`. A field that belongs to a later version, used in an earlier one, is rejected as an unknown field. Writers SHOULD emit version 3.

## 13. What a recipe promises (informative)

A tool that reads a recipe can rely on these properties and no more:

- A recipe names places and keys. It never includes a value, so a captured value always comes from the person's own machine.
- Fields at or below `secretFields` are secrets and should be treated that way by whatever stores or displays a capture.
- Nothing outside the allowlist, the plan rows' licences and the declared sources is meant to be touched.
- Everything a recipe writes is also captured, so a tool has the earlier state available.

## 14. Licence and use

This specification, the schema, the examples and the conformance files are published under the MIT licence (see [`LICENSE`](LICENSE)). The Housewarm name and the Housewarm app are not part of the licence.
