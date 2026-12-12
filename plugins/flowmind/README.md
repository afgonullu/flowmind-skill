# Flowmind

Track work across projects without reading every agent transcript. Ask “Which repositories belong to each project?” or “What did my agents finish this week?” Each project can cover multiple repositories. Open Activity to review completed work and follow the evidence.

## Getting started

If the CLI already installed a standalone skill in Codex, skip the Codex plugin. The hooks-only option leaves existing skills in place.

Install from GitHub for Claude Code with these terminal commands.

```sh
claude plugin marketplace add afgonullu/flowmind-skill
claude plugin install flowmind@flowmind
```

Install the plugin and ask your agent to set up Flowmind. You need a Flowmind account, a local terminal and Node.js 22.20 or later on 22, 24.5 or later on 24, or Node 25 or newer. The plugin supplies instructions. It contains no executable hooks, bundled CLI or hosted connector.

```sh
npm install -g @flowmind/cli
flowmind auth login
flowmind hooks install
flowmind hooks status
```

If you installed the Codex plugin, the plugin already supplies the skill. With CLI 0.3.17 or later, use `flowmind hooks install --agent codex --hooks-only` instead of the general hooks command to avoid a second copy. Check `flowmind hooks install --help` for the option before using it. On earlier versions, choose the standard CLI setup on its own or wait to enable timing.

Approve sign-in in your browser. The hooks command changes local Codex and Claude Code settings and installs the skill where needed. Trust new Codex hooks in `/hooks`. Restart Claude Code to load its hooks. Other agents can use the CLI with observed timings, but do not get automatic time measurement. Skip hook installation if you do not use either supported client.

## Data and control

Choose which folders your agent may inspect. Approve the project list before it creates or links projects. A link writes `.flowmind.json` in the repository. The CLI sends project information, recorded time, the intention, outcome and any supplied details and links to Flowmind. Keep credentials, private source files and sensitive details out of those fields.

You review work in Activity unless you enable automatic approval for new project proofs. Publishing an outcome is a separate choice. Run `flowmind hooks uninstall` to remove local hooks. Uninstalling the plugin alone leaves those hooks and your Flowmind records in place.

[Setup guide](https://www.flowmind.pro/agents) · [Worked example](https://www.flowmind.pro/track-multiple-projects) · [Help](https://www.flowmind.pro/faq) · [Privacy](https://www.flowmind.pro/privacy) · [Terms](https://www.flowmind.pro/terms)
