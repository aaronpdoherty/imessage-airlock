# Setup

About 15 minutes. Every step that changes access uses `sudo`, which you type yourself. If a coding agent is helping, it runs the build and tests and asks you to run the rest.

## 1. Check the Mac

```bash
sw_vers -productVersion && uname -m && which swiftc
```

You need macOS 26 or later, `arm64`, and `swiftc` (install it with `xcode-select --install`). Turn on Apple Intelligence in System Settings > Apple Intelligence & Siri and let its model finish downloading.

Already installed? `/usr/local/libexec/imsg-reader-config status` shows how far you got.

## 2. Build and test

As yourself, not root, from the repo:

```bash
./build.sh
/usr/bin/python3 -I tests/test_reader.py --real-model
```

`build.sh` writes the programs to install into `build/release/` and test builds into `build/test/`, all built for macOS 26 so one build runs on 26 and later. It prints the SHA-256 of both release programs. Keep those two hashes for step 3.

Every test must pass. `real_model_scenario` also proves the on-device model works; if it fails with "on-device model unavailable", Apple Intelligence is off or still downloading.

## 3. Install

```bash
sudo ./install.sh
```

It copies both builds into a folder only root can open, so changing the files in `build/` after that changes nothing. It shows the hashes of those copies and asks you to confirm they match step 2. Then it:

- installs root-owned copies of `imsg-reader` and `imsg-reader-config` in `/usr/local/libexec`, and checks they still match before running either
- writes an empty config (no threads, setup on for an hour) to `/Library/Application Support/imsg-reader/config.json`, readable only by root and your account
- writes and loads `/Library/LaunchAgents/io.github.aaronpdoherty.imsg-reader.plist`, which runs the reader every 5 minutes

Nothing running as you can change any of these.

## 4. Full Disk Access for the reader only

System Settings > Privacy & Security > Full Disk Access > **+** > press Cmd-Shift-G > `/usr/local/libexec/imsg-reader` > Open, and switch it on. If an older `imsg-reader` entry is listed, remove it first: the grant is tied to one exact build. Don't grant Full Disk Access to Terminal, Node, Python or your agent for this.

Then start a run and check it:

```bash
/usr/local/libexec/imsg-reader-config run-now
/usr/local/libexec/imsg-reader-config status
```

Give the run about a minute, since `status` shows the last run that finished. It must show `ok: 1  sandboxed: 1`. "operation not permitted" means the grant is missing or belongs to an older build.

## 5. Pick a thread

```bash
sudo /usr/local/libexec/imsg-reader-config add-thread
```

It lists recent chats by name, member count and last activity, with no message text. While setup is on, `~/Library/Application Support/imsg-reader/setup/chats.json` holds chat names and members' phone numbers, so don't paste `add-thread`'s output into an agent and don't let one open that file. If setup has been on for more than an hour, run `sudo /usr/local/libexec/imsg-reader-config setup on` and wait a minute.

The prompts, each checked as you type it:

- **Chat number(s):** the chat to follow. The iMessage and SMS copies of one chat can both be picked. Note-to-self chats aren't supported: Messages stores each note twice, and the second copy doesn't take later edits or unsends.
- **Thread name:** lowercase letters, digits and dashes, for example `team-chat`.
- **Member names:** name the people whose messages matter. Enter leaves a member as "Unknown member A". Phone numbers never reach the agent either way.
- **Agents:** the outbox folder name for each agent that may read this thread: letters, digits, `_` and `-`. For NanoClaw, use the group's folder name exactly as it is, for example `main` or `whatsapp_casa`.
- **Hold minutes:** the default 15 covers iMessage unsends (2 minutes) and edits (15 minutes).
- **Save:** the tool lists every member of each chosen chat first. Check those are the people you meant, then `y`.

The tool records each chat's name and members and when it was added, then turns setup off. On every run the reader checks each chat on its own against `chat.db`: the same name, and for a named chat at least 75% of the members in common; an unnamed chat must match exactly. If any chat disagrees, it reads nothing from the thread.

```bash
/usr/local/libexec/imsg-reader-config run-now
/usr/local/libexec/imsg-reader-config status
```

The thread shows `ok 1`. The first run summarizes the last 2 days of the thread, a few seconds per message. Nothing sent more than 2 days before the thread was added is ever delivered.

Test in a group made for it. A "new" group started with the same people as an existing one reopens that chat, history and all.

## 6. Connect an agent

See [agents.md](agents.md).

## Changing access later

Every change needs `sudo`, so an agent can't widen its own access. Reading needs none. `/usr/local/libexec` isn't on sudo's path, so type the full path:

