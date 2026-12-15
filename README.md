# Cornerstone Worktrees

![Cornerstone Worktrees](assets/banner.png)

A status bar pill and panel that show the git repositories and worktrees in your
project folders: the branch of each, how many files are changed, how far it is ahead
or behind, and which coding agents or Godot editors are running in it.

## What it does

- **Bar pill**: the number of repositories with changes or running work. It collapses
  to a single icon when everything is clean. Left click opens the panel. Right click
  rescans now.
- **Panel**: each repository with its branch, changed-file count, ahead and behind
  counts, last commit time, and the processes running in it. Filter to Active or All.
  Click a row to open a terminal there. A lazygit action (shown as `󰊢` in the panel
  hint line) opens lazygit in that repository instead.
- **Processes**: Godot, Claude, Codex, Devin, AGY and Muse processes are tagged when
  their working folder is inside a repository.

## Install

Needs an Omarchy shell with plugin support, `python3`, and `git`.

```sh
omarchy plugin add https://github.com/KushBeaverTTV/cornerstone-worktrees.git --enable
```

Optional: `lazygit` for the lazygit key.

## Configure

By default the plugin looks at the folders `~/Projects`, `~/Work`, `~/Code`, `~/dev` and
`~/src`. It uses those that exist. To choose your own, either:

- set `CORNERSTONE_WORKTREES_ROOTS` to a colon-separated list, for example
  `CORNERSTONE_WORKTREES_ROOTS=~/code:~/clients`, or
- write one folder per line in `~/.config/cornerstone-worktrees/roots` (lines starting
  with `#` are ignored).

Only the folders directly inside each root are checked. A repository deeper down is not
listed, so a root with a very large tree stays fast.

## How it reads git

The scanner runs `git status` and `git log` in each repository it finds. It does not
fetch, commit, or change any file. Git's optional index refresh is turned off, and
credential prompts are disabled, so the scan never waits for input.

A detached HEAD is shown as `(detached)`. A repository with no remote shows zero ahead
and behind.

## Troubleshooting

- **The panel lists no repositories.** No folder directly inside the roots contains a
  `.git`. Check the roots above, or run `python3 bin/scan-worktrees.py` from the plugin
  folder to see the JSON it finds.
- **Opening a terminal does nothing.** The plugin uses `xdg-terminal-exec` if it is
  installed, otherwise `omarchy-launch-terminal`, otherwise `foot`.
- **The lazygit action does nothing.** Install `lazygit`.

## Tests

```sh
node tests/run.js
```

The tests cover parsing and filtering of the scan results. They do not run git.

## Where this came from

Part of the Cornerstone set of Omarchy shell plugins by Kush Beaver Productionz. The
process names it tags are the coding tools the author runs; the list is in
`bin/scan-worktrees.py`.

## Not finished

- The process list is fixed in code. You cannot add your own names yet.
- Not run on a machine with very large or unreadable folder trees (see the PR for what
  was checked).

## Licence

MIT. See [LICENSE](LICENSE).
