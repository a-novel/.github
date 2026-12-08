<!--
Before you submit:
  - Title the pull request as a Conventional Commit, under 70 characters and with no period.
    It becomes the subject of the commit that lands: <type>(<scope>): <description>
    Examples: feat(dao): add soft-delete repository for key revocation
              fix(handlers): return 404 instead of 500 on a missing key
              chore(deps): bump golib to v1.4.2
  - Pick the type that fits the whole change:
      feat      a new capability
      fix       a bug fix
      refactor  restructuring with no change in behavior
      perf      a performance improvement
      test      tests only
      docs      documentation only
      style     formatting only
      build     the build system: Dockerfiles, compose files, build scripts
      ci        CI only
      chore     other maintenance, such as dependency bumps
      revert    the revert of an earlier commit
  - Name the branch with the same vocabulary: <type>/<scope>/<short-description>
  - Push one signed commit: squash your checkpoint commits before the first push. Commit the
    generated files (mocks, proto bindings, clients) with it, and never a secret.
  - Mark the pull request ready as soon as someone else should look at it. Keep a draft only to
    back up unfinished work.
  - Read how we write pull requests: https://a-novel-kit.github.io/stack/process/pull-requests
  - Read the Code of Conduct: https://github.com/a-novel/.github/blob/master/CODE_OF_CONDUCT.md

Delete this comment block, and every section that does not apply, once your pull request is ready.
-->

## Summary

<!-- One to three bullets: what changed and why. Reviewers read the diff for the how, so spend the
     words on what it cannot show: the trade-off taken and what to scrutinize. -->

-

## Layers changed

<!-- Services only: the layers this change touches, such as DAO, core and handlers. Delete this
     section when one layer changed and the title already says which. -->

-

## Breaking changes

<!-- Write "None.", or list what breaks, which consumers it affects and their migration steps.
     Mark a breaking change with `!` after the type, as in `feat(proto)!: …`, and a
     `BREAKING CHANGE:` footer in the commit body. -->

None.

## Test plan

<!-- Tick what you verified locally, and add any manual steps a reviewer should run. Leave
     "CI green" unticked until CI passes. Attach screenshots for a UI change, never a local URL. -->

- [ ] Tests pass locally (`a-novel test -y`, `pnpm test` or the repository's equivalent)
- [ ] Linters and formatters pass (`pnpm lint`)
- [ ] CI green

## Tracking

<!-- Name the Task this pull request implements, its Epic and their milestone, and set that
     milestone on the pull request too. Write every issue as <org>/<repo>#<n>, even in this
     repository: a bare #<n> finds only this repository's issues, so a planning issue elsewhere
     stays unlinked and the board never moves it.
     Into the default branch, "Closes" before the Task closes it on merge. Into another base,
     such as a v1 branch, GitHub ignores the keyword: write "Task" instead.
     GitHub closes whatever follows close, fix or resolve, anywhere in the body. Put every other
     reference after another word, such as "Related:".
     A small fix with no planning issue deletes this section. -->

Closes <org>/<repo>#<task> · Epic <org>/<repo>#<epic> · milestone "<milestone>"
