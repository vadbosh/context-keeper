# Changelog

## 0.5.2 — 2026-11-26

### Fixed

- **The installer warns when automatic compaction is off.** With
  `"autoCompactEnabled": false` in `~/.claude/settings.json`, Claude Code
  never starts a compaction, so the PreCompact hook has nothing to block and
  the user gets no line at the threshold — the block stops silently.
  Measured on this machine: the key appeared between 2026-11-10 and
  2026-11-15, and a session grew to 831k tokens with no line. `./install.sh`
  now reports the key and leaves it as the user set it. The READMEs say the
  same.

## 0.5.1 — 2026-10-09

### Security

- **Snapshot and resume no longer run a repository's own code.** Both run
  `git status` in every repository the session wrote into, and `git status`
  starts the program named by that repository's `core.fsmonitor`. A
  repository unpacked from an untrusted archive could carry that setting in
  its `.git/config` and run a program each time the hook fired. Every git
  call now passes `-c core.fsmonitor=false`. Found by a security review.

## 0.5.0 — 2026-10-08

### Added

- **`context-keeper statusline`: the block stays in sight.** The line from
  `notice` is shown once and scrolls away, and neither a hook's message nor
  the reply can carry colour. The new command reads the status line JSON and
  prints one raspberry line while automatic compaction of the session is
  blocked, until a manual `/compact`. The installer does not wire it into the
  status line.

### Documentation

- The READMEs say that the threshold is the window times a percentage, and
  that `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=85` puts a window of 400000 at 340k.

## 0.4.0 — 2026-10-08

### Fixed

- **The block of automatic compaction reaches the user.** Claude Code shows
  nothing a PreCompact hook prints: measured on a session at 436k tokens, the
  hook blocked the compaction and the user saw no line, and the transcript has
  no PreCompact record. The block now leaves a marker, and a new
  UserPromptSubmit hook, `context-keeper notice`, shows the line on the user's
  next message, once, and asks the model to say it in its reply too. It is
  installed unless `--allow-auto` is given.

## 0.3.1 — 2026-10-08

### Changed

- **The block is announced once.** Claude Code retries automatic compaction
  on later turns. The user now sees the line on the first block only; later
  ones are silent until the user compacts, and after that the next threshold
  is announced again. An empty `<session>.asked` file beside the snapshots
  remembers it; the newest 20 are kept.

## 0.3.0 — 2026-10-08

### Changed

- **The user decides when to compact.** At the window Claude Code starts an
  automatic compaction; the PreCompact hook now blocks it and tells the user
  to run `/compact`, or `/compact <what to keep>`. A compaction the user runs
  passes as before, with a snapshot. `./install.sh --allow-auto` brings back
  automatic compaction; a re-run without the flag turns it off again.

## 0.2.1 — 2026-10-08

### Fixed

- **The cap of six repositories dropped the newest one.** Repositories were
  listed in the order they were first touched, so in a session that touched
  seven, the one edited last was the one cut. The working directory's
  repository comes first, then the others newest first, in both the snapshot
  and the resume block.

## 0.2.0 — 2026-10-08

### Added

- **A resumed session learns what happened while it was away.** A SessionStart
  hook with matcher `resume` runs `context-keeper resume`. It hands the model
  the time of the last activity, how long ago it was, and for each repository
  touched the branch line, the uncommitted changes and the commits made since.
  It reads the transcript and the repositories, so a session that was never
  compacted gets it too. It writes nothing to disk.
- **Both hooks tell the user what they did,** in one line: `snapshot
  restored — N lines`, or `away 2d 3h; state of 3 repositories read now, 2 new
  commits`.

### Fixed

- **An unstaged change looked staged in the snapshot.** The output of `git
  status --short` lost the leading space of its first line, so ` M file` came
  out as `M file`.

## 0.1.1 — 2026-10-08

### Fixed

- **A typed `/compact` is no longer one of the last six requests.** The
  transcript records it as plain text, so it took a place in the snapshot
  that a real request should have.

## 0.1.0 — 2026-10-08

### Added

- **Claude Code keeps its exact state across compaction.** A PreCompact hook
  runs `context-keeper snapshot`, which writes the facts a summary loses to
  `~/.local/state/context-keeper/<session>.md`: the changed files, the git
  state of each repository touched, the newest kb state note, the open
  findings and the last six typed requests verbatim. A SessionStart hook with
  matcher `compact` runs `context-keeper restore` and hands the snapshot back
  right after compaction. The snapshot passes through secrets-redact when it
  is installed; the directory is mode 700 and each file 600.
- **Compaction starts at 400000 tokens.** install.sh sets `autoCompactWindow`
  unless the user already set it; `--window` takes another value in the range
  Claude Code accepts, 100000 to 1000000.
- **A rule tells the summary what to keep:** the task and its acceptance
  condition, the decisions with the options rejected, exact paths, commands
  and ids, and what is unfinished.
- **install.sh** is idempotent, keeps the user's own hooks and window, backs up
  a file about to change into `~/.local/state/context-keeper-backups` (three
  copies, never beside it), ends with a self-check, and takes everything of
  its own out with `--uninstall`. tests/test_keeper.sh has 24 cases.
