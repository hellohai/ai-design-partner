# AI Design Partner Kit: setup in 15 minutes

**What you get:** a skill that turns Claude into a design partner who frames the problem before designing, pushes back on weak briefs, keeps a decision log, sticks to your design system, and checks your work like a picky reviewer.

## What's in the kit
- `design-partner/SKILL.md`: the design partner itself.
- `templates/DECISIONS-template.md`: a blank decision log for each project.
- `templates/PLAYBOOK-template.md`: a blank design playbook, shared across all your projects.
- This guide.

## 1. Make it yours (5 min)
- Open `SKILL.md` and scroll to **My context** at the bottom.
- Fill in five lines: your product, your users, where your design system lives, where your design playbook lives, and a few products your users already know.
- Copy `PLAYBOOK-template.md` somewhere every project can reach (a team repo, a shared drive folder, a Notion page) as `PLAYBOOK.md`. That's the playbook location.
- In step 3, replace `[your design system: ...]` with where your styles live (a Figma library, a tokens file, or a component repo).
- That's it. Leave the rest as is until you've run a few rounds.

## 2. Install it (5 min)
**In the Claude app (web or desktop)**
- Zip the `design-partner` folder (it already contains `SKILL.md`).
- Upload the zip in Claude's skills settings. Anthropic keeps the current steps here: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- Make sure the skill is switched on.

**In Claude Code**
- Save the file as `~/.claude/skills/design-partner/SKILL.md` (all projects) or `.claude/skills/design-partner/SKILL.md` inside one project.

**Optional but worth it:** connect your design tool (for example the Figma connector) so Claude can read your real color and text styles instead of asking you for them.

## 3. Run your first round (5 min)
- Copy `DECISIONS-template.md` into your project as `DECISIONS.md`, or attach it to the chat.
- Start with a real brief, not a test. For example:
  > "Use the design partner skill. Our users drop off on the onboarding checklist. I want to redesign it."
- Expect it to **frame first** and ask 1–3 questions before showing anything. That's the point.
- At the end of the round, save the decision log it gives you and bring it back next session.
- Save the updated playbook too. It's what makes project ten better than project one.

## Tips
- **Small tweaks skip the ceremony.** "Tighten the spacing on the card" gets done without framing.
- **Push back on its pushback.** If it challenges your brief and you disagree, say why. The reasoning goes in the log.
- **No design system yet?** Tell it so. It will flag every value it has to guess and start a `DESIGN-SYSTEM-PROPOSALS.md` you can turn into a system later.

---
*AI Design Partner Kit by Unplugged Enough.*
