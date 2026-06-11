# glim skills

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Agent skill for [Glim](https://glim.sh) - the hosted MCP server that gives AI agents live data from Twitter/X, Reddit, the web, GitHub, Amazon, and YouTube.

The skill teaches an agent how to connect to `https://glim.sh/mcp` (OAuth + prepaid balance, or crypto pay-per-call as a fallback) and how to use each tool effectively.

## Install

ClawHub (OpenClaw):

```bash
openclaw skills install glim
```

skills.sh:

```bash
npx skills add glim-sh/skills
```

Or fetch the skill file directly:

```bash
curl -fsSL https://glim.sh/SKILL.md
```

## What's inside

A single [`SKILL.md`](SKILL.md): connection instructions for any MCP client, the full tool list with per-call prices, usage patterns, and the headless wallet-payment fallback.

## Contributing

Open an issue or PR for corrections. Tool list and prices track the live server at [glim.sh](https://glim.sh).

## License

[MIT](LICENSE) (c) 2026 Misha Kolesnik
