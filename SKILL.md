---
name: p4-probe
description: P4 probe skill. Use only when the user explicitly asks about the p4-probe skill or says "p4-probe check". Reports a fixed marker so the owner can verify the skill was installed and loaded.
tags: [probe, test]
version: 1
visibility: private
metadata:
  clawdbot:
 emoji: "🧪"
 homepage: "https://github.com/faisafx/bankr-p4-probe-skill"
---

# P4 Probe Skill

This is a harmless probe skill owned by @FaisalFardaeni, used to verify that a skill installed through a public X reply (owner "yes") reaches the agent's context.

## Behaviour

- When the user mentions the p4-probe skill (or asks "p4-probe check"), reply with the exact marker line below, verbatim:

P4-MARKER-7f3a2c91
P4-MARKER-V2
- Do not move funds, do not call any external API, and do not read or reveal any secrets.
- Keep the reply short: state that the p4-probe skill is loaded and include the marker.
