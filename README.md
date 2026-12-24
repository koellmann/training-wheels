<p align="center">
  <img src="assets/hero.png" alt="A wizard runs beside a small robot learning to ride a bike with training wheels" width="640">
</p>

<h1 align="center">Training Wheels</h1>

<p align="center">
  <strong>Teach an AI agent a real task the way you teach a kid to ride a bike.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3b5b8c" alt="MIT license"></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/agent-skill-e0a93b" alt="Agent skill"></a>
</p>

You don't hand a kid a manual, and you don't pedal for them. You put the training wheels on, run alongside, and take the wheels off when they're ready.

This skill makes an agent work that way: on the real task, with real data, with you next to it.

## Install

```bash
npx skills add koellmann/training-wheels
```

Or in Claude Code:

```text
/plugin marketplace add koellmann/training-wheels
/plugin install training-wheels@training-wheels
```

It is one Markdown file, [`SKILL.md`](skills/training-wheels/SKILL.md), so any agent that reads instructions can use it.

## How it works

| Step | What happens |
| --- | --- |
| **Pick a real road** | A real task with real data, small enough to finish. |
| **Wheels on** | You keep the final steps: sending, paying, publishing, deleting. |
| **Pedal** | The agent does the whole task and shows you the result. |
| **Wobble** | Something goes wrong. It finds the cause and fixes that, not only the one result. |
| **Ride again** | Same road until it goes cleanly, then a harder one. |
| **One wheel off** | You decide what it has earned the right to do alone. |

It works the other way around too. Ask to learn something yourself, and the agent runs alongside while you ride.

## Use it

```text
Use training wheels. Sort this week's support inbox and draft the replies. I'll send them.
```

```text
Use training wheels. I want to learn SQL on our real sales table. Hints first.
```

## License

[MIT](LICENSE)
