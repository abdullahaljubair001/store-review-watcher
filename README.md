# Store-Review Watcher — an OpenClaw skill

A solo app founder's inbox is one pile: store-review results, support mail,
launch comments, and spam. This OpenClaw skill turns that pile into a
decision queue — classified, prioritised, with a reply draft for each item —
and holds **every** draft behind a human approval gate. It never sends
anything; the audit log proves it (`sent: false` on every row).

## Try it (2 minutes, no keys, no network)

```bash
# 1. Run the watcher on the synthetic demo inbox
python3 scripts/watcher.py examples/inbox.json --out out/

# 2. Record a human decision (state only — still sends nothing)
python3 scripts/watcher.py examples/inbox.json --out out/ --approve mock-3

# 3. Tests
python3 -m unittest discover -s tests
```

Output: `out/report.md` (counts + queue in decision order: rejections and
support first, spam last) and `out/audit_log.json` (label, draft, status,
`sent: false` per item).

## Use it with OpenClaw

```bash
openclaw skills install ./store-review-watcher
```

Then ask OpenClaw to run the store-review-watcher workflow on an inbox
export. `SKILL.md` makes the agent run the script, summarise the queue,
present each draft exactly as written, and record approve/reject decisions
one item at a time. Sending stays a human step outside the skill.

## Design choices

- **Deterministic classification** (ordered keyword rules, spam first) so
  the same inbox always produces the same queue — auditable, no model
  variance in the part that decides what a human sees first.
- **Approval gate by construction**: there is no send code path at all.
- **Honest drafts**: a rejection draft asks for the specific reason; no
  draft promises features, refunds, or timelines.
- All demo data is synthetic. No credentials, no real inbox, no network.

Built during the OpenClaw Challenge Round 2 entry period (Dec 2026).
Python 3 standard library only. License: MIT.
