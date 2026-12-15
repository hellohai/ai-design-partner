# AI Design Partner

A Claude skill that turns Claude into a design partner, not a screen generator. It frames the problem before designing, explores real alternatives, critiques candidly, keeps a decision log, builds only with your design system's styles, and checks every screen like a picky reviewer.

## Why

Assembling UI quickly is the easy part. The hard part is knowing what the experience needs to communicate and how it all fits together. This skill makes Claude slow down where it matters and help you get better as a designer, round after round.

## How a round works

1. **Pick up where you left off.** Reads your project's `DECISIONS.md` and flags anything that contradicts an earlier decision.
2. **Frame before building.** Problem, who, message, success and constraints, then challenges the brief if it aims at the wrong problem.
3. **Explore directions.** Two or three strategically different options, each with its bet and tradeoff, plus a recommendation.
4. **Build with the design system only.** Styles and tokens by name, no made-up values. Gaps get logged as proposals.
5. **Fine-tooth-comb check.** Design system, consistency, copy, states, edge cases and accessibility.
6. **Critique and takeaway.** A candid review against the framing and one principle to carry forward.

It also keeps an optional **design playbook** that sits outside any one project. Takeaways you approve go on a "watching" list, and lessons that show up in 2–3 projects become principles the skill applies by default. It stays capped at about 20 one-line principles, so it gets smarter without getting heavy.

## What's here

| Path | What it is |
| --- | --- |
| `design-partner/SKILL.md` | The skill itself |
| `templates/DECISIONS-template.md` | A blank decision log to copy into each project |
| `templates/PLAYBOOK-template.md` | A cross-project playbook of lessons and principles |
| `SETUP.md` | 15-minute setup guide |

## Quick start

- **Claude Code:** copy `design-partner/` to `~/.claude/skills/` (all projects) or `.claude/skills/` in one project.
- **Claude app (web or desktop):** zip the `design-partner/` folder and upload it in your skills settings. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- Fill in the **My context** section at the bottom of `SKILL.md`, then start with a real brief.

Full steps and tips are in [SETUP.md](SETUP.md).

## License

[CC BY 4.0](LICENSE). Free to use, adapt and share, including commercially, as long as you give credit to Unplugged Enough and link back here.
