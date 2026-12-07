# seekrit — agent plugin

[seekrit](https://seekrit.dev) is a zero-knowledge secrets manager and
credential broker for AI agents. This plugin packages secrets for coding
agents as an [Agent Plugin](https://agent-plugins.org): one install gives your
agent both seekrit MCP servers **and** the instructions for using them without
leaking a value into a file, a command line, or its own transcript.

```bash
npx plugins add seekritdev/agent-plugin
```

The installer detects the agents you have and translates the plugin into each
one's native format — Claude Code, Codex, Cursor, GitHub Copilot, Kiro, VS Code,
ChatGPT, Gemini CLI, and others.

In Claude Code you can also install it natively, since this repository is its
own plugin marketplace:

```
/plugin install seekrit --marketplace seekritdev/agent-plugin
```

That one-step form needs Claude Code 2.1.275 or later. On an older version, run
`/plugin marketplace add seekritdev/agent-plugin` and then
`/plugin install seekrit@seekrit`.

## What's inside

| Component | Purpose |
| --- | --- |
| **`seekrit-secrets`** skill | Store and use encrypted secrets: `run_command` / `seekrit run` instead of `.env`, the resource model, bootstrap from nothing, how to model a tenant |
| **`seekrit-agent-keys`** skill | Give untrusted code an API key it cannot read, via the egress proxy and `{{seekrit:NAME}}` placeholders behind a default-deny allowlist |
| **`seekrit-paperclip`** skill | Handling credentials from inside [Paperclip](https://docs.paperclip.ing): what must never go in an adapter env map or an issue comment, and why a seekrit secret cannot be a Paperclip `secret_ref` |
| **`seekrit`** MCP server | Local, stdio (`npx -y @seekrit/mcp@<version>`). Everything that touches a secret value — decryption happens here, next to your key |
| **`seekrit-cloud`** MCP server | Hosted, `mcp.seekrit.dev`. Metadata and management with no install; structurally cannot decrypt |

The two servers split along seekrit's encryption boundary: the hosted one never
holds a key, a data key, or a plaintext, and refuses service tokens outright.
One machine credential drives both.

## Paperclip

[Paperclip](https://docs.paperclip.ing) installs skills straight from this
repository, pinned to a commit — paste
`https://github.com/seekritdev/agent-plugin` into the source field on its Skills
page. Its agents get MCP servers from the adapter's runtime rather than from a
plugin manifest, so wire those with `seekrit paperclip init`, or install
`@seekrit/paperclip-plugin` to get the tools, the skills, and a secrets panel in
one step. The `seekrit-paperclip` skill covers the rest.

## No account yet?

Connecting needs none. In a project directory,
`npx -y @seekrit/cli init --org-name "<the real project>" --yes` signs up, saves
the machine credential where both servers read it, and creates an app with a
`development` environment. Over MCP alone, ask your agent to call `signup` on
the hosted server instead — it mints an organization and a machine credential
in-band, no browser and no card — then persist it with
`seekrit login --client-id … --client-secret …`.

## Notes

- The stdio server is pinned to the exact `@seekrit/mcp` release this plugin
  version was cut with, and the plugin's `version` is that same number. Each
  `@seekrit/mcp` release moves the pin, so updating the plugin updates the
  server. The Claude plugin directory does not accept an unpinned launcher.
- The repository carries two manifest layouts for the same skills and servers:
  `plugin.json` and `mcp.json` at the root for the
  [Agent Plugins](https://agent-plugins.org) spec, and `.claude-plugin/` plus
  `.mcp.json` for Claude Code, which `npx plugins add` also reads.
- Requires Node 20+ for the local server. The hosted server needs nothing.
- Docs: <https://seekrit.dev/docs/guides/ai-agents>

## Contributing

This repository is a **read-only mirror** published from seekrit's monorepo, so
the instructions your agent follows are auditable. Every push overwrites `main`
— don't commit here. Issues and PRs are welcome; changes land in the monorepo.

MIT licensed.
