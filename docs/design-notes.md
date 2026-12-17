# Design notes

Why the format looks the way it does.

- **JSON.** Models write recipes and tools in any language read them. JSON needs no extra library, gives readable diffs, and is what models produce most reliably.
- **Four verbs: find, capture, diff, apply.** They are the whole job: locate the app, read what it holds, compare two states, write the differences. Writing is its own verb so a recipe can be read-only, and so anything written is known to have been captured first.
- **Describe, don't prescribe.** No field holds a value for a setting. A recipe that said what a setting should be would be someone's configuration, not a description of an app, and could not be shared.
- **No translation table between apps.** Apps name the same idea differently (`font-size`, `editor.fontSize`, `FontSize`). The format stays per app. The ten categories exist only so a person can pick coarse groups.
- **Variants as one-key objects.** `{"file": {...}}` and `{"press": {...}}` show the kind of location or step in the data itself and map onto tagged unions in typed languages.
- **Fixed tables over opinions.** A reviewer can read a list of paths, so the code-running and credential locations are lists.
- **Unknown fields are errors.** An unrecognised key is either from a newer version or something that should not be there.
- **Screen steps are data.** A flow is a list of steps a person could take by hand. None of them types text, so a flow cannot hold a person's value.
- **Versions only add.** A reader that knows version 3 still reads 1 and 2, and a recipe using a field newer than its declared version is rejected.
