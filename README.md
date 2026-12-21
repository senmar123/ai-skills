# ai-skills

Reusable [Claude Code](https://code.claude.com) skills, published as a **plugin marketplace** so any project can install them.

## Layout

```text
ai-skills/
├── .claude-plugin/
│   └── marketplace.json          # catalog: lists every plugin in this repo
├── plugins/
│   └── sre-toolkit/              # one plugin = one installable bundle of skills
│       ├── .claude-plugin/
│       │   └── plugin.json       # plugin name and metadata
│       └── skills/
│           └── req-to-plan/
│               └── SKILL.md      # one folder per skill
└── templates/
    └── skill/SKILL.md            # copy this to start a new skill
```

## Skills

| Plugin | Skill | Run it as | What it does |
|---|---|---|---|
| sre-toolkit | req-to-plan | `/sre-toolkit:req-to-plan <requirements file or URL>` | Turns a requirements document into an implementation plan with requirement IDs, data model, endpoints, test cases, open questions and a traceability matrix |

Claude also picks a skill automatically when your request matches its `description`, so "make a plan from card_profile/card_service.txt" works without the slash command.

## Install in another project

In a Claude Code session:

```text
/plugin marketplace add senmar123/ai-skills
/plugin install sre-toolkit@senmar-ai-skills
```

Or from your shell:

```bash
claude plugin marketplace add senmar123/ai-skills
claude plugin install sre-toolkit@senmar-ai-skills
```

This repository is public, so no credentials are needed. If you have no GitHub SSH key, set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` so installs from inside a session clone over HTTPS. If the repository is ever made private, also run `gh auth login` and then `gh auth setup-git` once on each machine.

Keep secrets, internal hostnames and real customer data out of skills, because anyone can read this repository.

### Share with everyone working in a repository

Run this once inside that repository and commit the `.claude/settings.json` it writes:

```bash
claude plugin marketplace add senmar123/ai-skills --scope project
```

Or add it by hand:

```json
{
  "extraKnownMarketplaces": {
    "senmar-ai-skills": {
      "source": { "source": "github", "repo": "senmar123/ai-skills" }
    }
  },
  "enabledPlugins": {
    "sre-toolkit@senmar-ai-skills": true
  }
}
```

## Get updates

Plugins here don't pin a `version`, so installs track the latest commit on `main`. After you push a change, pick it up with:

```text
/plugin marketplace update senmar-ai-skills
```

To have it happen automatically, open `/plugin`, go to **Marketplaces**, select `senmar-ai-skills` and turn on auto-update.

## Add a new skill

1. Copy the template into the plugin it belongs to:
   ```bash
   cp -r templates/skill plugins/sre-toolkit/skills/<skill-name>
   ```
2. Edit `SKILL.md`. Set `name` to the folder name (kebab-case) and write a `description` that says what the skill does and when to use it, because Claude uses it to decide when to load the skill.
3. Add a row to the **Skills** table above.
4. Validate, then test locally before pushing:
   ```bash
   claude plugin validate .
   claude --plugin-dir ./plugins/sre-toolkit     # then run /sre-toolkit:<skill-name>
   ```
5. Commit and push. Users get it on their next marketplace update.

## Add a new plugin

Group skills into a new plugin when they serve a different audience, for example `api-review` or `incident-tools`.

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json` with at least `"name": "<plugin-name>"`, plus a `skills/` folder.
2. Add an entry to `.claude-plugin/marketplace.json`:
   ```json
   { "name": "<plugin-name>", "source": "./plugins/<plugin-name>", "description": "..." }
   ```
   Keep the entry `name` identical to the `name` in `plugin.json`.
3. Run `claude plugin validate .`.

## Use without the marketplace

To use a skill only on your machine, link it into your personal skills folder:

```bash
ln -s "$PWD/plugins/sre-toolkit/skills/req-to-plan" ~/.claude/skills/req-to-plan
```

It then runs as `/req-to-plan`, without the plugin prefix.

## References

- [Create a marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
- [Host and maintain a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace)
- [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
