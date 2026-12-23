# CI matrix design and recipes

Use this file when authoring the matrix that decides which TypeScript versions TSTyche runs against on which CI event. The live guide is https://tstyche.org/guides/typescript-versions. The matrix is independent of the fixture-recipe surface; this file is about which TypeScript versions participate.

## Matrix components

A complete CI matrix has four orthogonal choices:

- **Versions**: which TypeScript minors or patches to test. Driven by the package's compatibility promise and TSTyche's supported range.
- **Triggers**: which events run the matrix. Pull requests, pushes to `main`, scheduled nightly runs, and manual dispatches are common.
- **Reporting surface**: the reporter chain and any annotations back to the source.
- **Cache**: the TSTyche store (`TSTYCHE_STORE_PATH`) and how the cache key is computed.

Pick each independently. Most CI failures come from collapsing two of these into one knob.

## Versions

- Run the supported minimum (`5.4`) and the latest stable. A two-version matrix checks both endpoints but can miss regressions in intermediate minor versions.
- Add every minor in between when the package promises full minor coverage. An open-ended range (`>=5.4`) resolves up to the `latest` tag on npm and catches drift across minors, at the cost of longer runs.
- Prefer an open-ended range (such as `>=5.4`) over a hardcoded upper bound. Open-ended ranges track up to the `latest` tag on npm once metadata is refreshed, whereas pinned upper bounds silently miss new minors.

## Triggers

- **Pull request**: one focused single-target (`latest`) per matrix. Fast, deterministic, low-noise; this is the run that gates merges.
- **Push to main**: extend with the supported-minimum and the locally available latest. Slower but still in-band; failures block deploy but not necessarily rollback.
- **Scheduled nightly**: full supported range, with a prerelease target. Allow more time and triage failures separately from the merge gate.
- **Manual dispatch**: parameterized for ad hoc investigations. Accept an explicit `--target` and pin the build to one runner.

Cache the store only on the scheduled and push runs. Pull-request runs should rebuild the store from the cache key on every run; otherwise PRs inherit a stale store from a previous matrix extension.

## Cache key

- Inputs: `runner.os` + `tstyche-version` + `target-spec`. Re-key the cache whenever any of those change.
- Path: a writable `TSTYCHE_STORE_PATH` rooted at the runner workspace, not at `~/.cache`. Some runners mount `~` read-only.
- Restore keys: a partial match against the previous successful key. Acceptable when the partial restore misses recent additions.
- When rebuilding a custom CI container image that pre-populates the store, run `tstyche --prune` to clear the previous store, then run `tstyche --fetch --target '<required targets>'` with the same `TSTYCHE_STORE_PATH`. Pruning deletes the entire store, including fetched compilers and metadata, and exits; fetch must be a separate command. Verify a type-test run against the required targets before publishing the image.

## Reporter and output

- The default reporters (`list,summary`) work for matrix runs, but multi-version output can be noisy. Use `dot,summary` or a custom reporter that groups by target.
- Aggregate per-target results when posting status back to the source. Annotations on drift between two targets are the most actionable signal.
- `--quiet` suppresses readable output except errors and warnings. The host still receives the exit code.

## Failure handling

- A matrix failure on `latest` only needs investigation: compare a pinned latest patch with the previous passing patch to distinguish a package regression from a compiler change.
- A matrix failure on `>=5.4` on the supported minimum usually indicates a package-side change. Bisect against pinned versions before declaring intent.
- A failing assertion on a prerelease target usually points to a breaking change or bug in TypeScript or in the project under test. A prerelease target rejection (or compiler API error) may also mean TSTyche does not support that compiler yet.
- A matrix failure introduced by an external store/network outage should be filtered at the host level. The increment is structural; the count is unreliable.

## GitHub Actions example

Pass multiple targets to a single TSTyche invocation rather than fanning out one CI job per TypeScript version; this avoids repeated checkout, install, and Node.js startup overhead:

```yaml
jobs:
  type-tests:
    runs-on: ubuntu-latest
    env:
      TSTYCHE_STORE_PATH: ${{ runner.temp }}/tstyche-store
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx tstyche --target '5.4 || 5.8 || latest'
```

Split targets across a CI `strategy.matrix` only when the suite is large enough that parallelizing across runners outweighs per-job setup cost, or when varying OS or Node.js versions.

## Common mistakes

- Sharing one `TSTYCHE_STORE_PATH` across matrix legs without per-leg isolation. Two legs race for the cache; one wins and the other fetches again.
- Pinning the matrix to `latest` only. The package contract is never tested against anything else.
- Using `--bare` instead of `--quiet` for host-suppressed output. TSTyche does not have `--bare`; `--quiet` is the flag.
- Forgetting to bump the cache key when extending the matrix. Stale caches silently miss new versions until they're force-fetched.
- Treating a prerelease (`next`) failure as a merge blocker. Keep prerelease checks informational so TypeScript regressions, breaking changes, or unsupported compiler APIs can be triaged separately.
