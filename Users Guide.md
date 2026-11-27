# GitBatchCommit Users Guide

## What Is GitBatchCommit?

GitBatchCommit lets you commit and push changes to multiple Git repositories at once with a single commit message. This is particularly useful when a shared library change affects many projects — rather than opening each repository individually, you select the modified ones, type your message, and push them all in one operation.

## Getting Started

### Requirements

- **Git** must be installed and available on your system PATH
- **Windows** 10 or later
- An internet connection for push/pull operations

### First Launch

When you first start the application, the repository list will be empty. You need to add your Git repositories.

### Adding Repositories

**Drag and drop** is the easiest method:

1. Open Windows Explorer alongside GitBatchCommit
2. Select one or more folders that contain Git repositories (folders with a `.git` subfolder, or a `.git` file for a linked worktree or submodule)
3. Drag them onto the GitBatchCommit window
4. They appear in the list with their local status.  Adding does not contact the remote, so how they stand against it shows at the next refresh (**F5**)

You can drag multiple folders at once.  A folder that is already listed is reported in the log as `Already in the list`.  While an operation is running, dropped folders are ignored: drop them again when it has finished.

You can also use **File > Add Repository** to browse for a single folder.

Repositories are saved automatically — they persist between sessions.

**Only add repositories you trust.**  When GitBatchCommit commits or pushes, the repository's own Git hooks run (versions before 1.9.0 switched them off), so adding a repository to the list means trusting its hooks.

### Initialising a New Repository

If you drop a folder that is **not** already a Git repository, the app offers to set it up for you on GitHub:

