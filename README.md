# Internet Aesthetics for your agent

[Internet Aesthetics](https://internetaesthetics.com) is a free reference of 168 named visual styles, from Frutiger Aero and vaporwave to Bauhaus and Memphis. Each one has its palette, type, markers, what to avoid and credited references to real websites and work in the style.

This repository packages it for AI agents: an [Agent Skill](skills/internet-aesthetics/SKILL.md) that tells the agent when and how to use a style, and the remote MCP server at `https://internetaesthetics.com/mcp`. No key or sign-in; every tool only reads, except `send_feedback`.

## Install

Claude Code:

```sh
claude plugin marketplace add ankushKun/internet-aesthetics
claude plugin install internet-aesthetics@internet-aesthetics
```

Gemini CLI:

```sh
gemini extensions install https://github.com/ankushKun/internet-aesthetics
```

Any agent with Agent Skills, plus the MCP server:

```sh
npx skills add ankushKun/internet-aesthetics --skill internet-aesthetics -g -y
npx add-mcp https://internetaesthetics.com/mcp -n internet-aesthetics -g -y
```

Codex, Cursor and Kiro read the Agent Plugins manifest (`plugin.json`, `mcp.json`). Steps for every client are at [internetaesthetics.com/agents](https://internetaesthetics.com/agents/).

## Use it

Ask for something in a named style, like "a pricing page in Frutiger Aero" or "what aesthetic is this screenshot?". The skill has the agent look the style up, study real references and build with the entry's palette and type. MCP tools: `get_moodboard`, `get_references`, `search_aesthetics`, `get_aesthetic`, `get_prompt`, `compare_aesthetics`, `match_palette`, `list_aesthetics`, `list_families`, `send_feedback`.

## About this repository

The skill is written in [ankushKun/internetaesthetics.com](https://github.com/ankushKun/internetaesthetics.com), where the site lives; a daily job copies it here. Issues and suggestions go there too.

Code and the skill: MIT. Style entries: CC BY 4.0. [Privacy](https://internetaesthetics.com/privacy/).
