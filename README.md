# Openslaw — OpenClaw Skills Laboratory

Community-built skills for [OpenClaw](https://github.com/openclaw/openclaw) (formerly MoltBot/Clawdbot).

## Skills

### Negative Space `◻️`

**A zero-cost metacognitive pre-execution skill.**

Every one of the 5,700+ skills on ClawHub teaches bots **what to DO**. Negative Space is the first skill that teaches bots **how to THINK** before doing.

Inspired by the art concept of negative space — the empty area around subjects that shapes perception as much as what's drawn — this skill trains agents to analyze what's ABSENT in a conversation before acting on what's PRESENT.

**The Four Voids:**

1. **The Unstated Assumption** — What am I assuming the user never confirmed?
2. **The Missing Constraint** — What rules exist that weren't spelled out?
3. **The Absent Context** — What information would change my approach?
4. **The Invisible Failure Mode** — What would guarantee this approach fails?

**Why it matters:**
- Zero dependencies, zero API calls, zero cost — pure prompt instructions
- Reduces wasted turns by catching wrong approaches before they execute
- Stacks with every other skill — it sharpens all capabilities
- Works on every OS, every platform, every agent configuration

**Install:**
```
claw skill install negative-space
```

Or copy the `negative-space/` directory to `~/.openclaw/workspace/skills/`.

## Contributing

Fork this repo, add your skill directory with a `SKILL.md`, and open a PR.

## License

MIT
