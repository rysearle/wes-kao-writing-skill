# wes-kao-writing

A Claude Code / Agent Skill that applies [Wes Kao](https://www.weskao.com)'s writing and managing-up tactics as an editing lens: BLUF, minimum viable backstory, signposting, avoiding negative inception, word-level deletions, assertions, Observe-Assert-Validate, and feedback phrases.

## Install

```bash
git clone https://github.com/rysearle/wes-kao-writing-skill
cp -r wes-kao-writing-skill/wes-kao-writing ~/.claude/skills/
```

### Or ask your agent to install it

Paste this into Claude Code (or any agent that supports skills):

> Install the skill from https://github.com/rysearle/wes-kao-writing-skill: clone the repo and copy the `wes-kao-writing` folder into `~/.claude/skills/` (or `.claude/skills/` in this project if I only want it here). Then confirm it shows up in your skills list.

Restart the session if the skill doesn't appear straight away.

Then ask Claude to "make this tighter", "write an update for leadership", etc.

## Credit

All tactics are distilled from Wes Kao's essays, linked in the Sources section of `SKILL.md`. This is an unofficial summary, not affiliated with or endorsed by Wes Kao. Read the originals at [newsletter.weskao.com](https://newsletter.weskao.com).
