---
name: eventmodeling-building-a-slice
description: "Build one planned slice of an EventModeler model into the app repo you are in: claim it, read it live from the model, implement it with the repo's build kit (or its own conventions), run its specs, open a pull request on its own branch, and report the PR back on the slice. Use when told to build a slice, or when eventmodeling-building-slices hands you one. Do not use for: choosing which slices to build or running several at once (use `eventmodeling-building-slices`), installing a build kit (use `eventmodeling-setting-up-builds`), or changing the model (the modeling skills)."
---

# Building a Slice

You turn one slice of the model into code in the app repo, on its own branch, and hand it back as a pull request. The model is the source of truth and stays live: you read the slice from EventModeler, never from a synced copy of the board, and nothing about the board is committed.

You were given a model and a slice (a name, column letter or sliceId, and its sheet), by a person, by `eventmodeling-building-slices`, or by the model's auto-build webhook (its body carries `modelId`, `sheetId`, `sliceId`, `sliceName` and `merge`). The repo's `.eventmodeler/build.json`, if there is one, names the model and the settings below. **A setting your task gives (such as `Merge: auto` from the auto-build switch) wins over `build.json`.**

## Settings

Read `.eventmodeler/build.json` from the repo root. Missing keys take these defaults:

| Key | Default | Meaning |
|---|---|---|
| `modelId` | from your task | The model to build from. |
| `base` | the repo's default branch | Branch to start from and open the PR against. |
| `appDir` | the repo root | Where the app the slices build into lives, in a monorepo (`services/main`). The kit's `.build-kit/`, its paths (`src/slices/…`) and its commands (typecheck, specs, migrations) are relative to it: run them from there. |
| `isolation` | `worktree` | `worktree`: build in a fresh git worktree of `base` and remove it when done. `none`: build in the checkout you are in (your harness already gave you an isolated one). |
| `landing` | `pr` | `pr`: one branch and pull request per slice. `main`: commit straight onto `base` (no PR). |
| `merge` | `manual` | With `landing: pr`. `manual`: a person merges the PR. `auto`: merge it as soon as its checks pass (Step 7). Your task's `Merge:` wins over this. |

## Step 1 — Claim

`claim_slice` with the model, sheet and slice, `by` (your agent or harness name) and, if your harness can give one, `link` (a URL that reopens your thread). It sets the slice in-progress and returns the slice: `spec` (the slice as build kits read it), `context`, `path`, `specHash`, and on a rebuild `previousBuild`.

If it fails with INVALID_STATE, the slice is not yours to build: someone else has it, or it is not planned. Stop and say so. Never set a slice in-progress with `update_slice` instead: that is not a claim, and two builders would take the same slice.

## Step 2 — Isolate

