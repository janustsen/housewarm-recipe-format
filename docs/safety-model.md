# Safety model

Recipes are written by models and by people you may not know, and the tool that reads one changes files on a real Mac. The format is shaped so that a recipe, treated as data, can say little more than where an app keeps its settings.

## What a recipe cannot do

| Concern | How the format deals with it |
|---|---|
| Running code | A recipe is plain JSON: no scripts, no expressions, nothing that launches a program. A recipe can only point at files a machine already runs (startup files, hooks, extensions), and writing one of those needs a plan row that a person confirms. |
| Carrying personal data | The format has no field for a value. Every free-text field is length-limited and screened for emails, home paths, tokens and random-looking strings. Unknown keys are rejected, so values cannot ride along in extra fields. |
| Writing outside its app | Writes are confined to an allowlist: the app's own container and preferences, plus a few named config locations. Broad entries such as `~`, `~/Library` or `~/Documents` are refused. |
| Touching credentials | Locations that hold credentials (`~/.ssh`, `~/.aws`, keychains, browser `Login Data` and `Cookies`, `.env` files, and others) cannot be a source. |
| Being read two ways | Repeated keys, a byte order mark, non-UTF-8 bytes and very deep nesting are refused, because different JSON readers would disagree about them. |
| Path tricks | `..` and `.` components, non-ASCII characters, half-filled placeholders, globs in concrete paths and profile globs that could match `.` or `..` are refused. |
| Typing text | No screen step types text. A value can only be copied by reading it from one control and setting another. |
| One-way changes | A recipe that writes a source must also capture that source's content, so earlier state can be saved and restored. |

## Limits of validation

Validation is a screen, not a guarantee. Four things to keep in mind:

1. **Lists are finite.** The code-running locations and credential names are fixed tables. Anything missing from them passes unless the author declares `runsCode` or a reviewer catches it.
2. **Claims are not checked against the machine.** The bundle identifier, labels and notes say what the author says. A recipe that describes a different app than it claims has to be caught by a person.
3. **The text screen is heuristic.** Emails, home paths, well-known token shapes and long random-looking strings are caught. Short random strings without digits, text split across several fields, IP addresses and phone numbers are not.
4. **Some surfaces are trusted by design.** A `screen` source counts as inside the allowlist, since the app being driven decides what changes. A folder captured whole may contain files with credential-like names (for example a browser profile's `Login Data`); only the last path component is compared, so recipes should list what they include and reviewers should read that list. An optional field is left out rather than set to `null`.

## If you share recipes

Validate each file when it is added and again each time it is read, never trust a cached copy because a sync wrote it, name files `<id>.json`, keep them small, and have someone besides the author review new recipes.
