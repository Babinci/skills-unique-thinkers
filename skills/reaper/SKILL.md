---
name: reaper
description: >
  Work safely with REAPER (the Cockos DAW) from an agent: read and edit .rpp
  project files, write and test ReaScripts, package them for ReaPack, and render
  from the command line. Use when the user mentions REAPER, an .rpp file,
  ReaScript, ReaPack, "render the project", takes, items or tracks in REAPER, or
  wants a script for their DAW. Refuses to touch a project that REAPER has open.
---

# REAPER

REAPER projects are plain text and REAPER is scriptable, so an agent can do real
work in it. It can also destroy a session in one careless save. This skill is the
order of operations that keeps the user's work safe.

## Rules that come first

1. **Never edit a project REAPER has open.** REAPER does not reload a changed
   .rpp, and its next save overwrites your edit. Ask the user to close the
   project, or write your change to a **copy** (`song (edited).rpp`) and let
   them open that.
2. **Never write `reaper.ini` or other resource-folder files while REAPER is
   running.** REAPER writes its config on exit and your change is lost or merged
   badly. Queue the edit for after it quits.
3. **Back up before any write.** Copy the .rpp next to itself with a timestamp.
   REAPER's own `.rpp-bak` is one save deep; it is not a backup strategy.
4. **Never move, rename or delete media.** Items point at audio by path. Add new
   files beside the old ones instead.
5. **Ask before anything that plays audio or renders over an existing file.**

## The .rpp format in five lines

- Nested chunks in angle brackets: `<REAPER_PROJECT … <TRACK … <ITEM … <SOURCE WAVE … > > > >`.
- One property per line: `NAME "Lead vox"`, `POSITION 12.5` (seconds), `LENGTH 3.2`, `SOFFS 0.4` (offset into the source).
- An item with several takes lists them in order, separated by `TAKE` lines; `TAKE SEL` marks the active one.
- Media paths are in `FILE "…"` inside `<SOURCE …>`, relative to the project folder when possible.
- GUIDs (`GUID {…}`, `IGUID`) must stay unique: a copied item needs new ones.

Parse it as a tree (track the `<` / `>` depth), not with regexes over the whole
file. Write it back with the same line endings and indentation. Then open the
result in REAPER, or at least re-parse it, before calling it done.

## ReaScript

- Languages: Lua (the safe default), EEL2, Python (needs a configured interpreter).
- Wrap every change in one undo point, and refresh once at the end:
  ```lua
  reaper.Undo_BeginBlock()
  reaper.PreventUIRefresh(1)
  for i = 0, reaper.CountSelectedMediaItems(0) - 1 do
    local item = reaper.GetSelectedMediaItem(0, i)
    local take = reaper.GetActiveTake(item)
    -- …
  end
  reaper.PreventUIRefresh(-1)
  reaper.UpdateArrange()
  reaper.Undo_EndBlock("My script: what it did", -1)
  ```
- Check every handle for `nil` (an empty track, a MIDI take, no selection).
- Long jobs: run external tools with `reaper.ExecProcess` or a background
  process, and poll with `reaper.defer`. Never block the UI thread.
- Look up any API call you are not sure of in REAPER's own reference
  (Help → ReaScript documentation) rather than guessing a signature.

## Test scripts outside REAPER

Keep logic in plain Lua functions that take data, not `reaper.*` handles. Then
test them with a small stub of the API you use, run by any Lua 5.4. A suite
that runs in CI is worth more than a manual click-through, which nobody repeats.

## Ship with ReaPack

- One script per file, with a ReaPack header (`@description`, `@version`,
  `@author`, `@about`, `@changelog`).
- Generate `index.xml` with `reapack-index` (in CI, on every push to main), and
  tell users to import `https://github.com/<user>/<repo>/raw/main/index.xml`.
- Bump `@version` for every change users should receive.

## Render from the command line

`reaper -renderproject song.rpp` renders with the project's saved render
settings (output path, format and bounds), then exits. Set those in the project
first, render to a new file name, and check the result's length and peak level
before reporting success.

## Report back

Say which file you changed (or which copy you wrote), what the backup is called,
how you checked the result, and what the user must do in REAPER: open the copy,
run the action, or approve the render.