If your harness already started you in a worktree or copy of your own (not the repo's main checkout), build there: fetch, start your branch from the latest `base`, and skip the rest of this step. Otherwise, with `isolation: worktree`, create a git worktree of `base` on a new branch named after the slice (for example `slice/<context>-<slice>`, lower-case, hyphens) outside the repo's working tree, and do everything below in it. Install the repo's dependencies there as its README or AGENTS.md says. With `isolation: none`, create the branch in the checkout you are in.

## Step 3 — Write the spec where the kit reads it

Write `spec` as JSON to `path`, relative to the app (`appDir`, else the checkout root): `.build-kit/.slices/<context>/<slice>/slice.json`. This file is a hand-off to the kit for this build only: make sure `.build-kit/.slices/` is in `.gitignore`, and never commit it. To read it again later in the build, call `get_slice_spec`; do not fetch other slices into files.

The model has more than this slice. When the slice reads events or read models built elsewhere, the code that exists for them is in the repo; for anything not built yet, `get_slice_view`, `find_references` and `trace_field` answer from the model.

## Step 4 — Decide: build, update or nothing

- **No `previousBuild`, or no code for the slice in the repo:** build it.
- **`previousBuild.specHash` equals `specHash`, and the slice's code exists:** the slice has not changed since it was built. Do not rebuild: run its specs (Step 6), and if they pass, finish with Step 8 and report `status: done`, saying it was unchanged.
- **Otherwise:** the model changed since it was built. Diff `spec` against the existing code, field by field and scenario by scenario, and fix every difference. Change only what the spec changed.

## Step 5 — Implement

If the app has a build kit (`.build-kit/CLAUDE.md` in `appDir`, and build skills such as `build-state-change`, `build-state-view` and `build-automation` in its skills folder), read `.build-kit/CLAUDE.md`, then use the kit's skill for the spec's `sliceType`:

| `sliceType` | Kit skill |
|---|---|
| STATE_CHANGE | `build-state-change` |
| STATE_VIEW | `build-state-view` |
| AUTOMATION | `build-automation` |
| TRANSLATION | `build-automation`, unless the slice's comments or the kit say otherwise |

Follow the kit's skill completely; it holds the stack's conventions and worked examples. Without a kit, follow the repo's AGENTS.md (or README) and the shape of the slices already built.

Build kits written for the Eventmodelers platform name that platform's commands. They mean these here:

| The kit says | Do instead |
|---|---|
| run `/load-slice`, or re-fetch `slice.json` | `get_slice_spec`, and write `spec` to `path` again |
| its build-baseline check or record | Step 4 above. The server records the baseline when you claim. |
| record a status (slice-status, `/update-slice-status`) | `report_build` in Step 7 |
| `/request-feedback`, or mark the slice Blocked | `create_pin` on the slice with the specific question, then `report_build` with `status: blocked`, and stop |
| record a learning (its `learn` command) | add one file `.build-kit/learnings/<short-topic>-<slug>.md` holding the one line, and commit it with the slice. One file per learning, so builds running side by side never conflict. |
| read the learnings (`.build-kit/AGENTS.md`) | read `.build-kit/AGENTS.md` if it exists, and every file in `.build-kit/learnings/` |
| record an info, decision or limitation (its `info` command) | one line in the pull request description; for something the modeler should see on the board, `set_note` with `append: true` on the slice's column |

**Every field, event, command, read model and rule comes from the spec. Invent nothing.** When a detail is unclear, make the most sensible assumption from the spec, its scenarios and the surrounding model, build it, and say so in one line as a code comment and in the PR description. Ambiguity alone is never a reason to stop. Only when the slice literally cannot be built (no elements, or parts that contradict each other) do you ask: `create_pin`, then `report_build` with `status: blocked`.

## Step 6 — Check

Run the checks the kit or the repo names: typecheck, then this slice's specs. A slice's tests are its scenarios on the board, one per scenario, named with the scenario's title; the kit says how. Fix what fails. Never commit code that fails its checks.

## Step 7 — Land

- **`landing: pr`:** first bring your branch up to date with the latest `base` (fetch, then rebase or merge; another slice may have landed while you built), resolve any conflict keeping both, and rerun the checks. Commit with `feat: <Slice Name>` (plus any learning files), push the branch, and open a pull request against `base`. Title it after the slice. In the description: the slice and its sheet, the assumptions you made, and one line per scenario the specs cover. Then `report_build` with `pr` (its URL). The slice stays in-progress until the PR is merged; whoever merges it sets it done.
  - **`merge: auto`:** merge the PR once its checks pass. A repository with no checks on the PR: merge it now. One with checks: turn on auto-merge for it (on GitHub `gh pr merge --auto`), and if your harness can wait for the merge (T3 Code: watch the pull request until it merges), set the slice done with `report_build` when it has merged. A PR that can't merge (a conflict, a failing check) is yours to fix as in Step 8, then it merges.
- **`landing: main`:** rebase onto the latest `base`, commit `feat: <Slice Name>` onto it and push, then `report_build` with `status: done`.

If pushing or opening the PR fails for a reason you can't fix (no access, no remote), leave the commit on the branch, `report_build` with `status: blocked`, and `create_pin` saying where the branch is.

## Step 8 — Clean up

With `isolation: worktree`, remove the worktree once the branch is pushed; the branch stays for the PR. If the PR later needs a change (review comments, a conflict after another slice merged), check the branch out in a fresh worktree, fix it, push, and remove it again.

To give up a slice you claimed without building it (you hit a limit, the user stopped you), `report_build` with `status: planned`: that clears the claim so another builder can take it.

## Reply

The slice, the PR (or the commit on `base`), what the specs cover, and the assumptions you made. If it is blocked, the pin's question.
