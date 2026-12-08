# Actable: report a problem

This repo is where you report bugs and ask for help with [Actable](https://agentworks-labs.github.io/actable/)
(`npx @actablehq/cli`), the tool that generates Siri, Android AppFunctions and MCP integrations from one `actable.yaml`.

**[Open an issue](../../issues/new/choose)**

Before you post, turn on debug logging and reproduce the problem:

| Target | Logs | Debug mode |
|---|---|---|
| MCP | stderr (Claude Desktop: `mcp-server-*.log`) | `ACTABLE_DEBUG=1` |
| Android | `adb logcat -s Actable` | `Actable.debug = true` |
| Siri | Xcode console / Console.app, category `Actable` | `Actable.debug = true` |

Issues here are public. **Remove tokens, personal data and internal URLs** from anything you paste.
