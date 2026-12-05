# Example: pasted installer error

Paste this [installer error](../install.sh#L102) after `/bro`.

## Before

> ⚠  No supported tools detected. Run './install.sh --all' to install everywhere anyway.

## `/bro <text>`

> /bro ⚠  No supported tools detected. Run './install.sh --all' to install everywhere anyway.

## After

> Ok so: the installer didn't detect any supported tools. Run `./install.sh --all` to install into every supported tool.
