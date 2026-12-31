# Install Butler

## Use Butler with an agent

Copy the entire `butler/` directory so the relative links keep working. If your agent supports skills, register the folder using its skill mechanism. If it can read local files, you can also point it at the installed `butler/SKILL.md` in your conversation or project instructions and ask it to apply Butler.

Normal is the default. Ask for Direct or switch back to Normal in your conversation language. See the [Korean voice guide](references/voice.md) or [English voice guide](references/voice-en.md) for examples.
## Codex

Copy the entire `butler/` folder, including `SKILL.md` and `references/`, to one of these locations:

- Project only: `<repository>/.agents/skills/butler/`
- Windows, all projects: `%USERPROFILE%\.agents\skills\butler\`
- macOS/Linux, all projects: `~/.agents/skills/butler/`

No separate install setting is needed. Start a new Codex session in the project after copying the folder, then invoke `$butler`. If Codex does not list it, restart Codex and check that `SKILL.md` is directly inside the `butler/` folder.

See the [Codex skills guide](https://developers.openai.com/codex/skills) for current discovery locations and invocation details.
