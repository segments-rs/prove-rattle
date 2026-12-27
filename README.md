<!-- SPDX-FileCopyrightText: 2026 Andrii Co. -->
<!-- SPDX-License-Identifier: PolyForm-Small-Business-1.0.0 -->
# Prove Rattle code

Proves and tests a [Rattle](https://segments.rs) project in GitHub Actions. An error shows on its line of the pull
request, and the job's summary says what was proved, what wasn't, and which axioms the verdicts depend on.

```yaml
permissions:
  contents: read
jobs:
  prove:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: segments-rs/setup-rattle@v1
      - uses: segments-rs/prove-rattle@v1
```

## Why not only `bazel test`

A build can be green although not all of it is proved: a rule can say `proved = False`, or leave modules out with
`unproved`. This action reads those from the rules of everything it built and of the crates below, and fails unless you
set `allow-unproved`.

It also makes a project from `rattle-new` build on a runner. Such a project's `MODULE.bazel` names the toolchain by its
folder on the machine that made it. The action points Bazel at the runner's instead, without changing your files.

## Inputs

| Name | Default | |
|---|---|---|
| `targets` | `//...` | The Bazel targets, separated by spaces |
| `working-directory` | `.` | The project's folder, with `MODULE.bazel` |
| `test` | `true` | Run the tests too |
| `allow-unproved` | `false` | Pass although something isn't wholly proved. It is still listed. |
| `recheck-library` | `false` | Check the proofs of Rattle's logic and standard library too, in place of the release's recorded results. It takes about 25 minutes on 4 CPUs and needs a runner with 16 GB of memory, so it suits a scheduled run. Its proofs aren't cached. |
| `cache` | `true` | Keep Bazel's downloads and your project's proofs in GitHub's cache |
| `bazel-args` | | More options for Bazel, separated by spaces |

## Outputs

`result` is `proved`, `unproved` or `failed`. `proved` counts the crates that were proved. `unproved` and `axioms` list
theirs, one to a line.

## What a green run means

- Every crate that was built, and every crate below it, is proved against its own contracts. Whether those contracts say
  what you want is for a reader to judge.
- Rattle's logic and standard library are taken as the release recorded them, unless you set `recheck-library`.
- Results come from GitHub's cache when nothing they depend on has changed. Whoever can write to the cache of your default
  branch can write a false result there. For a release, run with `cache: false`.
- The axioms are those that the rules name in `axioms`.

## License and help

The [PolyForm Small Business License 1.0.0](LICENSE): free for small companies as it defines them. A larger company needs a
commercial license, from [license@andrii.net](mailto:license@andrii.net). This is source-available, not open source.

- A bug: open an issue here. [Getting help](https://github.com/segments-rs/.github/blob/main/SUPPORT.md) has the rest.
- A security problem: report it privately, as the
  [security policy](https://github.com/segments-rs/.github/blob/main/SECURITY.md) says.