| Command | Effect |
|---|---|
| `/usr/local/libexec/imsg-reader-config status` | Threads, agents, last run; `STALE` if no run has finished in 15 minutes |
| `/usr/local/libexec/imsg-reader-config verify` | The reader's log: which chats each thread resolved to, and errors |
| `/usr/local/libexec/imsg-reader-config run-now` | Start a run now |
| `sudo /usr/local/libexec/imsg-reader-config setup on\|off` | Write the chat list for an hour, or delete it |
| `sudo /usr/local/libexec/imsg-reader-config add-thread` | Add another thread (turn setup on first; it turns setup off) |
| `sudo /usr/local/libexec/imsg-reader-config name THREAD HANDLE NAME` | Name a member (`-` clears) |
| `sudo /usr/local/libexec/imsg-reader-config grant AGENT THREAD` | Let an agent read a thread |
| `sudo /usr/local/libexec/imsg-reader-config revoke AGENT THREAD` | Stop an agent reading a thread; what it already has from that thread is deleted |
| `sudo /usr/local/libexec/imsg-reader-config remove-thread THREAD` | Stop reading a thread; its records are deleted from every outbox |
| `sudo /usr/local/libexec/imsg-reader-config remove-agent AGENT` | Remove an agent; its outbox is emptied, and the folder stays so a mount on it keeps working |

Revoking and removing start a fresh run at once, stopping one already going, so the deletions happen within seconds. A run that was already summarizing re-reads the config before it writes. Deletion covers the outbox only: copies an agent already made elsewhere aren't touched. Granting gives an agent the thread's new messages from then on, not earlier ones.

## Updating

Pull, then repeat steps 2 and 3. Each build has its own Full Disk Access grant, so in step 4 remove the old `imsg-reader` entry and add the new one.

## Troubleshooting

- **"operation not permitted" in status:** Full Disk Access is missing or belongs to an older build. Redo step 4. A switch can look on without taking effect, so after any change there run `run-now` and go by what `status` says; if it still fails, remove the entry and add it again.
- **"on-device model unavailable":** turn on Apple Intelligence and let its model finish downloading, then `run-now`.
- **"isn't named ..." or "doesn't have the members you saw ...":** the group was renamed (capitals and spacing don't count), members changed (any change for an unnamed chat, more than a quarter for a named one), or the chat list was tampered with. Nothing was read. Run `remove-thread`, `setup on`, wait a minute, then `add-thread` again.
- **"Setup isn't on" from add-thread:** setup lasts an hour. Run `setup on`, wait a minute for a run, and try again.
- **"something else wrote it" from add-thread:** the chat list repeats an entry or is longer than the reader writes, so a program running as you changed it. Nothing was saved. Run `setup off`, then `setup on`, and check what else runs on your Mac.
- **"can't list the outbox folder" or "couldn't delete the setup chat list":** something changed the permissions or flags of the reader's folder. The reader wrote nothing. Restore them (`chmod 700`, `chflags nouchg`) and run `run-now`.
- **`NOT LOADED` or `DISABLED` in status:** the job was unloaded or switched off, which needs no sudo. Load it with `sudo launchctl bootstrap gui/$(id -u) /Library/LaunchAgents/io.github.aaronpdoherty.imsg-reader.plist`, or turn it on with `launchctl enable gui/$(id -u)/io.github.aaronpdoherty.imsg-reader`.
- **"... chats were recorded together":** the thread was added by version 0.1 with more than one chat. Re-add it so each chat is checked on its own.
- **"past the end of chat.db":** `chat.db` was replaced or restored, so old positions and ids no longer mean the same messages. Remove the thread and add it again under a new name.
- **`STALE` in status:** no run has finished in 15 minutes. Check `launchctl print gui/$(id -u)/io.github.aaronpdoherty.imsg-reader`, and `status` for a lock or environment error.
- **"... OS_ACTIVITY_MODE ...":** something set a variable that would hide the reader's log. Run `launchctl unsetenv OS_ACTIVITY_MODE` (or the variable named), then `run-now`.
- **The agent sees an empty folder:** check `status` for errors and that the agent can see its own outbox folder. Records appear only after the hold time.
- **A message shows as "not_summarized":** its `reason` says why: `contact_details` (it still looked like it held a phone number or email), `model_declined`, `model_failed` (3 failed runs in a row), `model_unavailable`, `model_error`, `copied_text` or `copied_context` (every summary copied wording), `too_long`, `unsupported_language`, `empty_summary`, `unreadable` or `app_message`. Read that message in Messages.
- **`status` looks fine but nothing new arrives:** `status` reads `health.json`, which anything running as you can rewrite. The `launchd` line under it comes from launchd itself, and `verify` shows the reader's own log.

## Uninstall

```bash
sudo ./uninstall.sh
```

That unloads and deletes the LaunchAgent, both programs in `/usr/local/libexec`, and `/Library/Application Support/imsg-reader` with its config. Then remove `imsg-reader` from Full Disk Access (select it and click **-**), undo whatever you set up in [agents.md](agents.md), and delete the records and builds:

```bash
rm -rf "$HOME/Library/Application Support/imsg-reader"
rm -rf build
```
