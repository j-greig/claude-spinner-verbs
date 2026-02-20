# Claude Code Spinner Verbs

Replace Claude Code's default spinner messages with something that hits harder.

Instead of generic loading text, you get reminders like:

> *"Perfectionism is fear in a lab coat"*
>
> *"The conversation you're avoiding is the one you need most"*
>
> *"Nobody is coming to save you. But someone is hoping you'll show up"*

146 verbs across two themes: **stoic self-accountability** and **love, connection & radical honesty**.

## Installation

### Quick (copy-paste)

1. Open your Claude Code settings file:

   ```
   ~/.claude/settings.json
   ```

2. Copy the contents of [`spinner-verbs.json`](spinner-verbs.json) and merge the `spinnerVerbs` key into your settings file. Your settings file should look something like:

   ```json
   {
     "spinnerVerbs": {
       "mode": "replace",
       "verbs": [
         "The electric fence stopped working years ago",
         "You already know the answer",
         ...
       ]
     }
   }
   ```

3. Restart Claude Code. The new verbs show up immediately.

### Manual

If you already have a `settings.json` with other config, just add the `spinnerVerbs` key alongside your existing settings:

```json
{
  "permissions": { ... },
  "hooks": { ... },
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": [
      "Your verb here",
      "Another verb here"
    ]
  }
}
```

## Configuration

The `spinnerVerbs` object accepts:

| Key | Type | Description |
|-----|------|-------------|
| `mode` | `"replace"` \| `"append"` | `"replace"` swaps out all default verbs. `"append"` adds yours alongside the defaults. |
| `verbs` | `string[]` | Array of messages to display in the spinner. |

### Modes

- **`replace`** — Only your custom verbs are shown (what this repo uses)
- **`append`** — Your verbs are added to Claude Code's built-in set

## Customization

Fork this repo and edit `spinner-verbs.json` to make it your own. Add verbs, remove ones that don't resonate, or start fresh.

Some ideas for themes:
- Debugging mantras (*"The bug is in the assumptions"*)
- Team culture (*"Code review is a gift"*)
- Philosophy (*"The unexamined codebase is not worth deploying"*)

## Contributing

PRs welcome. If you have a verb that hits, open a pull request.

## Credits

Original stoic set adapted from [topherhunt's gist](https://gist.github.com/topherhunt/b7fa7b915d6ee3a7998363d12dc8c842). Love & connection extensions by [meaning.systems](https://meaning.systems).
