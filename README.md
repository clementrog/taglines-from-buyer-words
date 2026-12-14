# Taglines from buyer words

Give your agent a few things customers said and the site you're writing for. It turns those words into tagline ideas for the whole product, with a concrete subhead and the proof each line would need.

Start with interview notes, reviews or pasted quotes. If you connect Claap, the skill can look back through 180 days of buyer calls.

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

## What to give it

Use the taglines skill. We sell [product] to [who buys it]. Our website is [URL]. Here are some things buyers said, who said them and what they use today.

A few quotes from different buyers are enough to start. Quotes about alternatives help the skill check whether a competitor could make the same promise.

The skill runs in your agent and leaves connected tools read-only. Check your agent's data settings before pasting private quotes.

By [Clément Rog](https://clementrog.dev).
