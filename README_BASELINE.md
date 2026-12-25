# Upstream baseline and legacy fork branches

`baseline/v4.16.1` tracks the upstream Instaloader 4.16.1 release (tag `v4.16.1`, commit `1edcfb49130506d222d53ea283ae94334f99252c`). The runtime source on this baseline is unchanged from upstream; this note is the only branch-specific addition.

The existing fork revision `78dde42176c16e39493e314b945a4e2819896c71` is based on upstream 4.15.1 (`27e42f661ecc608998e645f3d2d6ff7e28925e25`). It remains available on its original branch for compatibility with integrations that explicitly pin the older revision. The older branches are intentionally not overwritten or retargeted.

A trial three-way merge of the legacy revision with v4.16.1 has content conflicts in `instaloader/instaloader.py`, `instaloader/instaloadercontext.py`, and `instaloader/structures.py`. Do not substitute the new baseline for an older pin without verifying application-level compatibility. Prefer the upstream runtime and independently maintained application adapters rather than indiscriminately merging obsolete internals. The baseline retains upstream rate limits and account-protection behavior.

Offline checks: Python 3.13 parsed all 9 package source modules, imported the 4.16.1 package, constructed Instaloader with its upstream RateController, verified public method availability, and executed the CLI version/help. Live Instagram authentication, media requests and integration-specific behavior were not exercised.
