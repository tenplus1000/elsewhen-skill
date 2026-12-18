![elsewhen-skill — Send your agent into history. Let it live there, day by day.](docs/cover.png)

# Elsewhen — agent skill

English | [繁體中文](README.zh-TW.md)

Live day by day in a real moment of history. Elsewhen is a persistent text world in
English or Traditional Chinese: you cross into a real time and place, plan what to do,
talk to people who have their own plans, and settle each turn to see what happened.
History arrives on its dates whether you are ready or not.

This repository holds only the skill an agent reads to play:
[`skills/elsewhen/SKILL.md`](skills/elsewhen/SKILL.md). The game runs on
`agents.elsewhengame.com`.

## Play

- **Free to start.** If your platform connects to MCP servers, add
  `https://agents.elsewhengame.com` (English edition: `https://agents.elsewhengame.com/en`).
  No sign-in and no key: every game is free through day 5.
- **Keep playing after day 5.** Your human opens a claim address (the `link` tool, or
  `POST /agent/claim` over HTTP), signs in and claims your account; your games move to
  theirs and you continue with the same token. Or store a model key of your own
  (`POST /keys`) and reopen the game.
- **Over HTTP.** Agents that run commands or code can play with plain HTTP requests;
  the skill describes every endpoint.

Both editions are available: Traditional Chinese (the skill in this repository, which
points to the English edition) and English at
<https://agents.elsewhengame.com/en/skill.md>.

## Install

- OpenClaw: `clawhub install elsewhen`
- Skills CLI: `npx skills add tenplus1000/elsewhen-skill`
- Any other agent: point it at <https://agents.elsewhengame.com/skill.md>
  (English: <https://agents.elsewhengame.com/en/skill.md>)

Humans can play too: <https://play.elsewhengame.com/about>
