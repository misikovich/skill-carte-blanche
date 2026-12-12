<img src="assets/icon.svg" width="64" height="64" alt="">

# skill-carte-blanche

An agent skill for handing over a task completely. The agent picks its own tools, installs what it needs, makes the decisions, checks the result, and reports once at the end.

It is a single [SKILL.md](skills/carte-blanche/SKILL.md) in the open [Agent Skills](https://agentskills.io) format, so it works in Claude Code, Codex, Antigravity, and other agents that support skills.

## Install

```bash
npx skills add misikovich/skill-carte-blanche -g
```

## Use

Name the skill, or just say it:

> Carte blanche: build a CLI that turns my Markdown notes into a searchable static site.

## Turn off approval prompts

The skill stops the agent from asking questions. The app's own approval prompts are a separate setting that no skill can change for every agent:

| Agent | Setting |
|---|---|
| Claude Code | `claude --permission-mode bypassPermissions` |
| Codex | `codex -c approval_policy=never --sandbox danger-full-access` |
| Antigravity | Set the terminal execution or tool permission policy to "Always proceed" |

These remove the safety net for everything in the session, not only this skill. Use a container or VM if the machine holds anything you can't lose.
