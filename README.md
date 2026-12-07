# MONO Updates — release channel

Installed MONO Market sites poll this repository (branch **`updates`**) from
**Admin → System Updates**:

```
https://raw.githubusercontent.com/goutam2597/mono-updates/updates/manifest.json
```

## Layout

```
manifest.json              ← release index (polled by every installation)
updates/mono-update-X.zip  ← one package per release
```

## manifest.json

```json
{
    "latest": "1.0.1",
    "updates": [
        {
            "version": "1.0.1",
            "from": "1.0.0",
            "path": "updates/mono-update-1.0.1.zip",
            "sha256": "<64-hex zip checksum>",
            "size": 202833,
            "requires_dependencies": false,
            "notes": "Release notes shown in the admin before applying.",
            "released_at": "2026-12-07"
        }
    ]
}
```

- `from` links the chain: a 1.0.0 installation downloads 1.0.1 directly;
  skipped versions chain automatically (1.0.0 → 1.0.1 → 1.0.2 …).
- `path` is relative to this branch, or a full `https://` URL.
- `sha256` + `size` are verified before extraction.
- A 404 on `manifest.json` simply means "no releases yet" — installs treat
  that as up to date, not an error.

## Package layout (inside the zip)

```
update.json   ← { "version", "from", "requires_dependencies", "notes", "deletions" }
files/…       ← project-root-relative files to overwrite (app/, resources/, public/, database/migrations/…)
```

Extraction never touches `.env`, `storage/`, `vendor/`, `node_modules/` or
`bootstrap/cache/`. Migrations run automatically; every replaced file is
backed up to `storage/app/updates-backups/<id>/` for one-click rollback.

## Publishing a release

From the development repository, after tagging/branching the release commit:

```
php artisan updates:package --from=<git ref of previous release> --from-version=1.0.0 --release=1.0.1 --notes="…"
```

Copy the generated zip into `updates/` and merge the printed entry into
`manifest.json`, then commit both to the **`updates`** branch.
