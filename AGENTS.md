# Working on iMessage Airlock

Instructions for coding agents and people changing this repo. To *use* the reader from an agent, see [SKILL.md](SKILL.md) and [docs/agents.md](docs/agents.md) instead.

## Layout

- `Sources/Reader/`: `imsg-reader`, the only process with Full Disk Access. `Pipeline.swift` holds the run, redaction and validation; `Sandbox.swift` the sandbox profile and self-checks; `Summarizer.swift` the on-device model.
- `Sources/ConfigTool/`: `imsg-reader-config`, which changes access under `sudo`.
- `Sources/Shared/`: the config format and text cleaning both programs use.
- `tests/test_reader.py`: the whole suite. It builds fake `chat.db` files and runs the real test builds against them.
- `docs/design.md`: design, record format, threats and limits. `docs/setup.md` and `docs/agents.md`: the owner's and the agent's side.

No package manager and no dependencies: `swiftc` and the Python standard library only.

## Build and test

```bash
./build.sh                                            # as yourself, never with sudo
/usr/bin/python3 -I tests/test_reader.py              # fake model only, about 20 seconds
/usr/bin/python3 -I tests/test_reader.py --real-model # adds the on-device model run
```

Requires macOS 26+ on Apple Silicon. Every test must pass before a pull request, with `--real-model` where Apple Intelligence is on.

## Rules

- **Every fix comes with a test that fails before it and passes after.** Say in the pull request that you checked both.
- **Never touch real messages.** Don't open `~/Library/Messages`, a real `chat.db`, the reader's `setup/` folder or its config while developing. Tests make their own fake databases.
- **Made-up data only:** 555-01xx phone numbers, `example.com`-style domains and invented names, in tests, issues and docs.
- **Redaction changes go in the table.** Add each format to catch to `REDACT_LEAKS` as `(text, marker)`, where the marker is a piece that must not survive, and each everyday phrase to keep to `REDACT_KEEPS`. A marker must not appear inside any other entry's kept text. Every new rule ships with everyday text it must leave alone: loosening one pattern has opened a hole elsewhere more than once.
- **Don't weaken the walls.** The sandbox profile, the root-owned checks, the hardened runtime and the on-device-only model type are the security model. A change to any of them needs a line in `docs/design.md` § Threats saying what it costs.
- **Keep the docs true.** Behavior changes update `docs/design.md`, and `docs/setup.md`, `docs/agents.md` or `SKILL.md` where users or agents see them. A change to the record format bumps its `v`.
- **Versions:** `Consts.version` in `Sources/Shared/Config.swift`, plus a `CHANGELOG.md` entry.
