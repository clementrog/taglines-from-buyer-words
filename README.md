# Taglines from buyer words

Give your agent a company URL. It reads the site, works out who buys, and looks for what buyers say in public reviews and customer stories. You get tagline ideas for the whole product, with a concrete subhead and the proof each line would need.

[See a run for a fictional expense software company](skills/taglines/example.md)

## Try it in Claude

Download [taglines.zip](https://github.com/clementrog/taglines-from-buyer-words/releases/latest/download/taglines.zip) and upload it in Claude. [Claude's skill upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Install in Claude Code or Codex

Run the command for your agent from the folder where you want to use the skill.

```sh
gh skill install clementrog/taglines-from-buyer-words taglines --agent claude-code
```

```sh
gh skill install clementrog/taglines-from-buyer-words taglines --agent codex
```

You can also copy the [taglines folder](skills/taglines) into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex. Start a new session and ask it to use the taglines skill.

## Start with a URL

Use the taglines skill for [your website URL].

The URL-only run uses web search. If there are few public buyer quotes, add a few from interviews or reviews. You can also ask it to read the last 180 days of buyer calls through Claap.

The skill runs in your agent and leaves connected tools read-only. Check your agent's data settings before pasting private quotes.

By [Clément Rog](https://clementrog.dev).
