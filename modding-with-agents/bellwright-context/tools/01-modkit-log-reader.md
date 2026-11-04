# 01 Modkit log reader

## Goal

One command that prints what the open Modkit did since the last check: crashes, Python errors
with their tracebacks, compiler errors and warnings, which Blueprints compiled, which packages
were saved, and the mod's own log lines. The agent runs it after the person reports a batch of
Modkit steps as done, so the person never has to read the Output Log.

## Needs

Standard library only.

## Method

1. **Find the editor's log.** Look at `%LOCALAPPDATA%\Bellwright\Saved\Logs\Bellwright.log`
   and `Bellwright_2.log`. Game and Modkit share this folder; the one started first writes
   `Bellwright.log`, the second `Bellwright_2.log`. The editor's log contains
   `UnrealEditor.target` in its first ~200 kB; the game's names
   `BellwrightGame-Win64-Shipping.exe`. If both qualify, take the newer one.
2. **Remember where you stopped.** Store path, the log's first line (identifies the Modkit
   session) and the byte offset in a small state file (for example in `%TEMP%`). Next run:
   same path and same first line and offset <= size: read from the offset; otherwise from 0.
   Offer `--all` (whole session), `--mark` (only move the mark) and `--file <log>` (any log,
   e.g. a copy after a crash).
3. **Classify lines** (strip the `[timestamp][frame]` prefix for output, cut long lines):
   - crash: `Unhandled Exception|EXCEPTION_ACCESS_VIOLATION|Fatal error|=== Critical error ===|Assertion failed`
   - Python error: `LogPython: Error: (.*)`, plus the following lines without a timestamp
     prefix (the traceback)
   - Python warning: `LogPython: Warning: (.*)`
   - compiler: `\[Compiler\] (.*)`; kind from `: Error:` / `: Warning:`, asset from
     `([^\\/]+)\.uasset`
   - compiled: `LogBlueprint: Compiling Blueprint '([^']+)'`
   - saved: `LogFileHelpers: Saving Package: (\S+)`
   - own lines: the mod's prefixes (`--grep` adds more), plus `LogBlueprintUserMessages`
     (PrintString output)
4. **Print grouped and deduplicated** (`(x5)` for repeats); for own lines the last ~80 only.
   Print "nothing new" when nothing matched.

## Pitfalls

- Skip known start-up noise of the Modkit itself (for example "have the same name") and
  automation-test lines, or the summary drowns.
- Read the log as bytes and decode with `errors="replace"`: it is UTF-8 with a BOM and may
  contain broken characters.
- A clean log is no proof that a graph is wired right: many paste failures are silent
  (`LEARNINGS.md` section 3).
- Headless Modkit runs (cook, `-run=pythonscript`) log to `<Modkit>\Game\Saved\Logs\`, not
  here.

## Done when

- With the Modkit open, a deliberate Python error in a test script shows up with its
  traceback, and a second run right after prints "nothing new".
- After the person compiles and saves a Blueprint, its name appears under compiled and saved.
- With the game started first and the Modkit second, the tool still picks the Modkit's log.
