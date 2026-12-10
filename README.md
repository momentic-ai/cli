# momentic

[![npm]](https://www.npmjs.com/package/momentic)

[npm]: https://img.shields.io/npm/v/momentic.svg?style=flat-square

The official CLI for Momentic. It allows you to build, run, and manage your
end-to-end tests - all through natural language prompts.

**Learn more in the [official documentation](https://momentic.ai/docs)**.

Using a coding agent? `npx momentic skills --target claude-code` installs
`momentic-test`, `momentic-maintain`, and `momentic-spec` for web and mobile.
The mobile CLI installs the same bundle. Rerunning the command refreshes the
skill files and updates its pointer block in the agent's instructions. Use your
agent's target in place of `claude-code`.

If you use both `momentic` and `momentic-mobile`, upgrade both CLIs together.
Old releases can restore split skills; rerun `skills` with either upgraded CLI
to repair the installation.

Run `npx momentic install-mcp --client claude-code` to register local `momentic`
and hosted `momentic-hosted`. In Claude Code, use either the Momentic plugin or
`install-mcp`, not both. See
[coding agent setup](https://momentic.ai/docs/coding-agents/skills).

## Get started

Follow the
[web quickstart](https://momentic.ai/docs/quickstart/web#manual-setup) to run
the workspace wizard and sign in through your browser. You don't need to create
an API key for this setup.

If you prefer to install and initialize the CLI separately, see the
[CLI reference](https://momentic.ai/docs/cli-reference/momentic/overview).

## Reporting Bugs

We welcome your feedback. Ping us in Slack, or file a
[GitHub issue](https://github.com/momentic-ai/cli/issues).

## System Requirements

- Node.js 22.12.0 or later in the 22.x series, or Node.js 24.0.0 or later.
- Windows 10+, Windows Server 2016+, or Windows Subsystem for Linux (WSL).
- macOS 13 Ventura, or macOS 14 Sonoma.
- Debian 11, Debian 12, Ubuntu 20.04 or Ubuntu 22.04, Ubuntu 24.04, on x86-64
  and arm64 architecture.
