# Changelog

## 0.2.4 (2026-12-01)

First release as its own repo. Before this, the reader lived in NanoClaw's `add-imessage-summaries` skill ([nanocoai/nanoclaw#4468](https://github.com/nanocoai/nanoclaw/pull/4468)), and this repo keeps that history.

- The launchd label, log subsystem and signing identity are `io.github.aaronpdoherty.imsg-reader`.
- A message is quoted only if it has 12 words or fewer and 80 characters or fewer, so a short Chinese or Japanese message isn't quoted whole. A quote carries `quoted: true` and no facts.
- Long numbers are replaced unless they read as a time, date, score, season or consecutive run, with any dash, slash, dot or space as a separator.
- Emails are caught when spelled out or bracketed ("at", "dot" and local words for them), with "(a)" or `%40` for @, with spaces around the @, and as a known provider with no ending.
- A second check withholds a record that still looks like it holds contact details, as `not_summarized` with reason `contact_details`.
- Everyday text that looked like an address or number stays ("Game at 6. Be there early", scores, dates, unit lists).
- The redaction table holds 195 formats to replace and 104 to keep. 147 tests pass with `--real-model`.

## 0.2.2 (2026-11-27)

A live run found the on-device model making up summaries for short messages.

- A message of 12 words or fewer is quoted as written, cleaned and redacted, and the model sees no context for it.
- A deadline is kept only when the message names a day or date.
- A group rename reads "The group was renamed to ..." rather than naming an unknown member.
- Facts are cut at 80 characters, not 40, so times survive.
- Chat names match ignoring capitals and spacing.

## 0.2.1 (2026-11-27)

Six adversarial review rounds, each finding with a test that fails before its fix.

- The chat list refuses repeated entries and more than 60 chats, and every run checks each chat's name and members (75% in common for a named chat, exact for an unnamed one).
- Revokes clean the outbox right after the config is read, even without Full Disk Access, and each write re-reads the config.
- Nothing sent before the thread was added, less the backfill days, is ever released.
- Retractions always use the `:unsend:` id, and `seq` only grows, even after a state reset.
- A message the model fails on three runs in a row becomes `not_summarized`, and the thread moves on.
- Phone numbers and emails are redacted in more formats, before the model and after, and in group names.
- A broken lock is an error, `status` flags a stale reader, other accounts on the Mac exit quietly, setup expires after an hour, and the reader refuses to run with `OS_ACTIVITY_*` set.

## 0.2.0 (2026-11-23)

Fixes for the NanoClaw maintainers' review.

- Builds for macOS 26, with the macOS 27 error types behind `#available`.
- Each chat in a thread is checked on its own.
- `install.sh` installs only root-owned copies of the builds it showed you, and re-checks them.
- The config is readable only by root and the reader's account.
- Revoking deletes what the agent already had; folders stay so mounts keep working.
- Record ids are stable per edit and unsend; attachment-only messages are watched for unsends; the first backfill is picked by date; the sandbox blocks `/Users` and `/Volumes`.

## 0.1.0 (2026-11-18)

First version, as a NanoClaw skill: a self-sandboxing reader with the only Full Disk Access grant, on-device summaries, and one read-only outbox per agent.
