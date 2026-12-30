# Note Snapshots

Another per-note version-control plugin for Obsidian.

Built around one idea: **keep a meaningful snapshot history**.

> **Important notes:**
>
> - Tested against a sandbox vault on both desktop and mobile, but can't cover every scenario.
> - The plugin has known [limitations](#limitations), worth a look for the cases
>   it can't fully handle.
> - No feature changes are planned — this was written to solve my own problems. Bugs and Obsidian-version breaks will be fixed.

## Features

- **Full control.** Snapshots are created and deleted only when you choose. There is no
  background autosave or cleanup.
- **A short history.** Restoring never forces a new snapshot, so the history stays easy to
  read however often you switch. If you have unsaved work, you decide what happens to it.
- **Attachments included.** A restore can bring back the whole note, even an attachment
  that has since gone missing or been changed in place.
- **Locking.** A locked snapshot can't be deleted until you unlock it.
- **Diffs.** Compare a snapshot with the current note or with the previous snapshot.
- **Plain files in the vault.** Snapshots sync with whatever already syncs the vault. You
  can search them and recover them by hand.

![Snapshot history sidebar in light and dark mode](combined_preview.png)

## Installation

Requires Obsidian 1.5.0 or newer, on desktop or mobile.

### From within Obsidian

In **Settings → Community plugins → Browse**, search for **Note Snapshots**, then
**Install** and **Enable**.

### Manual

1. Build the plugin (see [Development](#development) for the required tools):

   ```bash
   pnpm install
   pnpm build
   ```

2. Copy the contents of `dist/` to `<vault>/.obsidian/plugins/note-snapshots/`.
3. Enable **Note Snapshots** under **Settings → Community plugins**.

## Usage

Open the sidebar with the history icon in the ribbon (_Snapshot history_). The top shows
whether the note matches a snapshot, has unsaved work, or isn't tracked yet. The note's
snapshots are listed below:

- **Click** a snapshot to compare it with the current note.
- **Double-click** a snapshot to restore it.
- **Open its `⋮` menu** for everything else. The `⋮` menu at the top is for the whole note.

You can also use the command palette:

| Command                                   | Description                                                                                    |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Save a named snapshot of the current note | Asks for a name and a message, then saves a snapshot                                           |
| Save a snapshot of the current note       | Saves a snapshot right away                                                                    |
| Open snapshot history                     | Opens the sidebar                                                                              |
| Clean up history of deleted notes         | Permanently removes old histories of deleted notes. You set the age in [Settings](#settings). |

## Settings

| Setting                            | Default                                            | Notes                                                                                                                                             |
| ---------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Snapshot store folder              | `.note-snapshots`                                  | Relative to the vault. Changing it doesn't move existing history.                                                                                 |
| Keep history of deleted notes      | 30 days                                            | How old a deleted note's history must be before a cleanup can remove it. `0` keeps it indefinitely.                                               |
| Suggested name for new snapshots   | `"No suggestion"`                                  | Prefills the name prompt with the date, the date and time, or a custom template.                                                                  |
| Large attachment threshold (MB)    | 25                                                 | Attachments this size or larger are checked for changes by size alone. Lower it to catch more edits, at the cost of speed. `0` always checks content. |
| Confirm before restoring           | `"Only when a restore will overwrite unsaved work"` | The other choices are `"Always"` and `"Never"`. See [How a snapshot is restored](#how-a-snapshot-is-restored).                                    |
| Confirm before deleting a snapshot | on                                                 |                                                                                                                                                   |

## How it works

### Storage

Everything lives in the snapshot store folder:

```
.note-snapshots/
  central.json               # index of notes: id → path
  <noteId>/
    manifest.json            # this note's snapshot pointer and snapshot details
    <snapshotId>.md          # snapshot content, uncompressed
    attachments/<hash>.bin   # embedded attachments, one copy per distinct content
```

- **Note id.** The first snapshot adds an `ns-id` key to the note's frontmatter. The plugin
  finds the history by this id, so you can rename or move the note freely.
- **Recorded path.** `central.json` also stores each note's path. The plugin uses it to find
  the history of a deleted note, so that it can be cleaned up.
- **Snapshot pointer.** This marks which snapshot the note currently matches, if any.
- **`V1`, `V2`, … labels.** These number the snapshots from oldest to newest. They are for
  display only.

### How unsaved work is detected

A note has unsaved work when its text or any embedded attachment isn't in a stored
snapshot.

- **Attachments count.** An attachment modified in place is unsaved work, even if the text
  hasn't changed.
- **Paths don't count.** Renaming or moving the note isn't unsaved work.

This check only flags unsaved work. You can save a snapshot at any time.

### How a snapshot is restored

Restoring brings back the snapshot's text and attachments. The note keeps its current name
and folder, and the snapshot pointer moves to the restored snapshot.

What happens to an attachment depends on its state in the vault:

- **Missing:** it is recreated from the snapshot.
- **Unchanged:** it is left alone.
- **Changed in place:** the plugin asks before replacing it.

The plugin also asks when the note has unsaved work. You then get one of these prompts:

| Current note                                       | Default choice                                                                            | Other choice                                                  |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| ⚠️ Has unsaved work                                | `"Snapshot & restore"` saves the note and its attachments as a new snapshot, then restores | `"Restore only"` discards the unsaved work and restores       |
| ✅ Fully saved, but an attachment would be replaced | `"Restore & replace attachments"` restores everything                                     | `"Restore text only"` leaves the changed attachments as they are |

To skip these prompts, set `"Confirm before restoring"` to `"Never"`. Missing attachments are
still recreated, but changed ones are left alone for safety.

### When attachment recovery falls short

Attachment recovery is **best-effort**. Two questions cover the cases it can miss.

**Q1. Did you move the note to another folder since the snapshot?**

If not, every attachment comes back exactly where it was.

If you did, where a missing attachment is recreated depends on where it was:

- **In the note's folder or below it:** it goes to the same place under the note's new
  folder.
- **Anywhere else:** it goes back to its original path.

Restoring never rewrites links, so whether a link still works depends on its style:

- ✅ **Wikilink**, such as `![[image.png]]`: always works, because Obsidian finds the file
  by name.
- ✅ **Relative link to a file beside or below the note**, such as `![](image.png)` or
  `![](attachments/image.png)`: works, because the attachment moves with the note.
- ✅ **Absolute link to a fixed folder**, such as `![](/assets/image.png)`: works, because
  the attachment goes back to that folder.
- ❌ **Anything else**, such as `![](../assets/image.png)`, which points outside the note's
  folder: may break. Move the attachment or fix the link.

An absolute link also breaks if the note was in the vault root when the snapshot was saved.
Every folder is below the root, so the attachment moves with the note.

**Q2. Did you modify the attachment in place (same name, different content)?**

This is almost always fine. The plugin notices the change and asks before replacing the
attachment.

It's only a concern when a large attachment is exactly the same size after the edit. The
plugin then assumes it is unchanged and leaves the edited version in place. "Large" is set by
`"Large attachment threshold (MB)"` in [Settings](#settings).

## Limitations

- **A note loses its history if its `ns-id` key is removed.** A "clear frontmatter" command,
  a format conversion, or a manual edit can do this. There is no error, and the next snapshot
  starts a new history.
- **Replacing a shared attachment affects every note that embeds it.** A restore only
  considers the note being restored. Keep each attachment to a single note if you can.
- **Attachment recovery is best-effort.** Moving a note, or editing a large attachment
  without changing its size, can leave an attachment missing or out of date. See
  [When attachment recovery falls short](#when-attachment-recovery-falls-short).
- **On mobile, a restored picture can keep showing the old version.** The file itself is
  correct. To see it, fully close and reopen the app. Obsidian mobile caches images by URL,
  and the URL stays the same when the file changes. The plugin can't fix this
  [Obsidian mobile limitation](https://forum.obsidian.md/t/cache-not-updated-after-image-modification/83112).

## Out of scope

- **Linked and embedded notes.** A snapshot covers one note and its embedded attachments.
  Links to other notes (`[[Other note]]`) and embeds of them (`![[Other note]]`) are saved
  as plain text. The notes they point to are never touched.
- **Whole-vault history.** For commit-style history across many files, use
  [obsidian-git](https://github.com/Vinzent03/obsidian-git), either instead of this plugin or
  alongside it.
- **Folder snapshots.** Each note has its own history, so a folder snapshot could only be a
  batch of separate note snapshots:
  - One click would add a snapshot to every note, with no matching bulk undo.
  - A shared label would lose its meaning as notes are added and restored separately.
  - Restoring the folder has no clear answer for notes created since.

## Development

Requires Node ≥ 20.19.6 and pnpm 10.25.0. The dev container provides both.

```bash
pnpm install
pnpm dev         # rebuild on change
pnpm build       # type-check, then build the production bundle
pnpm typecheck   # type-check src and test
pnpm test        # test the core logic against an in-memory vault
```

`pnpm test` runs without launching Obsidian. It checks that restoring doesn't grow the
history, that copied and moved notes are told apart, and that attachments are recovered.

### Build output

The build goes to the first of these that applies:

1. `OBSIDIAN_PLUGIN_DIR`, if set.
2. `<OBSIDIAN_VAULT>/.obsidian/plugins/note-snapshots/`, if `OBSIDIAN_VAULT` is set. Use
   this with `pnpm dev` to rebuild straight into a vault.
3. `dist/`, where Obsidian's community-plugin build verification expects it.

In the dev container, set these variables in
[.devcontainer/devcontainer.json](.devcontainer/devcontainer.json).

### Claude Code extension

In VS Code, the dev container also installs the Claude Code extension. This is the
maintainer's personal preference, and the project doesn't need it. To leave it out, remove
`anthropic.claude-code` from
[.devcontainer/devcontainer.json](.devcontainer/devcontainer.json) before building the
container.

### Design

The codebase started largely vibe-coded with Claude.
[docs/implementation-plan.md](docs/implementation-plan.md) records the design rationale and
where the initial output was simplified and hardened during review.

## License

[MIT](LICENSE)
