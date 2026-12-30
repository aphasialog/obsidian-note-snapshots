# A lean per-file snapshot plugin for Obsidian

Existing per-file version-control plugins for Obsidian didn't fit my use case: a short,
clean history, with attachments backed up. This design is built around those two ideas:

- **History never balloons.** Restoring writes the stored content back and moves a pointer.
  Switching between V1 and V2 fifty times leaves two snapshots, not fifty-two. See
  [Core design](#core-design).
- **The note is the unit.** A snapshot captures the note and the attachments it embeds. A
  restore brings back the whole note, even if an image was deleted or edited since. See
  [Attachments](#attachments).

Some code comments and tests cite older section numbers. `§2b` is now
[Attachments](#attachments), and `§4` is now
[Renaming, moving, and copying](#renaming-moving-and-copying).

## Progress

| Phase | Delivers | Done when | Status |
| --- | --- | --- | --- |
| 0. Scaffold | `manifest.json`, `tsconfig`, esbuild config, dev copy into a test vault | An empty plugin loads and unloads cleanly in Obsidian | Done |
| 1. Storage | Paths, manifests, hashing, note identity, per-note queue | A snapshot and its read-back are verified by hand on a scratch note | Done |
| 2. Commands and sidebar | Save, list, restore, delete, rename | Switching between V1 and V2 fifty times leaves exactly two snapshots | Done |
| 3. Diff | Diff views | The diff of a 5,000-line note renders without blocking the UI | Done |
| 4. Hygiene | Lock and unlock, cleanup for deleted notes, rename and copy handling, attachment capture | A deleted note's history is marked for cleanup. A duplicated note gets its own history. A restore brings back a deleted image | Done |

Phase 4 originally removed a note's history as soon as the note was deleted. See
[Deleted notes](#deleted-notes) for why that changed.

## Goals and scope

- **Small and focused.** About 2,000 lines across about 15 files, with one runtime
  dependency (`diff`).
- **Plain TypeScript on Obsidian's own building blocks** (`ItemView`, `Modal`, `Menu`). There
  is no state-management framework, local database, or worker pool.

### Supported

- A snapshot history for each file.
- Manual snapshots, each with an optional name and a free-text note (`message`). Both can be
  edited together afterwards.
- A sidebar list with the current snapshot marked.
- Restoring a snapshot, including its embedded attachments.
- Diffs between a snapshot and the current note, or between two snapshots.
- Deleting one snapshot, or every unlocked snapshot at once.
- Locking a snapshot against deletion.

### Not supported

- Folder snapshots and folder restore. See
  [Why folder operations are not supported](#why-folder-operations-are-not-supported).
- Branching within a file, and a branch manager.
- Keystroke-level edit history.
- Writing statistics and a heat map.
- Timeline search.
- An export or bundling manager.
- Compression and worker pools.
- Redux Toolkit, RTK Query, React, Radix, and Framer Motion.
- A Dexie or IndexedDB mirror.

## Core design

Restoring works like a Git checkout. It replaces the note's content and moves a pointer to the
restored snapshot. The history itself doesn't grow.

### Why restoring doesn't create a snapshot

If every restore also wrote a snapshot, the history would grow each time the user switched.
In this example, V1 holds content A, V2 holds content B, and the note is at B:

| Action | If restoring writes a snapshot | This design |
| --- | --- | --- |
| Restore V1 | Adds V3 (B) | Points to V1 |
| Restore V2 | Adds V4 (A) | Points to V2 |
| Restore V1 | Adds V5 (B) | Points to V1 |
| 100 more restores | 100 more snapshots | Still 2 snapshots |

Skipping the write when the content matches the latest snapshot doesn't fix this. When the
user alternates between two snapshots, the content matches an older one instead.

### Rules

Code comments and tests use these labels. There is no R2.

- **R1: Restoring doesn't create a snapshot.** It writes the stored content and moves the
  pointer. The one exception is R4.
- **R3: The note's manifest records which snapshot the note matches.** This pointer is
  `activeSnapshotId`. How the plugin decides whether the note still matches is covered in
  [Detecting unsaved work](#detecting-unsaved-work).
- **R4: The only automatic snapshot protects unsaved work.** If the note's text and
  attachments match no snapshot, a restore backs them up first. The user can opt out, as
  described in [What the user is asked](#what-the-user-is-asked).

The backup is named `Unsaved work before restore`. The same state is never backed up twice,
because after the first backup it matches a snapshot.

### History is a flat list

A new snapshot always goes to the top of the list, even if the user restored V1 and edited
from there. There is no branching UI.

Each snapshot still records its `parent`, the snapshot the note pointed to at the time. This
makes it possible to work out the branches later.

### Order and numbering

- **`V1`, `V2`, … are for display only.** A snapshot stores no number. The sidebar sorts by
  time and numbers the list on every render. Deleting V2 of three snapshots leaves V1 and V2,
  where the new V2 has the old V3's content.
- **Timestamps are in UTC.** Changing the time zone doesn't reorder anything, and sorting the
  stored strings gives chronological order.
- **A clock that moves backwards can't reorder the history.** An NTP correction or a manual
  change can set the clock back. Each new timestamp is therefore at least 1 ms later than the
  latest existing one. The displayed time is off by no more than the clock change.

## Storage

Snapshots are plain files in the vault. They can be synced, searched, and recovered by hand.

```
.note-snapshots/
  central.json               # one entry per note: latestPath, updatedAt, orphanedAt?
  <noteId>/
    manifest.json            # activeSnapshotId and the metadata of every snapshot
    <snapshotId>.md          # raw content, uncompressed
    attachments/<hash>.bin   # embedded attachments, stored once per note for each content
```

`central.json` tracks renames and finds the histories of deleted notes.

### Snapshot metadata

`SnapshotMetadata` in `src/types.ts` has the full definition. The fields are:

| Field | Meaning |
| --- | --- |
| `ts` | When the snapshot was taken, in UTC. Adjusted as described in [Order and numbering](#order-and-numbering). |
| `hash` | Hash of the text. It only narrows a lookup. A match is always confirmed against the stored text. |
| `size` | Size of the text in bytes. |
| `name`, `message` | Optional name and free-text note. |
| `parent` | The snapshot the note pointed to when this one was taken. |
| `path` | The note's full vault path when the snapshot was taken. Used only for display and for [placing attachments](#where-a-missing-attachment-goes). |
| `locked` | Protects the snapshot from deletion. |
| `attachments` | The embedded attachments, each with its `hash`, `size`, and full vault `path` when the snapshot was taken. |

Older snapshots may lack the note's `path` or an attachment's `size`, because those fields were
added later.

### Properties of the store

- **Snapshots are readable without the plugin.** They are uncompressed Markdown and don't use
  IndexedDB. A corrupted manifest loses the index, but not the content.
- **Work on a note runs one task at a time.** `TaskQueue` keeps a small promise chain for each
  note, in place of the `p-queue` library. This is required, because vault events can fire
  while another operation is still running.

## Restoring

### What a restore changes

A restore writes the note's content, recreates missing attachments, and moves the pointer. It
overwrites a changed attachment only when the user agrees.

**A restore never renames or moves the note.** The user may have renamed it on purpose. Moving
it back isn't needed for embeds either, because missing attachments are recreated relative to
the note's current folder.

The note's path doesn't affect the checks before a restore:

- The same content matches the same snapshot wherever the note is.
- Restoring a snapshot taken under another name or folder needs no extra confirmation.

Deliberately not done: the history shows the recorded path, but offers no way to put the old
name back.

### What the user is asked

The prompt depends on what the restore would overwrite. A changed attachment is one of two
kinds:

- **Captured:** some snapshot of this note holds its current content.
- **At risk:** no snapshot does, so overwriting it would destroy the only copy.

| What would be overwritten | Default choice | Other choice |
| --- | --- | --- |
| An attachment, with something at risk or unsaved | `"Snapshot & restore"` backs up the text and every current embed, then overwrites | `"Restore only"` overwrites without a backup, so unsaved text is lost |
| An attachment, with everything captured | `"Restore & replace attachments"` overwrites without a backup | `"Restore text only"` leaves changed attachments alone |
| Only unsaved text | `"Snapshot & restore"` backs up first | `"Restore only"` drops the unsaved text |

When `"Confirm before restoring"` is `"Never"`, there is no prompt. The restore still backs up
unsaved work, and it leaves changed attachments alone.

In the code, `computeRestorePlan` inspects the vault without changing anything. `decideRestore`
in `src/main.ts` then picks the prompt.

**`"Snapshot & restore"` can still lose an attachment.** The backup holds only what the note
embeds now. Suppose the user removes an image from the note, then edits the image file.
Restoring an older snapshot that embeds the image overwrites it, and the edit is gone for good.

**The at-risk prompt doesn't repeat.** The first `"Snapshot & restore"` stores the edited
attachment in a snapshot. It then counts as captured in later restores between those snapshots.

### How the choice is carried out

- **Backup.** `restoreSnapshot` backs up unsaved work unless the caller passes
  `dropUnsavedWork`. `backupAndRestoreSnapshot` always takes one backup first, then overwrites
  changed attachments.
- **Overwriting.** `restoreAttachments` always recreates missing attachments. For changed ones
  it has two modes. `skip`, the default, leaves them alone. `replace` overwrites all of them,
  even those at risk.
- **Reporting.** After overwriting, the restore checks whether each old copy is still in a
  snapshot. This check only affects the notice shown to the user. The notice says which
  attachments were replaced, but not where their old content is stored.

## Attachments

A snapshot stores the files its note embeds. If an image is later deleted, often by an
unrelated "find orphaned files" cleanup, restoring the note brings the image back.

### Capturing

- **Embedded files are captured.** `captureAttachments` finds `![[wikilink]]` and `![](path)`
  embeds, and uses Obsidian's own link resolution to find the files. If that isn't available,
  as in the tests, it looks from the vault root and then the note's folder.
- **Embedded notes are skipped.** An embedded `.md` file has its own history.
- **Identical content is stored once per note.** Blobs are named by content hash. An image
  that stays the same across forty snapshots is written once.
- **Unused blobs are removed.** After any snapshot is deleted, `gcAttachments` removes the
  blobs that no remaining snapshot uses.

### Comparing with the vault

Before a restore, each attachment in the target snapshot is compared with the vault:

| Result | Condition | What a restore does |
| --- | --- | --- |
| `missing` | Nothing is at the expected path | Recreates it |
| `unchanged` | Same size and same hash | Leaves it |
| `changed` | Different size, or same size and a different hash | Asks, as described in [What the user is asked](#what-the-user-is-asked) |
| `assumedUnchanged` | Same size, and too large to hash | Leaves it |

A large attachment whose size hasn't changed is assumed to be unchanged, because hashing it on
every restore would be slow. The restore therefore misses an edit that keeps the exact same
size.

"Large" means at or above `largeAttachmentThresholdMB`, 25 MB by default. Setting it to 0 turns
the shortcut off, so every same-size attachment is hashed.

### Where a missing attachment goes

A missing attachment is recreated relative to where the note is now. This is what allows a
restore to leave the note's location alone. `relocateAttachmentPath` applies these rules:

- **The note hasn't moved:** the attachment returns to its recorded path.
- **The note moved, and the attachment was in the note's folder or below it:** it goes to the
  same place under the note's new folder. This covers `image.png` beside the note and
  `attachments/image.png` below it.
- **The note moved, and the attachment was elsewhere:** it returns to its recorded path. An
  attachment in the vault root or a fixed folder shouldn't follow the note.

Whether the embed works afterwards depends on the link:

| Link | Works when |
| --- | --- |
| `![[wikilink]]` | Always, as long as the file name is unique |
| Relative `![](path)` | The attachment was in the note's folder or below it |
| Absolute `![](/assets/img.png)`, a non-standard form | The attachment was outside the note's folder |

So two kinds of link can break after a move: a relative link that points outside the note's
folder, and an absolute link to a file inside it. The README explains this to users under "When
attachment recovery falls short".

**A copy left at the old path is ignored.** An attachment counts as missing if it isn't at the
new location, even when the old copy still exists. Recreating it can leave two files with the
same name, but the user can delete the extra one. Not recreating it would silently break a
relative embed, and the user would have to search the store by hand.

**A partial backup doesn't stop a restore.** Missing parent folders are created. An attachment
whose blob is missing from the store is skipped.

### Known gap: attachments have no identity

The plugin recognizes an attachment by its note and its content hash, not by its name.
`hasSnapshotWithAttachment` checks whether any snapshot of the note holds the same content,
under any name.

As a result, the unsaved-work flag can be wrong in ordinary use. Suppose a note embeds
`idea.png`, `flow.png`, and `result.png`, and the images are renamed and swapped a few times
between snapshots. The plugin may then treat unsaved work as already captured.

No data is lost, because the matching content really is in a snapshot. The user can also save a
snapshot at any time. A fix would have to track each attachment separately from its path and
content, which is too much complexity for a flag.

### Deliberately not done

- Attachments that are linked but not embedded are not captured.
- A restore never deletes a file, even one the target snapshot doesn't embed.
- Attachments are matched between snapshots by exact path, so a renamed attachment looks like
  one removed and one added.

## Detecting unsaved work

There are two checks. A fast one updates the display, and an accurate one protects data.

| Check | Compares | Used for |
| --- | --- | --- |
| `getProxyWorkingState` | Text only | The sidebar's status badge and the save prompt's note about duplicates |
| `getWorkingState` | Text and attachments | Deciding whether a restore backs up the note first |

### Why text alone isn't enough

- **An attachment can change while the text stays the same.** The text still matches a
  snapshot, but the note as a whole doesn't.
- **Several snapshots can have identical text.** This happens when only an attachment changed
  between saves. The text alone doesn't show which of them the note matches.

### How the accurate check works

1. Find every snapshot with the same text as the note.
2. Compare their attachments with the note's. Start with the checked-out snapshot, then go from
   newest to oldest.
3. If one matches, the note is clean. Otherwise, it has unsaved work.

Attachments are compared by position, not by name. This is safe because the text is already
known to be identical, so both sides list the same embeds in the same order.

### The two checks can disagree

After an attachment is changed in place, the badge can say the note is clean while a restore
treats it as unsaved and offers a backup. This is by design, because the badge is only a hint.

Deliberately not done: the fast check doesn't look at attachments. It runs on every edit while
the history view is open. Hashing every attachment each time would be expensive, and nothing
that protects data depends on the result.

## Renaming, moving, and copying

A note is identified by its `ns-id`, a random id in its frontmatter, and never by its path. Its
folder in the store is named after that id. The id is written with the first snapshot, so notes
without snapshots are left untouched.

`central.json` also caches each note's path as `latestPath`. It is used for display and for
finding deleted notes, and it is allowed to go stale. A rename only has to update this cache.

| Event | What happens | Cost |
| --- | --- | --- |
| Rename or move inside Obsidian | The `rename` event updates `latestPath` | One small JSON write |
| Rename outside Obsidian (git, Dropbox, `mv`) | No event fires. The id is still in the file, so the history is found when the note is next opened, and `latestPath` is corrected then | None until the next open |
| Folder rename | In some cases, notes inside get no event of their own. Only `latestPath` goes stale | Corrected at the next open |
| Copying a note | Two files have the same id, so the copy gets a new one | A new id for the copy |
| Changing the extension (`.md` to `.txt`) | The file is treated as untracked, but its id stays in place | Untracked until renamed back to `.md` |
| Annotating a snapshot | Only `name` and `message` in `manifest.json` change | One metadata write |

### Telling a move from a copy

When a note's id is recorded under a different path, the note was either moved or copied. The
plugin checks whether the recorded path still exists:

- **It is gone: the note was moved.** `latestPath` is updated, and the history follows the note.
- **It still exists: the note was copied.** The file at the new path gets a new id and an empty
  history. The original keeps everything.

The result is deterministic. It doesn't depend on modification times, so the plugin never has
to guess which file is newer.

### Why identity doesn't use the path

- **A rename can't split a note's queue.** The queue is keyed by note id, so operations before
  and after a rename still run in order. No "rename in progress" guard is needed.
- **Missing a rename event does no lasting harm.** The path is stale until the note is next
  opened. If histories were keyed by path, a missed event would lose the history.

## Deleted notes

Deleting a note marks its history as orphaned but doesn't remove it. The user can undo a delete
in Obsidian, but couldn't get back a history that was destroyed with the note.

Removal is never automatic. The user runs **Clean up history of deleted notes** or uses the
button in settings. This permanently deletes orphaned histories older than a configurable
window, 30 days by default. Setting it to 0 keeps them all.

An earlier build ran this cleanup on every startup. That was dropped so the plugin never
deletes stored history without an explicit action.

## Why folder operations are not supported

The plugin stores nothing at the folder level. A folder snapshot could only be a batch of
separate per-file snapshots, and that costs more than it gives back:

- **A mistake is expensive to undo.** One click would add a snapshot to dozens or hundreds of
  histories. The user would have to open every file and delete its snapshot by hand. Snapshots
  of single files can't cause a mistake of that size.
- **A shared label would be misleading.** "V3 of the folder" sounds meaningful, but each file
  has its own numbers, locks, deletions, and restores. Files are also added, removed, renamed,
  and restored separately. Keeping one label coherent would take a lot of state and UI for what
  is really "snapshot these files at once".
- **Restoring has no good default.** Files created since the snapshot would either be deleted,
  which destroys data the plugin never tracked, or kept, which isn't the folder as it was.

The alternative is to snapshot the files that matter, each with its own history. Every undo
then stays local to one file.

## Decisions

| Question | Options | Decision and reason |
| --- | --- | --- |
| **How is a note identified?** | An id in frontmatter, or a manifest keyed by path | **Frontmatter id**, written with the first snapshot. Path keys silently orphan the history when a note is renamed outside Obsidian. |
| **Are snapshots taken automatically?** | Never, after saving with a delay, or at an interval | **Never**, apart from the backup in R4. Intentional snapshots are the feature, so the user decides when work is worth keeping. |
| **Is the history limited?** | Unlimited, or a cap per note | **Unlimited.** The plugin doesn't choose which of the user's snapshots to discard. The user can lock a snapshot, delete one, or delete all unlocked ones. |
| **What if a save duplicates a snapshot?** | Do nothing, or always create one | **Always create one.** The user explicitly asked for it. The dialog can mention that the content matches an existing snapshot, but it never blocks or redirects the save. |
| **Where are snapshots stored?** | `.note-snapshots`, or a visible `note-snapshots` | **`.note-snapshots`**, which is hidden from the file explorer and search. The cost is the sync problem under [Risks](#risks). |
| **What history does a copied note get?** | Empty, a clone, or shared with the original | **Empty.** Cloning duplicates every snapshot on disk for a note the user may not care about. Sharing lets two separate files write to one history. An empty start loses nothing, because the original keeps everything. |

## Risks

### Third-party sync may skip the store

Obsidian Sync handles `.note-snapshots`, but some Git and Drive setups skip folders that start
with a dot. The history would then silently not be copied. The folder is therefore a setting,
and the behavior should be documented.

### SHA-256 may be unavailable on mobile

`crypto.subtle` needs a secure context, which not every mobile webview may provide. Mobile also
has no Node `crypto` to use instead. The functions in `src/util/hash.ts` then fall back to a
fast, non-cryptographic hash.

This is safe because a hash match is never trusted on its own. Every match is confirmed against
the stored content before it is used. `algorithmsDiffer` also prevents hashes from the two
algorithms from being compared with each other.

### Writing the note id can fail

Malformed YAML in a note's frontmatter makes writing `ns-id` fail. There is no special handling
for this. The error reaches the command's general handler, which shows a "Could not save a
snapshot" notice. This is untested.

### A restore plan can go stale

The plugin scans the vault once, before asking the user, and stores the result in a
`RestorePlan`. The restore then acts on that plan without scanning again. If an attachment
changes in between, the plan is out of date.

The only realistic cause is another device syncing changes while the confirmation dialog is
open. On one device, nothing else can change the vault at that moment. The plugin doesn't defend
against this and leaves it to the user.

Scanning again wouldn't help, for two reasons:

- **It wouldn't make the restore safe.** There is always a gap between a read and the write that
  follows it.
- **It could go against the user's choice.** A newer scan can find something the user never saw
  or agreed to.

Two related details:

- **`replace` doesn't check again whether an attachment is at risk.** It trusts that the caller
  has already shown the user the at-risk list, `attachmentsToOverwriteAndUncaptured`.
  `dropUnsavedWork` is trusted in the same way.
- **Whether an old copy is recoverable is checked during the restore.** The
  answer isn't taken from the plan. The check is cheap, because the manifest is already in
  memory, and it affects only the notice.
