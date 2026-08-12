# ideate — Research Idea Generation Skill

A [Claude Code](https://claude.com) skill that turns rough topics into evidence-backed,
research-ready project ideas. Use it when you need a thesis/capstone/final-year topic,
want to find research gaps, check whether an idea is already explored or patented, or
turn a vague idea into a well-scoped research proposal.

## What it does

The skill runs a 6-step workflow, grounding every idea in real sources rather than
assumptions:

1. **Scope the request** — pin down topic, constraints, and how deep to go.
2. **Research** — search academic, industry, community, and implementation sources.
3. **Find the gaps** — identify where the field is actually thin, and *why*.
4. **Check novelty and patents** — judge how explored an idea is and flag patent risk.
5. **Generate the ideas** — produce scoped ideas with problem statements and methodology.
6. **Assess feasibility** — cost, timeline, skill/hardware requirements, and risk.

It never fabricates citations, separates evidence from speculation, and says plainly
when a topic is already saturated.

## Install

### Option A — symlink (recommended)

```bash
git clone https://github.com/<your-user>/ideate.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/ideate" ~/.claude/skills/ideate
```

### Option B — copy

```bash
git clone https://github.com/<your-user>/ideate.git
mkdir -p ~/.claude/skills
cp -r ideate ~/.claude/skills/ideate
```

Claude Code discovers the skill automatically. Restart your session if it was already running.

## Usage

Just ask in natural language. The skill triggers automatically, for example:

- "I need a final year project idea in computational biology."
- "What's an under-explored area in federated learning?"
- "Check whether my idea about X is novel and turn it into a thesis-ready problem statement."

## Verify the skill loaded

After installing, confirm the skill is recognized by asking Claude to list your skills,
or trigger it directly with a lightweight prompt like *"give me a couple of project ideas
for a course on X"*.

## Structure

```
ideate/
├── SKILL.md                 # the skill definition and workflow
├── references/
│   └── sources.md           # source catalogue for the research step
├── CHANGELOG.md
├── LICENSE                  # MIT
└── README.md
```

## Contributing

Issues and pull requests are welcome. Open an issue first for any substantial change.

## License

[MIT](./LICENSE)