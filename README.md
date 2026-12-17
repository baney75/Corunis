# Corunis

Universities, parishes, and small teams want AI search over internal policies, grants, and documents without sending confidential or FERPA-covered records to external cloud APIs. Corunis is an open-source, fully local organizational brain and MCP server designed to answer strictly from internal documents with source citations and fail-closed access controls.

| | |
| --- | --- |
| **Live site** | **[baney75.github.io/Corunis](https://baney75.github.io/Corunis/)** · [Specification](docs/SPEC.md) · [What works today](SUPPORTED.md) |
| **Architecture** | Local-only Python MCP brain server (`bin/corunis-mcp`) + Local Studio plugin with role/space access controls, mandatory source citations, and explicit refusal when evidence is missing |
| **Verification & speed** | Cross-platform CI (Linux, macOS, Windows) testing zero-network/zero-socket isolation and cross-role leak prevention across 3 roles and 3 spaces; checked-in benchmark indexes **50,000 passages** in **21.1 s** with **159.4 ms p95** search latency (keeper) and **94.9 ms p95** (member) under a 200 ms bar |
| **Quick start** | `uv run pytest -q` and `tests/plugin/check.sh` (see [TESTING.md](TESTING.md) for current scope and golden-suite status) |

Formerly UniCerebrum. The name is Latin *cor* + *unus*, "of one heart" (Acts 4:32).

Corunis is an open-source organizational brain for any group: a family, a parish, a small business, a class, a team, or a university. It is completely local, private, safe and secure: the AI runs on the group's own hardware, answers only from the group's own documents with citations, and its data never leaves the group.

The first version ships as a plugin for [Local Studio](https://github.com/baney75/local-studio). Its plan, evals and bars are in [docs/SPEC.md](docs/SPEC.md).

## What it will do for a university (planned, after v0)

Nothing below is built yet. See [SUPPORTED.md](SUPPORTED.md) for what works today.


Corunis will help a university with day-to-day work:

- **Grants:** finding opportunities, organizing requirements and deadlines, and drafting materials from the institution's own records.
- **Students:** helping staff manage student records, advising and communication.
- **Institutional knowledge:** answering questions from the university's own documents, policies and systems, so knowledge doesn't live only in a few people's heads.

## Principles

- **All local AI.** No student or institutional data goes to an outside AI provider.
- **Private and secure by design.** Access controls, auditing, and respect for student privacy law such as FERPA.
- **Easily expandable.** New skills and workflows can be added without rebuilding the system.
- **Easy to back up.** The whole brain can be backed up and restored.
- **Easy to integrate.** It connects to the systems a university already uses.

## Prior work

Corunis will learn from open work on organizational AI and cite it here as we use it. What sets it apart is that it is fully local.

## University edition (planned, after v0)

The first version is sign-in with roles and a role-aware assistant that answers from the school's own documents with citations, and it works on a phone as an installable PWA (the same app), built while we find a pilot school. Then come an audit log, memory, Canvas and Moodle connectors, grants and student support workspaces, and backup. The pilot school picks what matters most after that. The first Dev release is planned for Feb 1, 2027.

### One bot, one chat

This is a hard rule. Corunis is one bot with one chatting interface for everyone, in the same spirit as Grok Bot or the Nous Hermes agent. It is not a suite of dashboards, and it is not a different app per role. After sign-in, everyone is in the same chat, on the web and as the installable PWA (the same app). Role-aware briefings, cards and quick actions appear inline in the chat.

The only supporting surfaces are:

- sign-in
- the chat itself
- side panels inside the chat: sources and citations, memory ("what Corunis knows about me"), files, and routines and reminders
- notifications
- an admin console for IT

After the first version come Blackboard and other SIS connectors, the school's own sign-in, agent-made themes, and whatever the pilot school asks for next.

The parts and licenses are in [docs/STACK.md](docs/STACK.md).

## Setup

Corunis runs on [Fonsviva](https://github.com/baney75/Fonsviva), the shared local compute layer. If Fonsviva is already installed, Corunis uses it and you pick models inside the app. If not, the app installs it for you and walks you through setup. Cloud providers are set up only in Fonsviva, for personal use only.

Agents setting this up for someone: start at [docs/agents.md](docs/agents.md) or [llms.txt](llms.txt). Site: https://baney75.github.io/Corunis/

## Status

Early planning. Contributions and ideas are welcome.

## License

MIT
