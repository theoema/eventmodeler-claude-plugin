---
name: eventmodeling-building-slices
description: "Build every planned slice of an EventModeler model (or of some sheets) into the app repo: find the planned slices, run up to the configured number of builders at once, each building one slice on its own branch with `eventmodeling-building-a-slice`, and start the next as each finishes. Use when asked to build the planned slices, work the build queue, or keep building as slices get planned. Do not use for: building one named slice (use `eventmodeling-building-a-slice`), installing a build kit (use `eventmodeling-setting-up-builds`)."
---

# Building Slices

You keep the build queue moving: the model's **planned** slices are the queue, `claim_slice` is the lock, and each slice is built by one builder following `eventmodeling-building-a-slice`, on its own branch, into its own pull request. Slices are independent by design, so builders run side by side.

## Settings

Read `.eventmodeler/build.json` from the repo root (see `eventmodeling-setting-up-builds`). Besides the builder's own settings:

| Key | Default | Meaning |
|---|---|---|
| `modelId` | from your task | The model. |
| `sheets` | every sheet | Only build slices on these sheets (names). |
| `concurrency` | 3 | How many slices are built at once. 1 builds them one after another. |

## Step 1 — Find the queue

`get_model_view` lists each sheet's slices with their status (above 150 slices, pass `sheets` or `slices: true`). The queue is every slice whose status is `planned`, on the sheets in scope, in board order: sheets top to bottom, slices left to right. Leave out a slice whose only command or read model is a linked copy; its original's slice builds it.

If nothing is planned, say so and stop.

## Step 2 — Run the builders

Start up to `concurrency` builders, one slice each, oldest in board order first. Each builder gets: the model id, the sheet, the slice, and the instruction to follow `eventmodeling-building-a-slice`. How you start one depends on your harness:

- **Subagents or threads that can have their own checkout** (a separate worktree or copy per builder): start one per slice and let each claim and build its own. Give each its own checkout, or tell it to make one (`isolation: worktree`); two builders never share a working tree.
- **No subagents:** build the slices yourself, one after another, following `eventmodeling-building-a-slice` for each. `concurrency` doesn't apply.

When a builder finishes, start the next queued slice, until the queue is empty. Re-read the queue (Step 1) before each start: people plan more slices while you work, and other builders may have claimed some. A claim that fails with INVALID_STATE means someone else took the slice; move on to the next.

Don't claim slices for builders ahead of time. A claim says the slice is being built now.

## Step 3 — Report

Per slice: its pull request, or why it is blocked (the pin's question). Then what is left planned, if anything. Slices whose PR is open stay in-progress until the PR is merged; merging is the human's call unless `.eventmodeler/build.json` says `merge: auto`, in which case turn on auto-merge for each PR once its checks are set up, and the slice is set done when it merges.

## When a merge conflicts

Each slice lives in its own folder, so its PR seldom touches what another slice's PR does. When one does conflict after another merged, the slice's builder (or you) updates the branch: check it out in a fresh worktree, merge or rebase `base` in, regenerate what the kit generates (migrations, registries), run the slice's specs, push, and remove the worktree.
