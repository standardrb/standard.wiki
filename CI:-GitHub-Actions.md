# Configuration for GitHub Actions

## Auto-Fix

This is a functioning GitHub Actions workflow that runs standard (via its rake task).
It runs in fix mode, so any fixable errors are fixed immediately and committed back to the branch.

The autofix commits are made via `git commit --fixup` which enables them to be autosquashed during a rebase.
(see `git-config` [rebase.autoSquash](https://git-scm.com/docs/git-config#Documentation/git-config.txt-rebaseautoSquash) and [pull.rebase](https://git-scm.com/docs/git-config#Documentation/git-config.txt-pullrebase))

```yml
# .github/workflows/format.yml
name: Format
on:
  push:
    branches-ignore: [main]
  workflow_dispatch:

env:
  GIT_COMMITTER_NAME: GitHub Actions
  GIT_COMMITTER_EMAIL: actions@users.noreply.github.com
  RAILS_ENV: test

jobs:
  standardrb:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - run: bin/rake standard:fix && git diff --quiet

      - if: failure()
        run: git commit -a --fixup=HEAD --author=. && git push
```
