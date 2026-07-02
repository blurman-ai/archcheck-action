# archcheck-action

A composite GitHub Action that wraps [`archcheck`](https://github.com/blurman-ai/archcheck)'s
`--diff` mode for pull requests: it downloads a pinned, checksum-verified release
binary, runs `archcheck --diff` against the PR's base, publishes the report to
the job's Step Summary, and (optionally) keeps a single sticky PR comment
up to date across pushes.

`archcheck` is not a linter, not a bug finder, not a formatter — it enforces
architectural invariants (Core Guidelines SF.7/8/9, Lakos physical design,
cycle/god-header gates) on C++ include graphs. See the
[main repo](https://github.com/blurman-ai/archcheck) for what it checks and why.

This action gates the job **only** on what `archcheck --diff` gates: a
new/grown include cycle or a new god-header (exit code `1`). Everything
else it reports (added edges, chain/NCCD growth, SATD, complexity drift) is
advisory — visible in the report, but does not fail the build. Removing
edges is never a regression, so a PR that makes the architecture stricter
stays green even on a legacy tree with existing debt.

## Usage

```yaml
name: archcheck (PR diff)

on:
  pull_request:
    branches: [main]
  merge_group:   # required if you use GitHub Merge Queue; job name must match

jobs:
  archcheck:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write   # required for the sticky comment; omit if sticky-comment: false
    steps:
      - uses: actions/checkout@v4
        # No fetch-depth: 0 needed — see "Fetch depth" below.

      - uses: blurman-ai/archcheck-action@v1
        with:
          version: "0.1.5"
```

That's the whole workflow. On a `pull_request` event the action auto-computes
`origin/<base>..HEAD` from `github.base_ref`; on `merge_group` it falls back
to `github.event.merge_group.base_ref`. For any other event (`push`,
`workflow_dispatch`, ...), pass `revspec` explicitly.

## Inputs

| Input             | Default   | Description |
|-------------------|-----------|-------------|
| `version`         | `0.1.5`   | archcheck release to pin, with or without a leading `v` (e.g. `0.1.5` or `v0.1.5`). Always pin an exact release — never `latest` (supply-chain risk, non-reproducible builds). |
| `revspec`         | *(empty)* | Explicit two-dot git revspec for `archcheck --diff` (e.g. `origin/main..HEAD`, or a single ref like `HEAD~1`). Leave empty on `pull_request`/`merge_group` to auto-compute `origin/<base>..HEAD`. **Required** on any other event. |
| `path`            | `.`       | Path to the project root to scan, relative to the repository root. |
| `sticky-comment`  | `true`    | Post/update one PR comment with the Markdown report, identified by a hidden HTML marker so repeated pushes update the same comment instead of spamming new ones. Only applies to the `pull_request` event — `merge_group` has no PR to comment on. Requires `permissions: pull-requests: write`. |
| `fail-on-gate`    | `true`    | When `true`, a gated regression (exit `1`) fails the step. When `false`, the step always succeeds on exit `1` — the report is still published and the `exit-code` output still reports `1`, so you can branch on it in a later step. Exit codes `2` (config/git error) and `3` (internal error) **always** fail the step, regardless of this input. |

## Outputs

| Output        | Description |
|---------------|-------------|
| `exit-code`   | The raw exit code from `archcheck --diff` (`0` clean, `1` gated regression, `2` config/git error, `3` internal error). Set even when `fail-on-gate: false` suppressed the failure. |
| `report-path` | Absolute path on the runner to the Markdown report file (`archcheck --diff --format=md` output). |

## Exit code contract

Identical to the CLI (see [archcheck's CLAUDE.md](https://github.com/blurman-ai/archcheck/blob/main/CLAUDE.md)):

| Code | Meaning                          | Action behavior |
|------|-----------------------------------|------------------|
| `0`  | gate clean (advisory findings may still be reported) | step succeeds |
| `1`  | gated regression                  | step fails iff `fail-on-gate: true` (default) |
| `2`  | config / git / IO error, e.g. base ref not fetched, invalid revspec | step **always** fails, with the error printed |
| `3`  | internal error                    | step **always** fails, with a pointer to file an issue |

## Fetch depth

The action performs its own **shallow, depth-1 fetch of just the base
ref** when it auto-computes the revspec — the same technique as
[`example_archcheck_pr.yml`](https://github.com/blurman-ai/archcheck/blob/main/.github/workflows/example_archcheck_pr.yml)
in the main repo. `archcheck --diff` compares two **trees**
(`git diff --name-only`, `git worktree add --detach`); it never walks
history or calls `git merge-base`, so a full `fetch-depth: 0` checkout is
not required and is a wasted `git fetch` on large repos. Default
`actions/checkout@v4` (shallow, depth 1) is enough — this action fetches
`origin/<base>` itself before invoking archcheck.

If you pass a custom `revspec` that reaches outside what the action fetches
(e.g. comparing against a ref your checkout step never touched), fetch it
yourself before this action runs, or use `fetch-depth: 0` as a simple (if
heavier) fallback on the checkout step.

If the base ref genuinely cannot be resolved, `archcheck` exits `2` with a
diagnostic on stderr — it never silently diffs against an empty tree, so
there is no phantom "everything added" gate.

## Three-dot vs two-dot revspecs

`archcheck --diff` accepts `a..b` (two dots) or a single ref; it explicitly
**rejects** `a...b` (three dots, GitHub's own "compare" convention) with
exit `2`. Always use `origin/<base>..HEAD`, not `...`.

## Known limitations

- **GitHub-hosted Ubuntu runners** (or a self-hosted runner with `gh`,
  `sudo`, and glibc/musl compatible with a static binary) are assumed. `gh`
  ships preinstalled on GitHub-hosted runners; this action does not install it.
- Only Linux x86_64 release assets exist today (matching archcheck's current
  release matrix). The action always downloads the **static** asset
  (`archcheck-<version>-linux-x86_64-static.tar.gz`) — no glibc dependency,
  verified down to Debian 10 / Astra 1.7.
- The sticky comment lookup only scans the first 100 comments on the PR via
  `listComments`; on a PR with more than 100 prior comments, a stale
  marker comment further back could be missed and a new one created instead.
- Draft PRs are not filtered here — GitHub sends `pull_request` events for
  drafts too. Add `if: github.event.pull_request.draft == false` at the job
  level if you want to skip them.

## Links

- Main repo: [blurman-ai/archcheck](https://github.com/blurman-ai/archcheck)
- CI integration docs:
  [`docs/ci_usage.md`](https://github.com/blurman-ai/archcheck/blob/main/docs/ci_usage.md),
  [`docs/ci_integration.md`](https://github.com/blurman-ai/archcheck/blob/main/docs/ci_integration.md)
- Live demo (real PRs firing the gate):
  [blurman-ai/archcheck-demo](https://github.com/blurman-ai/archcheck-demo)

## License

Apache-2.0 — see [LICENSE](LICENSE).
