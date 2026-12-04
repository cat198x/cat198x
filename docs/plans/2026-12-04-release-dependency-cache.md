# Measure release dependency caching

- Use timed build steps from the latest Cat198x release as the hosted baseline.
- Build the pinned native target with the distribution profile from an empty build directory. Change only Cat198x's version and rebuild with the same dependency artefacts.
- Generate the release workflow with cargo-dist's cache flag. Verify where it restores and saves the cache, then retain the measurements and the release workflow change if the timings justify it.

## Result

Keep the release workflow as it is. Compiled dependencies survive a local
version bump. The generated cache has no way to carry them from one Cat198x
release tag to the next.

The latest release, [v0.5.7](https://github.com/cat198x/cat198x/actions/runs/42392200851),
spent the following times in the hosted Build artifacts step.

| Target | Time |
| --- | --- |
| Apple Silicon | 4m 36s |
| Intel Mac | 6m 49s |
| Windows x86-64 | 6m 13s |
| Linux ARM64 | 2m 46s |
| Linux x86-64 | 2m 17s |

On Apple Silicon, Rust 1.100.1 built the Cat198x CLI with
`cargo build --profile dist --locked --target aarch64-apple-darwin --bin cat198x`.
The build started with an empty target directory and a populated Cargo
registry. Both runs used the same target directory and disabled incremental
compilation. Between runs, only Cat198x's version in the manifest and its
own lockfile entry changed, from `0.5.7` to `0.5.7-cache-probe`. The second
binary reported the probe version.

| Local build | Packages compiled | Wall time |
| --- | --- | --- |
| Empty target directory | 274 | 3m 10.41s |
| Reuse after version bump | 1 | 1m 30.79s |

The 99.62 seconds saved measure local reuse. A hosted cache would also pay
for the download and decompression. This experiment did not measure either
cost or publish a release.

With `cache-builds = true`, cargo-dist 0.34.0 adds a target-keyed
`swatinem/rust-cache@v2` step to `build-local-artifacts`. All five targets use
the GitHub cache provider. The generated workflow still only runs those
jobs on release tags with the current `pr-run-mode = "plan"`. GitHub permits
a tag build to restore a cache from the default branch but blocks access to
caches written by other tag names. The default branch currently builds no
matching CLI distribution cache. Its existing Rust cache belongs to the
separate UI workspace. A first release with the switch enabled would
therefore leave a cache accessible to reruns of that tag alone.
[GitHub cache scope](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache)

A future experiment would need a matching cache seeded on `main` and a
timed restore on a fresh tag, including the cache's transfer costs. The
single-switch experiment does not warrant a release workflow change.
