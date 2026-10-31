# hsdata archive

Append-only archive of [HearthSim/hsdata](https://github.com/HearthSim/hsdata).

- `master` and all build tags mirror upstream. They are only ever fast-forwarded or added.
- `sync` (this branch) holds the scheduled workflow that performs the mirroring.
- If upstream rewrites history or moves/deletes a tag, the workflow fails instead of following it.

Card data is © Blizzard Entertainment.
