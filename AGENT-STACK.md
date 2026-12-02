# Conductor in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) by Google (Gemini CLI extensions) · License: Apache-2.0 (see LICENSE).

**Layer:** Memory — What lets a swarm stop starting from zero: project context, user memory, structured facts.

## What it is

A Gemini CLI extension that writes your product vision, tech stack, workflow and style guides into a conductor/ folder, then plans work as tracks (spec + plan) and implements them task by task, checking off progress in Markdown that every future agent reads.

## Its job in a swarm

Long-term project memory. Every agent in the swarm reads conductor/ first, so nobody re-asks what the stack is or what was decided.

## Install

```bash
gemini extensions install https://github.com/gemini-cli-extensions/conductor
```

## Quick start

```bash
# inside your project, in Gemini CLI
/conductor:conductor-setup                  # write product, stack, workflow
/conductor:conductor-new-track "Add dark mode toggle"
/conductor:conductor-implement              # work the plan task by task
/conductor:conductor-status
```

## Wiring it in, step by step

1. Install Gemini CLI, then the extension.
2. Run setup once per repo and commit the conductor/ folder.
3. Open a track per feature; review the spec and plan.
4. Implement; progress is tracked in the plan file for the next agent.

## Works well with

- **Mem0** — A memory layer so agents remember users, decisions and past runs. ([mirror](https://github.com/chaitu0608/mem0))
- **GitHub MCP Server** — GitHub's official MCP server: code, issues, PRs and Actions for your agents. ([mirror](https://github.com/chaitu0608/github-mcp-server))
- **promptfoo** — Tests and red-teams your prompts and agents before your users do. ([mirror](https://github.com/chaitu0608/promptfoo))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `gemini extensions list` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/gemini-cli-extensions/conductor
