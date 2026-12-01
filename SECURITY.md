# Security

iMessage Airlock exists to keep other people's messages away from agents, so security reports matter more here than anywhere else in the project.

## Report privately

Use **Report a vulnerability** on the repo's [Security tab](https://github.com/aaronpdoherty/imessage-airlock/security/advisories/new). Please don't open a public issue for these:

- the reader reading a chat that wasn't allowlisted, or a different chat than the one picked
- widening an agent's access, or changing the config, without `sudo`
- message text, attachments or members' phone numbers leaving the Mac, or reaching an agent other than the one granted
- escaping the reader's sandbox, or running code with its Full Disk Access
- a revoke that leaves records behind in the agent's folder
- a phone number or email format that gets through redaction

Use made-up data in reports: 555-01xx phone numbers, `example.com` addresses and invented names. Never send real messages, real numbers or a real `chat.db`.

## Already known

[docs/design.md](docs/design.md#threats) lists the threats the design answers and what's left, and [§ Limits](docs/design.md#limits) lists known redaction gaps. Those are welcome as ordinary issues or pull requests.

## Supported versions

Only the latest release gets fixes.
