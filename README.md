# gh-dep-risk smoke matrix

Owned fixture PRs for `gh-dep-risk` read-only live smoke tests.

This repository is intentionally small and public so the main project can
validate real pull-request analysis without writing comments or requiring a
cross-repository write token.

## Fixture PRs

- [#3 Add express to npm app](https://github.com/rad1092/gh-dep-risk-smoke-matrix/pull/3): npm `package-lock.json`
- [#1 Add express to pnpm workspace app](https://github.com/rad1092/gh-dep-risk-smoke-matrix/pull/1): pnpm workspace
- [#2 Add standalone Yarn app](https://github.com/rad1092/gh-dep-risk-smoke-matrix/pull/2): Yarn Classic standalone target

## Typical Checks

```bash
gh dep-risk pr 3 --repo rad1092/gh-dep-risk-smoke-matrix --lang en --format json --no-registry
gh dep-risk pr 1 --repo rad1092/gh-dep-risk-smoke-matrix --lang en --format json --no-registry
gh dep-risk pr 2 --repo rad1092/gh-dep-risk-smoke-matrix --lang en --format json --no-registry
```

Comment-upsert smoke tests live in
[`rad1092/gh-dep-risk-smoke-comments`](https://github.com/rad1092/gh-dep-risk-smoke-comments).

Main project documentation:
[`docs/smoke-test.md`](https://github.com/rad1092/gh-dependency-risk/blob/main/docs/smoke-test.md).