1. A dialog asks whether to initialise it and push it to a new GitHub repository: **Yes** or **No**
2. You enter the repository name and description, and choose public or private (private is the default).  A name GitHub would reject is refused, with a suggestion
3. You select the **project type** (Delphi, Python, C#, etc.) — this generates an appropriate `.gitignore`
4. When you drop several folders, all the questions are asked first.  Then the app initialises Git, creates the GitHub repository, commits all files, and pushes, in the background

You can do the same for one folder with **GitHub > Initialise & Push to GitHub...**.  That command also accepts a folder that is **already** a Git repository: if it has no `origin`, a GitHub repository is created for it, and its commits are then pushed.  If a run stops part-way (a failed push, say), run the command again on the same folder and it carries on from where it stopped.

This is the quickest way to get a new project under version control and hosted remotely.

### Removing Repositories

Tick repositories in the list, then use **File > Remove Selected** and confirm. This only removes them from the app's list. No files are deleted from disk.

### Deleting Repositories

Tick the repositories you want gone, then use **File > Delete Selected...** (or **Delete Selected...** on the right-click menu).  The File menu command acts on the **ticked** rows.  On the right-click menu it acts on the row you right-clicked when that row is not ticked, and on every ticked row when it is.

The dialog names every repository it is about to act on, and asks which of three things to delete. You can pick any combination:

- **Remove the entry from this list** — the harmless one. Nothing on disk or on the host is touched
- **Delete the remote repository on its host** — deletes it on GitHub, with its issues, releases and history (a remote on any other host cannot be deleted from here). This is permanent; the app cannot get it back
- **Delete the local folder** — sends the folder to the Recycle Bin, so you can restore it from there

Either of the last two needs the word `DELETE` typed in capitals before the Delete button will work. Just removing entries does not.

Each line reads name, then the resolved remote, then the folder - scroll the list sideways if a path runs past the edge. If none of the checked repositories has a remote the app can delete, that option is greyed out and says so.

Ticking the local folder automatically ticks and locks the entry removal — an entry whose folder is gone can only ever show Error, so it goes with the folder.

The remote it deletes is the one your branch actually tracks, which is what the Remote column shows — not necessarily `origin`. The dialog spells it out as `GitHub: owner/name` so you can see exactly which repository on the host is about to go.

Things that will stop it:

- **GitHub refuses the deletion.** Your access token needs the `delete_repo` scope. It is not included in `repo`, so a token that has worked for everything else here can still be refused. Add the scope under GitHub > Settings
- **A file in the folder is open.** Close the editor, Git client or indexer holding it and try again
- **A step fails part-way.** The repository is left exactly as it was — a failed remote deletion does not go on to delete your local folder, and a failed folder deletion keeps the list entry so you can retry. The log gives the reason for each one

## Understanding the Display

### The Repository List

Each row shows:

| Column | What It Shows |
|--------|---------------|
| **Name** | Repository folder name |
| **Path** | Full path on disk |
| **Branch** | Current Git branch (usually `main`) |
| **Remote** | Hosting provider: GitHub, Other, or None (Codeberg shows as Other since 1.9.0) |
| **Tracked Files** | Number of files Git is tracking |
| **Modified** | Number of changed/new/deleted files |
| **Status** | Current state (see below) |
| **Version** | Version from Delphi `.dproj` file, if present |

Click any column header to sort. Click again to reverse the order.

### Status Colours

Rows are colour-coded:

| Colour | Status | Meaning |
|--------|--------|---------|
| Light green | Clean | No local changes, up to date with remote |
| Light yellow | Modified | You have uncommitted changes. Reads `Modified - n to pull` when the remote is ahead as well |
| Strong red | Conflicted | Unmerged paths, or an unfinished merge/rebase |
| Light orange | Pull Required | The remote has new commits you don't have locally |
| Pale green | Push Required | Committed work that has not been pushed.  Reads `Push Required (not on the remote)` for a branch that has never been pushed |
| Light purple | Diverged | Commits on both sides - ahead AND behind |
| Light red | Error | Path doesn't exist, or Git command failed |

A repository that is modified **and** behind its remote has **" - n to pull"** appended. Commit & Push refuses it before staging anything, so the changes stay uncommitted and Pull Selected is enough to make it pushable - far better than committing and then having the push rejected.

A repository whose only changes are build output (`.dcu`, `.map`, `Win64\Release\` and so on) has **" - build output only"** appended to its status. Such a repository does not count as Modified, so Commit & Push deliberately skips it - the status text says so rather than leaving it out silently.

If the remote could not be reached during a refresh, **" - fetch failed"** is appended: the comparison with the remote is based on what was last fetched, so it may be out of date.

### When an operation refuses

GitBatchCommit refuses rather than guessing whenever it cannot be sure of a repository's state - an unfinished merge, rebase, cherry-pick, revert or bisect; unresolved conflicts; a detached or unborn HEAD; or a `git status` that failed or timed out. The reason appears in the log for that repository and the rest of the batch carries on.

Force Push additionally refuses if the remote has moved on since the list was last refreshed, if the last refresh could not fetch from the remote (the status ends `- fetch failed`), or if no upstream commit was recorded at the last refresh (use Push Only for a branch that has never been pushed). Note that Force Push does **not** create a backup branch - only Pull does - so that refusal is the only thing standing between you and someone else's commits. Refresh, review what came in, then decide.

### Closing during an operation

If you close the window while Git work is running, you are asked whether to cancel it. The window normally closes within a second or two of answering **Yes**, because cancellation is checked between repositories. If a Git call is stuck on a network timeout the window stays open and asks you to try again shortly - it will not free anything out from under a running operation.  A Delete Selected in progress stops after the repository it is on; close the window again once it has.

While an operation is running, every command that starts Git work is greyed out, and so is the right-click menu.

### What the Remote Column Means

It shows the provider of the remote your branch actually **tracks**, which is the one a push or pull will contact - not necessarily `origin`. If a branch tracks a different remote, the column names that one.  Any host other than GitHub, Codeberg included, shows as **Other**: such a repository can still be committed, pushed and pulled.  So if it says Other on a repository you believe is on GitHub, the branch is tracking the wrong remote; check with `git rev-parse --abbrev-ref @{u}`.

### Refreshing Status

This happens by itself when you start the application. The list appears straight away with the Branch, Remote, Tracked Files, Modified, Status and Version columns blank, and they fill in over the next few seconds as each repository is checked. The log panel finishes with `Refresh complete.`

To refresh again later, press **F5** or use **File > Refresh Status**. This runs in the background — the UI stays responsive while repositories are checked in parallel.

## Daily Workflow

### The Typical Commit Cycle

This is what you'll do most often:

1. Make changes to your projects in the Delphi IDE
2. Switch to GitBatchCommit
3. Press **F5** to refresh (modified repos turn yellow)
4. Click **Select Modified** to tick all changed repos
5. Type your commit message in the text field at the bottom
6. Press **Ctrl+Enter** or click **Commit & Push Selected**
7. Confirm the dialog

Only ticked repositories whose status is **Modified** are committed; if some ticked ones are not, the confirmation lists them as skipped.  Those repositories are staged (`git add -A`), committed with your message, and pushed to their remote. The operation runs in the background — you can watch progress in the log panel.  If any repository does not complete, a message names it (the log says why), and your commit details are kept so you can use them again.  The repository's own Git hooks run, just as they would from the command line.

### Adding Details to Your Commit

For a more detailed commit message (like the standard Git summary + body format):

1. Click the **...** button next to the commit message field
2. A details panel expands below the list
3. Type your extended description there
4. The commit message will be: your summary line, a blank line, then the details
5. The details are cleared once every repository in the batch has succeeded

### Reusing Previous Messages

- Click the **down arrow** button to see your last 20 commit messages
- Click the **triangle** button to pick from saved templates
- Manage templates via **File > Templates** (a blank template, or one already in the list, is refused)

## Selection Tools

| Button/Action | What It Does |
|---------------|--------------|
| **Select Modified** | Ticks only repos with changes (yellow rows) |
| **Select All** | Ticks all visible repos |
| **Select None** | Unticks everything |
| **Shift+Click** | Ticks or unticks a range of consecutive repos |

## Filtering

### By Status

Use **View > Filter** to show only repos with a specific status (All, Clean, Modified, Conflicted, Pull Required, Push Required, Diverged, Error).

### By Group

Use the **Group** dropdown in the toolbar. Groups let you organise repos into categories (e.g., "DBiWorkflow", "Libraries", "Tools").

To assign a group: right-click a repository and choose **Set Group**.  If the row you right-click is ticked, the group goes to every ticked repository; if it is not ticked, only to that row.

## Appearance

Use **View > Style** to change the look of the application: Windows Modern MountainMist (the default), Carbon, Glow, Windows, Windows10 Dark or Windows11 Modern Light. The change applies at once and is remembered the next time you start the program.

## Pull Operations

### Pulling Changes

When a repository shows "Pull Required" (orange):

- **Right-click > Pull** for a single repo
- **Pull Selected** button for multiple repos at once

Both work the same way.  Before pulling, the app shows:
1. A warning that local files may be modified
2. A preview of incoming changes, fetched first
3. An automatic backup branch is created (named `backup-YYYY-MM-DD-HHMMSS-zzz`) for each repository that has incoming changes, or whose preview failed.  A repository with nothing incoming gets no backup branch.  If the backup branch cannot be created, that repository is not pulled

### Resolving Conflicts

If a merge performed outside this application has left conflicts:

1. Click **Resolve Conflicts** — this keeps your local version of conflicted files and **discards the incoming remote version of those files**.  Files that merged without a conflict keep the merged result, and uncommitted or untracked files are left alone.  It only acts on a repository with a merge actually in progress; others are skipped, and one in the middle of a rebase or cherry-pick is refused
2. The resolution is committed and pushed for you; if the push fails, click **Push Only** to send it to the remote

For complex merges requiring manual review, use an external Git client instead.

## Push Operations

| Button | When to Use |
|--------|-------------|
| **Commit & Push Selected** | Normal workflow — stages, commits, and pushes |
| **Push Only** | When you've already committed locally but haven't pushed yet.  For a branch that has never been pushed, it sets the upstream as well |
| **Force Push** | When you need to overwrite the remote with your local code (use with care — requires double confirmation). Uses `--force-with-lease`, so it aborts rather than overwriting if someone else has pushed since your last fetch.  Refused when no upstream commit was recorded at the last refresh |

**Reading the Status column**

| Status | What it means | What to do |
|--------|---------------|------------|
| Clean | Nothing to do | — |
| Modified | Uncommitted local changes | Commit & Push |
| Conflicted | Unmerged files, or a half-finished merge/rebase | Resolve Conflicts, or finish the operation in your Git client. Commit & Push will refuse until you do |
| Pull Required (n) | The remote has n commits you do not | Pull Selected |
| Push Required (n) | You have n commits the remote does not | Push Only |
| Push Required (not on the remote) | The branch has never been pushed | Push Only (it sets the upstream) |
| Diverged (+a/-b) | Both — you and the remote have moved on separately | Pull first, then push; or Force Push if your copy is authoritative |
| Error | Not a valid or reachable repository | Check the path exists and contains `.git` |

## Remote Provider Integration

### GitHub

- **GitHub > Settings** — enter your username and personal access token (generate at github.com/settings/tokens, needs `repo` scope, plus `delete_repo` if you want Delete Selected to remove GitHub repositories).  Enter both or neither: a username without a token, or the reverse, is refused  GitHub is reached with that token only: your Windows sign-in is never sent to any server, so a network proxy that requires Windows sign-in may refuse the request (not tested).
- **GitHub > Initialise & Push to GitHub** — creates a new GitHub repo and pushes your local code to it, in the background (see [Initialising a New Repository](#initialising-a-new-repository))
- **GitHub > Migrate Selected Repository to GitHub** — moves the selected repository from Codeberg (or another host) onto GitHub

### Codeberg

Removed in 1.9.0: there is no longer a Codeberg menu, Codeberg settings, *Initialise & Push to Codeberg* or *Migrate to Codeberg*.  A repository on Codeberg shows as **Other** in the Remote column and can still be committed, pushed and pulled, or migrated to GitHub.  A Codeberg username and token saved by an older version are ignored, and removed from the configuration file the next time it is saved.

### Migrating to GitHub

Select a repository, then pick **Migrate Selected Repository to GitHub** (under the GitHub menu).  The GitHub repo is created, `origin` is repointed to it, and all branches and tags are pushed.  The previous origin URL is kept as a secondary remote named `old-origin` so it can be restored.  The old remote repository is not deleted by the migration.  Once you are satisfied with it, delete the old one via its host's web UI — Delete Selected cannot do it, because it deletes only GitHub remotes, and it targets the remote your branch now **tracks**, which migration has already repointed at GitHub.

### Changing Visibility

Right-click a repository and choose **Set Public** or **Set Private** to change its visibility on GitHub.  The change runs in the background.

## Context Menu (Right-Click)

Right-click any repository in the list for:

| Option | What It Does |
|--------|--------------|
| **Set Public / Set Private** | Changes remote visibility |
| **Edit .gitignore** | Opens the repo's `.gitignore` in your default editor |
| **Fix .gitignore** | Adds standard Delphi ignore patterns to the `.gitignore`, keeping its line endings and encoding.  Files Git already tracks stay tracked: run `git rm --cached <file>` and commit to stop tracking one |
| **Open in Explorer** | Opens the repo folder in Windows Explorer |
| **Open in Git Client** | Opens in your configured external Git client |
| **Pull** | Pulls changes from remote, with the same preview and backup as Pull Selected |
| **Set Group** | Assigns a group for filtering - to the right-clicked row when it is not ticked, to every ticked row when it is |
| **Delete Selected...** | Deletes the right-clicked row when it is not ticked, or every ticked row when it is - list entry, remote repository and/or local folder. See [Deleting Repositories](#deleting-repositories) |

## Delphi-Specific Features

### Version Display

For Delphi projects, the Version column shows the `FileVersion` from the `.dproj` file. The app reads the `.dproj` in the repository root, and only scans subdirectories when there is none.

Within that file it works out the version the project's **active configuration** actually builds — its default Config and Platform — rather than simply taking the biggest number it can find. That matters because a `.dproj` can carry a version on a configuration that is never built: GITLAKMCP had `2.0.0.0` on a group that loses and `1.0.0.347` on the one that wins, and every binary it produced said 1.0.0.x. Taking the biggest number would have tagged a release `v2.0.0.0`, a version that never existed.

Where several separate `.dproj` files are found, the highest of the resolved versions wins. A file the app cannot make sense of is ignored rather than allowed to win with a bigger number.

### Automatic Version Tagging

When you commit a Delphi project, the app automatically:
1. Reads the version from the `.dproj` file
2. Creates an annotated Git tag (e.g., `v1.5.0.38`)
3. Pushes the tag to the remote

Tags appear in your GitHub Releases section.

### delphi-lookup Integration

If [delphi-indexer](https://github.com/JavierusTk/delphi-lookup) is installed, the app automatically triggers a reindex after each batch of commits. This keeps your delphi-lookup symbol database up to date. If delphi-indexer is not installed, this step is silently skipped.

## Settings

### Application Settings (File > Settings)

- **Git Client Path** — path to an external Git client (e.g., Fork, SourceTree) for "Open in Git Client". Point it at `git.exe` to make GitBatchCommit use that executable for its own Git calls; any other executable is used only for **Open in Git Client**
- **File Pattern** — optional pattern for selective staging (e.g., `*.pas *.dfm`). When empty, `git add -A` stages everything
- **delphi-indexer Path** — auto-detected; override here if needed

### Configuration File

Settings, credentials, repositories, commit history, templates, and the chosen visual style are stored in:

```
%APPDATA%\GitBatchCommit\repositories.json
```

This file is outside the project directory and is never committed to Git.

If the file cannot be read, it is copied to `repositories.json.unreadable-<date>-<time>` beside it, a warning tells you where, and the app starts with an empty list; your old file is never written over before that copy exists.  If something goes wrong saving your settings, templates or credentials, you are told, rather than the log claiming they were saved.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **F1** | Open this help guide |
| **F5** | Refresh all repository statuses |
| **Ctrl+Enter** | Commit & Push Selected |
| **Ctrl+A** | Select all text (in log panel) |
| **Shift+Click** | Range selection in repository list |

## Troubleshooting

### No Repositories After Startup

If your repository list is empty after restarting, the configuration file may have been reset. Re-add your repositories via drag-and-drop.  If a warning at startup said the file could not be read, your old list is in the `repositories.json.unreadable-...` copy it names.

### A Repository Says "- 3 to pull"

The working tree has changes AND the remote has commits you don't. Commit & Push will refuse it rather than commit and then fail at the push — **Pull Selected** first, then commit.

### Push Fails — "Rejected" or "Non-Fast-Forward"

The remote has commits you don't have locally. Either:
- **Pull Selected** first to merge the remote changes, then push again
- **Force Push** to overwrite the remote (if your local code is the source of truth)

### Repository Shows Error (Red)

- Check the folder path still exists — a folder that has been renamed, moved or deleted stays in the list and shows Error on every refresh. Remove Selected clears it (the list entry only; no files are touched)
- Verify the folder is actually a Git repository — one that was never `git init`'d looks identical to a broken one from the list
- Check Git is installed and on your PATH

### Version Column Is Empty

The `.dproj` file either doesn't exist or doesn't contain a `FileVersion` entry. Set the version in Delphi IDE via **Project > Options > Version Info**.

### Credentials Not Working

Generate a new token and update it via **GitHub > Settings**.

### Delete Selected Could Not Delete the Remote

Your GitHub token almost certainly lacks the **`delete_repo`** scope. It is not part of `repo`, and nothing else in this application needs it, so a token that has been working fine for everything else is still refused. Add the scope at github.com/settings/tokens, re-enter the token under **GitHub > Settings**, and try again. Nothing was deleted — the local folder and the list entry are left untouched when the remote deletion fails.

### Delete Selected Could Not Delete the Local Folder

Something has a file in it open — an editor, a Git client, an indexer, or a program you built from that project and are still running. Close it and try again. The list entry is kept so you can retry.

If you deleted the wrong repository's folder, it is in the **Recycle Bin**. Restore it from there and add it back with **File > Add Repository**.

---

*GitBatchCommit Users Guide - Version 1.9.0*
*Last Updated: 10 November 2026*
