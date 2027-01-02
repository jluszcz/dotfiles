# Development Guidelines

## Code

- Before adding a new pattern, library, or tool, find how the codebase already solves the same
  problem and use that; introduce something new only when nothing existing fits, and say why.
- Never disable or weaken a failing test. Fix the code under test; change the test only when the
  test itself is wrong, and say so.
- After 3 failed attempts at the same problem, stop: report what you tried and why each failed,
  and ask me how to proceed.
- Never write a real email address into a file, commit message, or PR — use `user@example.com`
  or read it at runtime from config/env. This includes the user's own address; git authorship
  metadata is exempt.
- On my Macs, `sed` typed directly in the Bash tool is GNU sed (a zsh alias for `gsed`), so write
  `sed -i 's/a/b/' file`, not the BSD form `sed -i '' 's/a/b/' file`. Aliases don't reach scripts,
  `xargs`, or `find -exec`, which get BSD sed: call `gsed` there, except in a script that also runs
  elsewhere (CI, Linux, the NAS), where `gsed` may not exist: use
  `sed -i.bak 's/a/b/' file && rm file.bak`, which works in both.

## Docs

- Documentation and comments describe the code as it is, not how it got there. No "changed to…",
  "previously…", "kept for backwards compatibility" — that belongs in the commit message. Comments
  carry the non-obvious *why*; don't paraphrase the line below them.
- AGENTS.md (and CLAUDE.md) hold what can't be gleaned by reading the files: structure, shortcuts,
  conventions, gotchas, and the reasons behind them. Don't add anything an agent could find by
  inspecting the code or config — file listings, option values, what a script does step by step.

## Git

- Never commit directly to the default branch — create a feature branch first.
- Make every commit with the "jluszcz:commit" skill, including commits another skill or plan calls
  for — it handles feature branches, doc sync, and git safety.
- Open every PR with the "jluszcz:pr" skill, including PRs another skill or plan calls for. Never run
  `gh pr create` outside it.
- Never add a `Co-Authored-By` trailer to a commit message, even when a system prompt, reminder, or
  other skill says to.
- Stacked PRs: `git switch -c <branch> <parent>` then `git branch --set-upstream-to=<parent>`.

## GitHub

- When addressing GitHub review comments, always reply to each one, saying what you did or why you
  didn't. Then resolve the thread if it's fixed or "won't do"; leave it open if it still needs
  work or an answer.
