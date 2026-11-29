# WikiStow plugins

The public plugin catalog for [WikiStow](https://github.com/skint007/wikistow). WikiStow servers follow it: each new version listed here shows up in their Settings → Plugins, beside the server's own plugins, for people to install. Nothing runs until a person approves that version on their own account.

The catalog only lists plugins. Each plugin's code lives in its author's own GitHub repository, in its releases. The format is in WikiStow's [protocol, section 19](https://github.com/skint007/wikistow/blob/main/wikistow/protocol.md#19-the-plugin-catalog).

## What's here

| Path | What |
| --- | --- |
| `authors/<login>.json` | One per author, named by their GitHub login in lowercase: `{ "name": "...", "key": "..." }`, the name WikiStow shows and the author's public signing key |
| `plugins/<id>.json` | One per plugin, named by its plugin ID: `{ "id", "author", "repo", "versions": [{ "version", "hash", "signature" }] }` |
| `removed.json` | Plugins and versions the maintainers pulled, and why |

CI builds these into one `catalog.json`, published at `https://skint007.github.io/wikistow-plugins/catalog.json`, which servers read.

## Publishing a plugin

You need the WikiStow desktop app, to build the plugin, and the `wikistow` CLI, version 0.34.0 or later.

1. **Build it.** In the desktop app's workshop, build the version you want and use **Export…** on it. That writes the built plugin, with its source under `source/`, into a folder. Its manifest's `version` must be `x.y.z`, such as `1.0.0`.
2. **Make your signing key**, once: `wikistow plugin key --name "Your Name"`. It keeps the key on your computer and prints what goes in `authors/<your login>.json`. Keep a copy of the key file somewhere safe: without it you'd have to sign every version again with a new key.
3. **Pack the version:** `wikistow plugin pack <exported folder>`. It checks the folder as servers will, writes `<id>-<version>.json`, and prints the signed entry for `plugins/<id>.json`.
4. **Release it.** In your plugin's GitHub repository, make a release tagged exactly `<version>`, and attach `<id>-<version>.json` to it.
5. **Open a pull request here** adding your entry to `versions` in `plugins/<id>.json`. For a new plugin, add `plugins/<id>.json`, and `authors/<login>.json` if you're new too.

The pull request's checks download each new version from its release, and check that its files are what you signed.

## Review

- **A new version of a plugin already listed** needs no person. If the checks pass and the pull request changes nothing but `plugins/*.json`, it merges itself, and servers see the version within the hour. Your signature is what proves the version is yours.
- **Anything else needs a maintainer:** a new author or plugin, a new key, a renamed version, a plugin that changes repository or author, a version taken out, and any other file. The checks label the pull request `needs maintainer` and say why.

A plugin's ID must be unique and can't change. Versions are never replaced: to fix one, release a new version.

## Changing your key

Move your old key file away, run `wikistow plugin key` again, and put the new public key in `authors/<login>.json`. Then sign each version you list again with `wikistow plugin sign <id> <hash>`, and put each new signature in place of the old one, all in one pull request. A maintainer reviews it.

## Pulling a plugin

Maintainers pull a plugin or a version that turns out to be harmful by adding it to `removed.json`, with the reason. Servers stop offering it, and say why.

To report a plugin, open an issue here.

