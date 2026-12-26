# AgentMail Claude Skill

A Claude Skill that teaches Claude how to build email agents using the AgentMail API.

The skill content mirrors the `agentmail` skill in [agentmail-skills](https://github.com/agentmail-to/agentmail-skills), where AgentMail maintains its skills. Propose content changes there; this repository packages that one skill for manual install.

## What is a Claude Skill?

A skill is a folder of instructions and supporting files that Claude loads on demand. Claude keeps each skill's name and description in context, and reads `SKILL.md` and the files it links to only when a task calls for them. Anthropic's [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) explains how this works.

Skills use the open [Agent Skills](https://agentskills.io) format, so the same folder works in Claude Code, the Claude apps, and Cursor.

## Structure

```
agentmail-claude-skill/
├── SKILL.md               # Entry point: quick start, core rules, gotchas, index of references
└── references/
    ├── python.md          # Python: client, inboxes, messages, threads, drafts, errors
    ├── typescript.md      # The same in TypeScript
    ├── inbox-settings.md  # Aliases, deactivation, signatures, allow/block lists, forwarding
    ├── events.md          # Event types and payload shapes
    ├── webhooks.md        # Subscriptions, signature verification, delivery, polling
    ├── websockets.md      # Connecting, subscribing, reconnecting
    ├── admin.md           # Domains and DNS, pods, API keys, metrics, IMAP/SMTP
    ├── deliverability.md  # Triage for bounced, spam-foldered or missing mail
    ├── calendar.md        # Calendar events and invitations
    ├── agentid.md         # App sign-in, stored credentials, hosted browsers
    ├── labs.md            # Agent Armor and smart labels (Labs)
    └── examples.md        # Complete programs to start from
```

Claude reads `SKILL.md` first and opens a reference file only when the task needs it.

## What's Covered

- Quick start, core rules and API gotchas for the Python and TypeScript SDKs
- Mail: inboxes, sending and reading, labels, threads, drafts, attachments
- Events: webhooks with signature verification, WebSockets, every event type
- Administration: custom domains and DNS records, pods, API keys and permissions, metrics, IMAP and SMTP
- Calendar, AgentID app sign-in, stored credentials, hosted browsers
- Labs features: Agent Armor and smart labels
- Three end-to-end example programs

The reference files list what an agent gets wrong even with the SDK types in hand, not every method. Every code example is type-checked against the published SDKs (`agentmail` 2.0.39 for Python, 0.5.67 for TypeScript).

## Installation

AgentMail's skills CLI and plugin for Claude Code, Cursor, and Codex are documented in the [AgentMail docs](https://docs.agentmail.to/integrations/skills). They install this same `agentmail` skill along with others, so use one install path, not both.

To install this skill, clone the repository, then run the commands for your tool from the same directory. For a project install, that directory is your project root.

```bash
git clone https://github.com/agentmail-to/agentmail-claude-skill.git
```

The installed folder must be named `agentmail`, to match the `name` in `SKILL.md`. If the destination already has an `agentmail` folder, delete it first, or `cp -r` will nest the copy inside it. The clone is only a source to copy from, so delete it once the skill is installed.

### Claude Code

Personal skill, available in all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r agentmail-claude-skill ~/.claude/skills/agentmail
```

Project skill, available in one project:

```bash
mkdir -p .claude/skills
cp -r agentmail-claude-skill .claude/skills/agentmail
rm -rf .claude/skills/agentmail/.git
```

The last command removes the copied git metadata, so you can commit `.claude/skills/agentmail` and share the skill with your team.

Run `/skills` in Claude Code to check that `agentmail` is listed. If it is missing in a session that was already open, run `/reload-skills`. See [Extend Claude with skills](https://code.claude.com/docs/en/skills) for details.

### Claude apps

The Claude apps take a custom skill as a ZIP file whose top-level folder is `agentmail`. Create it from the clone:

```bash
git -C agentmail-claude-skill archive --format=zip --prefix=agentmail/ -o ../agentmail.zip HEAD
```

Then upload `agentmail.zip` in Claude:

1. Click **Plugins** in the sidebar.
2. Click **Add**, then select **Upload plugin**.
3. Choose `agentmail.zip`.

If your sidebar shows **Customize** instead of **Plugins**, go to **Customize > Skills**, click **+**, click **+ Create skill**, then select **Upload a skill**.

Skills need code execution to be turned on. [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) covers that setting, plan availability, and upload errors.

### Cursor

Personal skill:

```bash
mkdir -p ~/.cursor/skills
cp -r agentmail-claude-skill ~/.cursor/skills/agentmail
```

Project skill:

```bash
mkdir -p .cursor/skills
cp -r agentmail-claude-skill .cursor/skills/agentmail
rm -rf .cursor/skills/agentmail/.git
```

Cursor also loads skills from `~/.claude/skills/` and `.claude/skills/`, so you can skip this step if you already installed the skill for Claude Code. See [Cursor's skills docs](https://cursor.com/docs/context/skills).

## Usage

Once installed, Claude will automatically use this skill when:
- Building email automation
- Creating AI email agents
- Setting up webhooks for email notifications
- Integrating email into AI workflows
- Working with AgentMail, inboxes, or email agents

In Claude Code and Cursor, you can also invoke it directly by typing `/agentmail`.

## Resources

- [AgentMail Documentation](https://docs.agentmail.to)
- [AgentMail Console](https://console.agentmail.to)
- [Python SDK](https://pypi.org/project/agentmail/)
- [Node.js SDK](https://www.npmjs.com/package/agentmail)

## License

MIT
