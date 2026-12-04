# Contributing to /bro

Thanks for wanting to help. First-timers are very welcome here.

## What bro is

Three moving parts, that's it:

- `SKILL.md`: the whole skill, one markdown file
- `install.sh`: detects your agent CLIs and drops `/bro` into each
- `examples/`: before/after pairs across domains and languages

## The sacred rule

Facts survive verbatim. Every path, command, filename, number, and URL in the original message must come out exactly the same in the `/bro` version. Simpler words, same facts. A change that bends this rule won't be merged.

## Finding something to work on

Start with the [good first issue](https://github.com/luchasarie/bro-skill/labels/good%20first%20issue) tickets. Please leave a comment on the one you want before you start, so two people don't build the same thing. Questions go in [Discussions](https://github.com/luchasarie/bro-skill/discussions).

## Testing locally

Run the installer against a throwaway home directory so your real setup stays untouched:

```bash
TMP_HOME=$(mktemp -d)
HOME="$TMP_HOME" ./install.sh --all
find "$TMP_HOME" -type f
```

Open the files it wrote and check they look right. For example, the Claude Code and opencode wrappers should end with a `$ARGUMENTS` line.

## Adding a new runtime

1. Follow the existing block pattern in `install.sh` (an `if want <name> <dir> <binary>; then ...` block, like the Hermes or Cursor ones).
2. Add a row to the Compatibility table in the README.
3. Test it with the temp-`HOME` run above.

No docs link or path handy? Open a "New runtime" issue and we'll figure it out together.

## Examples

Match the before/after format in [`examples/pt-br.md`](examples/pt-br.md): a `## Before` section with the dense original, `## /bro`, then a `## After` section with the plain version. Keep the facts verbatim, and keep the bro flavor light.

## Changing SKILL.md

Include a before/after in the PR showing what the change does to a real reply. If you can't show an effect, we can't tell if it helps.

## Pull requests

- One change per PR. Small PRs get reviewed fast.
- Fill in the PR template.
- Don't worry about getting it perfect. We'll sort out details in review.
