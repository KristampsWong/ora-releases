# ora-releases

Build artifacts for Ora. **The source is not here** — it lives in the private
`KristampsWong/ora`.

This repository has exactly one job: host release assets, and thereby serve as the
**auto-update feed** that installed copies of the app read. It has to be public —
the app carries no credentials when it checks for updates, and release assets on a
private repository are unreachable without a token.

Per-release assets:

| File | Who uses it |
|---|---|
| `Ora-<version>-arm64.dmg` | New users downloading and installing |
| `Ora-<version>-arm64-mac.zip` | **What existing users actually download to update** (Squirrel.Mac only accepts zips) |
| `latest-mac.yml` | The update manifest, fetched by the app every 6 hours |

Releases are cut by `scripts/release.sh` in the source repository — run locally,
so that signing and notarization stay on the development machine. Do **not**
create releases here by hand: a hand-made release has no `latest-mac.yml`, and the
symptom is that every installed user silently stops receiving updates.
