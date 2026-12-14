# Taglines from buyer words

Find tagline ideas for your website using what customers say in reviews and interviews. Start with your website address.

## Try it in Claude on the web

1. [Download the skill ZIP](https://github.com/clementrog/taglines-from-buyer-words/releases/latest/download/taglines.zip)
2. Open [Plugins in Claude](https://claude.ai/plugins), click Add, choose Upload plugin, and select the ZIP you downloaded
3. Open a new chat. Copy this message and replace `https://example.com` with your website address

```text
Use the taglines skill for https://example.com.
```

If your Claude sidebar shows Customize, use the [skill upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## What you'll get

Claude reads your site to work out what you sell and who buys it, then looks for customer quotes. You get tagline ideas with a line to put underneath each one and the evidence behind it. [See a fictional example](skills/taglines/example.md)

You can add quotes from your own interviews or ask Claude to read your calls if you've connected Claap.

<details>
<summary>Install in Claude Code or Codex</summary>

Run the command for your agent from the folder where you want to use it.

```sh
gh skill install clementrog/taglines-from-buyer-words taglines --agent claude-code
```

```sh
gh skill install clementrog/taglines-from-buyer-words taglines --agent codex
```

You can also copy the [taglines folder](skills/taglines) into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex. Start a new session and use the same prompt.

</details>

By [Clément Rog](https://clementrog.dev).
