# Git workflow for spec-driven work

This is how implementation work moves through git when it is driven by a feature spec under `.features/` and tracked in that feature's progress checklist. It applies to agents and people alike. The goal is a history where every branch maps to a unit of the feature spec, every commit is one reviewable change, and no milestone is considered done until the user has confirmed it.

Related files, by role:

- Plan (`.features/<date>-<slug>-plan.md`): context, audit, decisions, risks.
- Spec (`.features/<date>-<slug>-spec.md`): phases, milestones, requirements, testing and acceptance criteria.
- Progress checklist (`.features/progress_checklist_<slug>.md`): the only place status is recorded.

## 1. Branches

Every phase and every milestone gets its own branch. Milestone branches hang off their phase branch; phase branches hang off `main`.

```
main
└── phase-<N>                         one per phase, from main
    ├── ms/<slug>-m<N>.<M>            one per milestone, from the phase branch
    ├── ms/<slug>-m<N>.<M+1>
    └── ...
```

Naming:

| Branch    | Pattern              | Example                           |
| --------- | -------------------- | --------------------------------- |
| Phase     | `phase-<N>`          | `phase-1`                         |
| Milestone | `ms/<slug>-m<N>.<M>` | `ms/supabase-cli-migrations-m1.2` |

`<N>` is the phase number from the spec. `<slug>` is the spec slug, the same one used in the progress checklist filename; the milestone branch carries it so milestone branches from different specs never collide.

Rules:

- Create the phase branch from an up-to-date `main` when the phase starts.
- Create each milestone branch from the phase branch when that milestone starts. Do not start the next milestone branch until the current one has been verified and merged (Section 4).
- A milestone branch merges into its phase branch. Milestone merges into the phase branch can be fast-forward or a merge commit; use a merge commit so the milestone boundary is visible in history.
- **Every merge into `main` goes through a pull request. No direct pushes to `main`, ever.** This applies to phase branches, planning and documentation branches, hotfixes, and one-line changes alike. Never commit on `main`, never `git push origin main`, never `git merge` into a local `main` and push it. If you find yourself on `main` with changes, move them to a branch (`git switch -c <branch>`) and open a PR. A phase branch opens its PR once every milestone in the phase is verified.
- Never rewrite history on a branch someone else may have pulled. Rebasing a milestone branch onto its phase branch before merging is fine while it is still private.
- Delete milestone branches after they merge. Keep phase branches until the phase PR merges to `main`, then delete them.

## 2. Commits

Each atomic change is its own commit. "Atomic" means one logical change that could be reverted on its own without leaving the branch in a broken state: one file rename, one new script, one test rewrite, one documentation update. A milestone usually produces several commits.

Rules:

- Do not bundle unrelated changes into one commit, even when they belong to the same milestone.
- Do not split one logical change across commits just to make more of them.
- Every commit on a milestone branch must leave `npm run lint`, `npx tsc --noEmit`, and `npm test` passing, unless the spec says a milestone intentionally leaves them red until a later commit in the same milestone. If so, say that in the commit message.
- Commit message format:

  ```
  <area>: <what changed, imperative, under 72 characters>

  <why, and anything a reviewer needs that is not obvious from the diff>

  Spec: <slug> <milestone id>
  ```

  Example:

  ```
  supabase: add conversion script for legacy migrations

  Reads schema.sql and migration-002 through 013, writes timestamped
  CLI migrations, strips top-level begin/commit, and archives sources.
  Refuses to overwrite existing targets.

  Spec: supabase-cli-migrations M1.2
  ```

- Commits made by an agent end with the attribution line the harness specifies for that session, after the spec line.
- Updating the progress checklist is its own commit at the end of the milestone (Section 3), not folded into a code commit.

## 3. The milestone loop

For every milestone, in order:

1. **Start.** Create the milestone branch from the phase branch. In the progress checklist, set the milestone status to `in progress` with the date. Commit that change.
2. **Work.** Make the changes the spec's Requirements call for, one atomic commit at a time. Tick task boxes in the progress checklist as each lands; these ticks can ride in the same commit as the change they describe.
3. **Summarize.** Stop and give the user a milestone summary (Section 4). Do not merge, do not start the next milestone, do not tick acceptance boxes yet.
4. **Wait for verification.** The user checks the acceptance criteria by hand, using the summary. They may ask for changes; those go on the same milestone branch as further atomic commits, and the summary is re-issued.
5. **Close the milestone.** Once the user confirms, tick the acceptance boxes, set the milestone status to `done` with the date, add a log line if anything notable happened, and commit the checklist update. Merge the milestone branch into the phase branch with a merge commit. Delete the milestone branch.
6. **Ask before continuing.** Ask the user whether to proceed to the next milestone. Wait for a yes. A no, or silence, means stop.

When the last milestone of a phase closes, open a pull request from the phase branch to `main`. The PR description lists every milestone in the phase with a one-line result each and links to the checklist. After the PR merges, ask the user whether to start the next phase before creating its branch.

## 4. The milestone summary

The summary is what the user verifies against, so it has to stand on its own. It is written in the chat and is also pasted into the progress checklist log if it contains findings worth keeping. Format:

```
Milestone <id> <title> is ready for verification.

Branch: ms/<slug>-m<N>.<M> (<k> commits)

What changed:
- <one line per commit, or per logical change>

Automated checks:
- <testing item from the spec>: passed / failed, with the command run
- ...

Acceptance criteria, verified automatically:
- <acceptance item>: met, evidence: <what proves it>

Acceptance criteria, needing your check:
- <acceptance item>: <exactly what to look at and what "met" looks like>

Not done / deviations:
- <anything the spec asked for that was skipped, changed, or is blocked, and why>

Please verify the items above. Reply "verified" to close the milestone, or tell me what to change.
```

Rules:

- Every acceptance item in the spec appears in one of the two acceptance lists. None is silently omitted.
- "Verified automatically" means a test, script, or command produced the evidence. Name it. A reading of the diff by the agent is not automatic verification and goes in the "needing your check" list.
- Failures are reported as failures, with output. A milestone can be summarized with a failing check if the spec allows it or the failure is the finding; the user decides.
- The "not done" list is never empty by omission. If everything was done, say so explicitly.
- "What changed" names the automated tests this milestone added (per Section 3 step 2) alongside the behavior changes they cover, not just that "tests were added." "Automated checks" includes running them, not only the items the spec's own Testing section lists.

## 5. Where status lives

Only the progress checklist records status. The plan and the spec are not edited for progress. If the work reveals that the spec is wrong, fix the spec in its own commit on the milestone branch, say so in the summary, and log it in the checklist.

## 6. Quick reference

```
# phase start (from main)
git switch main && git pull
git switch -c phase-<N>

# milestone start (from the phase branch)
git switch phase-<N>
git switch -c ms/<slug>-m<N>.<M>
# set status to in progress in the checklist, commit

# ... atomic commits ...

# after the user replies "verified"
# tick acceptance, set done in the checklist, commit
git switch phase-<N>
git merge --no-ff ms/<slug>-m<N>.<M>
git branch -d ms/<slug>-m<N>.<M>
# ask: proceed to the next milestone?

# phase end: PR only, never push main
gh pr create --base main --head phase-<N>
# after merge, ask: start the next phase?

# any other change bound for main (docs, planning, hotfix): same rule
git switch main && git pull
git switch -c <short-branch-name>
# ... commits ...
git push -u origin <short-branch-name>
gh pr create --base main --head <short-branch-name>
```
