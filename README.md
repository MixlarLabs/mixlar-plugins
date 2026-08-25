# mixlar-plugins

The official registry of community plugins for [Mixlar](https://mixlar.net).
The Mixlar Control desktop app reads [`plugins.json`](./plugins.json) from this
repo to populate its plugin marketplace.

> **You don't submit here directly.** Plugins are published through the
> [Mixlar SDK](https://pypi.org/project/mixlar-sdk/) (`mixlar-sdk publish`) or
> the [Studio](https://mixlar.net/studio) — both require a signed-in
> mixlar.net account. Submissions go into review; once approved (or if you're a
> trusted author) they are **signed by Mixlar** and land here automatically.

## Layout

```
plugins.json              Catalog the app reads (auto-generated — do not edit)
plugins/<id>/
    <id>-<version>.mixplugin   Signed, installable plugin package
    entry.json                 That plugin's catalog entry (source of truth)
    media/                     Screenshots copied from the package (optional)
incoming/                 Approved-but-unsigned submissions (transient).
                          The server pushes here; the signing Action picks them
                          up, signs, relocates to plugins/, and deletes them.
scripts/sign_and_publish.py    The signer (runs in CI only).
.github/workflows/publish-queue.yml
                          Runs on a 15-minute cron, pulls approved submissions
                          from the mixlar.net queue into incoming/, signs them
                          (key gated behind a required human-reviewer
                          approval), and rebuilds the catalog. It does not
                          react to pushes to this repo.
```

## Optional manifest metadata

Beyond the required `plugin.json` fields, authors can declare a few optional
keys that flow straight through into each plugin's `entry.json` (and so into
`plugins.json`). All are additive — omitting them changes nothing:

- **`os`** — `list[str]`, which platforms the plugin supports. Recognized
  values are `"windows"`, `"macos"`, `"linux"`; anything else is dropped.
  Omitted from the catalog entry entirely if empty after sanitizing.
- **`long_description`** — `str`, a longer write-up for the plugin's store
  page (the short `description` still drives the card). Takes precedence over
  the legacy submission-time `long_description` meta field.
- **`video_url`** — `str`, an `https://` URL (e.g. a demo video). Non-`https`
  values are dropped.
- **`links`** — `dict[str, str]` of label → `https://` URL (docs, homepage,
  support, etc). Any non-`https` entry is dropped.
- **`media`** — `list[{"src": "media/01.png", "alt": "..."}]`, screenshots
  bundled inside the package under a `media/` folder. Only `.png` files that
  resolve inside the package (no absolute paths, no `..`) are accepted, up to
  8 per plugin; each is copied to `plugins/<id>/media/<basename>` in this repo
  and published as a `raw.githubusercontent.com` URL alongside its `alt` text.

## Screenshots (`media/`)

Ship screenshots in your package as `media/01.png`, `media/02.png`, etc., and
list them in `plugin.json`:

```json
"media": [
  {"src": "media/01.png", "alt": "Main settings panel"},
  {"src": "media/02.png", "alt": "Live meter view"}
]
```

The signer copies each into `plugins/<id>/media/` in this repo and rewrites
the entry to a public URL — you don't host screenshots yourself.

## Trust model

Every published plugin is signed with the `mixlar-registry-1` ed25519 key
(held only as a GitHub Actions secret — never in this repo). The desktop app
and SDK pin the matching **public** key, so a plugin that installs from this
registry is cryptographically verified as reviewed-and-signed by Mixlar. The
`author` field records who wrote it; identity is bound to their mixlar.net
account at publish time (only the account that owns an author handle can
publish under it).

## Removing a plugin

Delete its `plugins/<id>/` folder and the Action rebuilds `plugins.json`
without it. To actively kill an installed bad plugin, use the app-side
quarantine list, not this repo.
