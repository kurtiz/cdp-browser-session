# CDP Browser Session skill

A reusable skill for attaching [`agent-browser`](https://github.com/vercel-labs/agent-browser) to an existing signed-in browser over Chrome DevTools Protocol (CDP).

It covers Dia, Chrome, Chromium, Edge, and other browsers that expose a compatible CDP endpoint. The browser must be launched or configured with remote debugging enabled. This is for existing sessions; it does not replace the general `agent-browser` automation skill. Firefox is not covered by this CDP workflow.

## Install

Copy this folder into the skills directory used by your agent, keeping `SKILL.md` at the skill folder root. For example:

```sh
# Codex / shared agent skills
git clone https://github.com/kurtiz/cdp-browser-session.git ~/.agents/skills/cdp-browser-session

# Claude Code
git clone https://github.com/kurtiz/cdp-browser-session.git ~/.claude/skills/cdp-browser-session
```

The skill expects the `agent-browser` CLI to be installed and available on `PATH`. It does not enable remote debugging or change browser launch settings for you.

## Use

Ask your agent to use the `cdp-browser-session` skill when it needs to inspect or test an existing browser session. The skill explains how to connect to a documented local CDP port, identify the correct tab, work in a separate QA tab, and restore the browser afterward.

See [`SKILL.md`](SKILL.md) for the workflow and safety boundaries.
