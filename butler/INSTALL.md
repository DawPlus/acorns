# Install Butler

Butler is a Codex skill. Codex discovers skills from project and user skill directories, and you can invoke it with `$butler`.

Copy the entire `butler/` folder, including `SKILL.md` and `references/`, to one of these locations:

- Project only: `<repository>/.agents/skills/butler/`
- Windows, all projects: `%USERPROFILE%\.agents\skills\butler\`
- macOS/Linux, all projects: `~/.agents/skills/butler/`

No separate install setting is needed. Start a new Codex session in the project after copying the folder, then invoke `$butler`. If Codex does not list it, restart Codex and check that `SKILL.md` is directly inside the `butler/` folder.

See the [Codex skills guide](https://developers.openai.com/codex/skills) for current discovery locations and invocation details.
