# Agent instructions

This repository is ThiagoRangel7's fork of [gumyr/build123d](https://github.com/gumyr/build123d), called upstream below, where Refracon works on build123d. Its fork rules are a hand copy of [the decisions in Refracon/software-standards#132](https://github.com/Refracon/software-standards/issues/132#issuecomment-7312329445): change them there first.

[README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md) are upstream's. Before changing code, read CONTRIBUTING.md and format, lint and test with the tools and settings it names: any other tool reformats upstream's code, and the reformat ends up in the proposal.

## Agent permissions and recovery

- Ask the developer before steps that speak for them or can't be undone, such as posting or rewriting pushed history: for an issue, pull request or comment, upstream or in the fork, show them the final text and post it only once they approve.
- Never read secret files or print secrets, and keep personal details and agent memory out of what you write.
- When a tool or the usual way of doing something fails, say so and offer to debug it instead of working around it, for example by skipping a Git hook with `--no-verify`, so that the machine or environment gets fixed for future runs. A sandbox denial isn't such a failure: retry the command through your approval flow first.

## GitHub account

- Write to GitHub only through Git and GitHub CLI, run from inside the clone, where they work as the clone account: the one in `origin`'s URL. Ask the developer before using another connection, such as a GitHub connector or MCP server.
- When unsure which account GitHub CLI works as, run `gh auth status` before writing: it must name the clone account. If it doesn't, or a write went out as another account, stop and tell the developer.
- If Git or GitHub CLI refuses, ask the developer rather than signing in, switching accounts, or setting a name and email.
- Before a GitHub CLI write, check that `gh repo set-default --view` shows `ThiagoRangel7/build123d`. With no default set, GitHub CLI targets upstream, so set it with `gh repo set-default ThiagoRangel7/build123d`. Write to upstream only with `--repo gumyr/build123d`.

## Our information

- The fork is ours, and public: it may hold Refracon's name, our repositories' names and our notes, but no confidential information.
- Everything that reaches upstream (issues, pull requests, comments, commits, attachments, and the files on a proposal branch) is about build123d alone: describe each problem as a general class of setups, with no Refracon information, our repositories' names included.

## Branches

| Branch | Whose | What it is |
|---|---|---|
| `upstream/dev` | Upstream's | Upstream's default branch, as last fetched. |
| `dev` | Upstream's | The fork's copy of upstream's default branch, the base for previewing proposals inside the fork. |
| `fork-main` | Ours | The fork's default branch: upstream's code, plus our files, such as this one, and our changes. |
| Work branches | Ours | One piece of work each, started from `fork-main` and named `<type>/<description>`, such as `feat/my-feature`. |
| `propose/<description>` | Offered upstream | A proposal branch: a copy of one work branch's change on top of `upstream/dev`. The only branch that goes upstream. |

`upstream` is push-disabled in the clone on purpose.

## Work branches

The developer decides whether to propose a piece of work once it's done, and its branch ends accordingly:

| The work | How its branch ends |
|---|---|
| A throwaway, such as an experiment | It isn't merged. |
| Ours only | It's squash-merged into `fork-main`. |
| Proposed, and upstream merges it | It isn't merged: the code reaches `fork-main` with the next upstream update. Close its issues by hand. |
| Proposed, and upstream declines it | It's squash-merged into `fork-main`, if we still want the change. |

A work branch that goes into `fork-main` does so through a pull request in the fork, squash-merged by default, with a Conventional Commit title. Squash merging keeps proposing open: a squash-merged work branch can still be proposed later, while after a merge commit the copy step in [Proposing](#proposing) finds nothing.

To bring newer upstream code into a work branch, update `fork-main` first and merge `fork-main` into the work branch.

For work we'll propose:

- Change our files in a work branch of their own, not in the one you'll propose, since that one may never be merged.
- Build on upstream's code, not on our own changes to upstream's files: the proposal won't have them. Tests on the proposal branch catch this.

## Proposing

```powershell
git fetch upstream
git switch -c propose/<description> upstream/dev
git diff --binary fork-main...<work-branch> | git apply --3way --index
git commit
```

- This copy step gives the proposal the work branch's whole change as one commit; a commit-by-commit copy would lose the conflict fixes in the work branch's merge commits. Write the message for upstream, in the style of `git log upstream/dev`.
- Push the proposal branch only once `git diff --name-only upstream/dev...HEAD` lists none of our files and the checks in CONTRIBUTING.md pass on it, since it holds exactly what upstream will get. Pushing any branch to the fork also runs upstream's CI there.
- Make each review fix on the work branch, where agents see our files, and copy it to the proposal branch with `git cherry-pick <commit>`.
- To preview a proposal in a draft pull request inside the fork, base it on `dev`, first synced with `gh repo sync ThiagoRangel7/build123d --branch dev`.

## Updating `fork-main` from upstream

Upstream's code is the one thing that reaches `fork-main` without a pull request. It comes in through a merge commit, made locally, since a squash or rebase would make the next update conflict on the same lines again.

```powershell
git switch fork-main
git pull --ff-only
git fetch upstream
git merge upstream/dev
git push
```
