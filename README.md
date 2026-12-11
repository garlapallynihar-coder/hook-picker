# hook-picker

A [Claude Code](https://code.claude.com/docs) skill that writes your video hook in six formats, then lets you pick the one that clicks.

Give it a topic. It writes one hook per format, recommends one, and waits for your choice. Then it builds your pick into on-screen text, a spoken line, an opening visual and the next line.

## Formats

| Format | Angle |
|---|---|
| Fortune Teller | How the future changes |
| Experimenter | I tested it |
| Teacher | Here's the lesson |
| Magician | A visual that stops the scroll |
| Investigator | Something you didn't know |
| Contrarian | Common advice is wrong |

If your goal is sales or leads, it adds a Desire hook.

## Install

Mac, Linux or Git Bash:

```bash
git clone https://github.com/garlapallynihar-coder/hook-picker.git ~/.claude/skills/hook-picker
```

Windows PowerShell:

```powershell
git clone https://github.com/garlapallynihar-coder/hook-picker.git "$HOME\.claude\skills\hook-picker"
```

Start a new Claude Code session afterwards.

## Use

```
/hook-picker why people quit habits after 2 weeks
```

Already know the format? Name it:

```
/hook-picker contrarian, morning routines
```

It won't invent results or numbers. If a hook needs a fact you haven't given, it leaves a blank for you to fill in.

## Files

- `SKILL.md`: the steps Claude follows
- `references/formats.md`: templates, examples and when to use each format

## Credit

The hook frameworks come from [Kallaway](https://www.instagram.com/kallawaymarketing/)'s public videos and posts, summarised in original wording with original examples. This is an unofficial project, not affiliated with or endorsed by Kallaway.

The skill mentions two separate skills, `hook-writer` and `short-form-video-script`. They are optional and not included here.

## License

MIT, see `LICENSE`.
