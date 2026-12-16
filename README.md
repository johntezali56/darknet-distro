# DARKNET Distribution

Public release repository for verified DARKNET runtime assets and the DARKNET-owned database.

The development source remains private at https://github.com/johntezali56/-Darknet-Football.

## First-launch download contract

The app reads `darknet-manifest.json`, checks schema and compatibility, downloads each declared GitHub Release asset, verifies byte size and SHA-256, safely extracts files, prepares its own database, and performs readiness checks before launch.

## Current status

This repository currently contains only the bootstrap manifest. No game assets or usable DARKNET database have been published yet. Do not treat this placeholder manifest as a runnable release.

## Release rules

- Publish immutable versioned GitHub Releases.
- Keep asset archives and database files as release assets, not Git commits.
- Include exact file sizes and SHA-256 hashes in the manifest.
- Never publish the original eFootball runtime database as DARKNET's database.
- Never store signing keys, tokens, or private development source here.
