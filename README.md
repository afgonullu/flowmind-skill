# Flowmind for coding agents

What did your agents ship this week? On which project? Where is the proof?

[Flowmind](https://www.flowmind.pro/) keeps a work log for people running coding agents across several projects. Group repositories by product. Each finished piece of work gets a one-line outcome and a link to the evidence. Agent time stays separate from your own.

[See a week across three projects](https://www.flowmind.pro/track-multiple-projects) · [Copy the setup prompt](https://www.flowmind.pro/agents)

You review staged work in Activity by default. You can turn on automatic approval for new project proofs in Settings. Anything already waiting still needs your review. Sharing is a separate choice.

## Install

The skill teaches your agent what to record. The CLI signs you in and sends the work you authorize. Its session hooks measure agent time. For the simplest setup in Codex or Claude Code, [install the CLI and hooks](#record-agent-time-in-codex-and-claude-code). They include the skill.

### Codex plugin

To install the skill from this repository through the Codex CLI, run these commands.

```sh
codex plugin marketplace add afgonullu/flowmind-skill
codex plugin add flowmind@flowmind
```

You can skip this plugin if the CLI has already installed the skill. The plugin alone does not install the CLI or turn on time tracking.

### Claude Code plugin

```sh
claude plugin marketplace add afgonullu/flowmind-skill
claude plugin install flowmind@flowmind
```

In a Claude Code session, `/plugin marketplace add afgonullu/flowmind-skill` does the same.

### Any agent that reads skills

```sh
npx skills add afgonullu/flowmind-skill
```

### Record agent time in Codex and Claude Code

Use Node.js 22.20 or later on 22, 24.5 or later on 24, or Node 25 and newer. Use the scoped package `@flowmind/cli`.

```sh
npm install -g @flowmind/cli
flowmind auth login
flowmind hooks install
flowmind hooks status
```

If you installed the Codex plugin, the plugin already supplies the skill. With CLI 0.3.17 or later, use `flowmind hooks install --agent codex --hooks-only` instead of the general hooks command to avoid a second copy. Check `flowmind hooks install --help` for the option before using it. On earlier versions, choose the standard CLI setup on its own or wait to enable timing.

`flowmind hooks install` copies the same skill to Codex (`~/.agents/skills`). In Claude Code, from `@flowmind/cli` 0.3.2, it detects this plugin when it is installed and enabled, and leaves the skill to it, so the skill loads once. It still adds the hooks. Codex runs new hooks only after you trust them once in `/hooks`.

### OpenClaw

Import the `plugins/flowmind/skills/flowmind` folder into your OpenClaw skills. Flowmind's hooks support Codex and Claude Code. With another agent, supply only observed times.

## Start

Ask your agent: "Set up Flowmind." The skill has your agent find your repositories, propose a list of Flowmind projects, and create and link them only after you approve the list.

## Links

- [How Flowmind works with Codex and Claude Code](https://www.flowmind.pro/agents)
- [Frequently asked questions](https://www.flowmind.pro/faq)
- [@flowmind/cli on npm](https://www.npmjs.com/package/@flowmind/cli)
- [Privacy policy](https://www.flowmind.pro/privacy)

## Versions

This skill comes from the Flowmind product repository. Plugin versions follow the matching CLI source. GitHub and npm publish separately. Check `flowmind --version` for the installed CLI version.

## License

MIT. See [LICENSE](LICENSE).
