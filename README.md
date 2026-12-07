# eSeGeCe Agent Skills

[![License](https://img.shields.io/github/license/esegece-com/agent-skills)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/esegece-com/agent-skills)](https://github.com/esegece-com/agent-skills/commits/main)
![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Copilot%20%7C%20Cursor%20%7C%20Codex%20%7C%20Junie-5a67d8)
![Languages](https://img.shields.io/badge/languages-Delphi%20%7C%20C%2B%2BBuilder%20%7C%20.NET-blue)

This repository is the plugin marketplace for the eSeGeCe component libraries.
Each plugin packages a skill that gives an AI coding agent the public API of a
library (components, properties, events, methods, the unit/uses mapping, edition
availability, and usage examples) so the agent can write correct code without
the library source.

Works with Claude Code, GitHub Copilot, Cursor, Codex CLI and JetBrains Junie.

## How it works

A skill is a folder of Markdown that an AI coding agent reads on demand. Each
plugin here ships one skill per library: a `SKILL.md` index plus `reference/`,
`examples/` and `concepts/` pages covering the library's public API.

The agent reads `SKILL.md` first. Its description states what the library
covers, so the agent pulls in the detail pages only when your question is
actually about that library. This is documentation only. No code is executed
and nothing is sent anywhere.

| Agent | Reads from | Discovery | By hand |
| --- | --- | --- | --- |
| Claude Code | `.claude/skills/` | automatic | `/` |
| GitHub Copilot | `.github/skills/` | automatic | `#` |
| Cursor | `.cursor/skills/` | automatic | |
| Codex CLI | `.agents/skills/` | automatic in agent mode | |
| JetBrains Junie | `.junie/skills/` | automatic, by task context | |

The Copilot row covers Visual Studio, VS Code and the Copilot CLI alike.

In Claude Code, a skill installed from a plugin is referenced namespaced as
`<plugin>:<skill>`, for example `sgcwebsockets-delphi:sgcwebsockets`.

## Install as a plugin

Plugin install is available in Claude Code, GitHub Copilot CLI and Codex CLI.

In Claude Code and GitHub Copilot CLI:

    /plugin marketplace add esegece-com/agent-skills
    /plugin install <plugin>@esegece

Run `/skills` to list the active entries.

In Codex CLI:

    codex plugin marketplace add esegece-com/agent-skills
    codex plugin add <plugin>@esegece
    codex plugin list

## Plugins

| Plugin | Version | Covers |
| --- | --- | --- |
| `sgcwebsockets-delphi` | 2026.11.0 | sgcWebSockets for Delphi and C++Builder: public API, uses mapping, editions, examples. |
| `sgcsign-delphi` | 2026.11.0 | sgcSign for Delphi and C++Builder: public API, uses mapping, examples. |
| `sgcopenapi-delphi` | 2026.11.0 | sgcOpenAPI for Delphi and C++Builder: public API, uses mapping, examples. |
| `sgcbiometrics-delphi` | 2.4.0 | sgcBiometrics for Delphi and C++Builder: public API, uses mapping, examples. |
| `sgcindy-delphi` | 2026.11.0 | sgcIndy for Delphi and C++Builder: public API, uses mapping, examples. |
| `sgcwebsockets-dotnet` | 2026.11.0 | sgcWebSockets for C# and .NET: public API, using directive, examples. |
| `sgcui-delphi` | 2026.11.0 | sgcUI for Delphi and C++Builder: public API, uses mapping, examples. |
| `sgcui-dotnet` | 2026.11.0 | sgcUI .NET for C# and .NET: public API, using directive, examples. |

In VS Code, open the Command Palette, run "Chat: Install Plugin From Source",
and enter https://github.com/esegece-com/agent-skills

Note for Visual Studio and VS Code users: Copilot CLI plugin install places
skills in `%USERPROFILE%\.copilot\installed-plugins\`, which the IDE agents do
not read. For IDE use, copy the skill folder as described below.

## Manual install

Copy a skill folder from `plugins/<plugin>/skills/` into the directory your
agent reads.

| Agent | Project level | Global |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `%USERPROFILE%\.claude\skills\` |
| GitHub Copilot | `.github/skills/` | `%USERPROFILE%\.copilot\skills\` |
| Cursor | `.cursor/skills/` | |
| Codex CLI | `.agents/skills/` | |
| JetBrains Junie | `.junie/skills/` | `%USERPROFILE%\.junie\skills\` |

Project level takes precedence. The Copilot paths are read by Visual Studio,
VS Code and the Copilot CLI alike. In VS Code, enable the "Chat: Use Agent
Skills" setting.

To reference a skill by hand, use `/` in Claude Code, `#` in Copilot Chat.

## License

MIT for the repository structure and tooling. See NOTICE for the documentation
content.
