---
name: eventmodeling-setting-up-builds
description: "Set up an app repo so agents can build an EventModeler model's slices into it: link the repo to the model in `.eventmodeler/build.json`, choose how builds run (how many at once, worktrees, PR per slice or straight to the base branch, manual or automatic merge), and install a build kit (a stack's build skills and starter, for example one written for the Eventmodelers platform) without syncing the board into the repo. Use when asked to set up building, connect a repo to a model, or install a build kit. Do not use for: building slices (use `eventmodeling-building-slices` or `eventmodeling-building-a-slice`)."
---

# Setting Up Builds

An app repo is ready to have slices built into it when it knows its model, and how the code is built: either a build kit or the repo's own conventions. The model stays in EventModeler; builders read each slice live when they build it, so nothing about the board is synced or committed.

## Step 1 — The model

Ask which model (and, if not the whole model, which sheets) this repo implements, unless you were told. `list_models` lists the models you can open.

## Step 2 — `.eventmodeler/build.json`

Write it at the repo root and commit it. Every key but `modelId` is optional; ask about the ones the person cares about and take the defaults for the rest.

```json
{
  "modelId": "<model id>",
  "sheets": ["Accounts", "Checkout"],
  "base": "main",
  "concurrency": 3,
  "isolation": "worktree",
  "landing": "pr",
  "merge": "manual"
}
```

| Key | Default | Choices |
|---|---|---|
| `sheets` | every sheet | Sheet names to build from. |
| `base` | the default branch | Branch builds start from and PRs target. |
| `concurrency` | 3 | Slices built at once; 1 is one after another. |
| `isolation` | `worktree` | `worktree`: each build in its own git worktree, removed afterwards. `none`: the harness gives each builder its own checkout already. |
| `landing` | `pr` | `pr`: a branch and pull request per slice. `main`: commit each slice onto `base`. |
| `merge` | `manual` | `manual`: a person merges each PR. `auto`: builders turn on auto-merge, so a PR merges once its checks pass. |

## Step 3 — How the code is built

**With a build kit** (a git repository holding a stack's build skills, kit rules and starter app, in the layout `templates/root`, `templates/build-kit`, `templates/.claude/skills`):

1. Clone the kit to a temporary folder outside the repo.
2. A new app: copy `templates/root/` into the repo root. An existing app: skip the starter; never overwrite the app's files.
3. Copy `templates/build-kit/` to `.build-kit/` and `templates/.claude/skills/` into the repo's skills folder (`.claude/skills/` for Claude Code; the folder your harness reads skills from otherwise). Copy only the kit's own build skills and rules; if the kit also ships skills that talk to the Eventmodelers platform (connect, load-slice, update-slice-status, request-feedback), leave those out: `eventmodeling-building-a-slice` does their part against this model.
4. Leave out the kit's runner prompts (`.build-kit/lib/`): they drive the Eventmodelers platform's task queue, not this one.
5. Add `.build-kit/.slices/` to `.gitignore`: builders write one slice there for the kit to read during a build, and it is never committed. Create `.build-kit/learnings/` with a `.gitkeep`: builders record learnings there, one file each.
6. Note the kit's source (its git URL and commit) in `.eventmodeler/build.json` as `"kit": {"source": "<url>", "commit": "<sha>"}`, so it can be updated later the same way.
7. Follow the kit's own setup in its README (installing dependencies, starting its local services), and run its checks once on the empty starter.

**Without a kit:** make sure the repo's AGENTS.md (or README) says how a slice is laid out, how its tests are written (one test per scenario on the board, named with its title) and which commands check the build. Builders follow it.

## Step 4 — Plan and build

Commit the setup. Slices are built when someone sets them to planned on the board (or with `update_slice`); `eventmodeling-building-slices` then builds them.

## Reply

The model and sheets the repo builds, the settings chosen, the kit installed (source and commit) or the conventions builders will follow, and what is needed before the first build (local services, credentials).
