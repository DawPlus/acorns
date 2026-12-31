# Install Butler

## 여러 에이전트에서 쓰기

`butler/` 폴더를 통째로 복사해 파일 사이의 상대 경로를 유지한다. 스킬을 지원하는 에이전트에서는 해당 제품의 스킬 등록 방식으로 이 폴더를 추가한다. 로컬 파일을 읽을 수 있는 에이전트라면 대화나 프로젝트 지침에 “이 폴더의 butler/SKILL.md를 읽고 이번 대화에 적용해”라고 실제 경로와 함께 적어도 된다.

Butler가 활성화되면 기본은 Normal이다. “direct 모드 켜”나 “Direct 적용”으로 바꾸고, “Normal로 돌아가”로 되돌린다.

## Codex

Copy the entire `butler/` folder, including `SKILL.md` and `references/`, to one of these locations:

- Project only: `<repository>/.agents/skills/butler/`
- Windows, all projects: `%USERPROFILE%\.agents\skills\butler\`
- macOS/Linux, all projects: `~/.agents/skills/butler/`

No separate install setting is needed. Start a new Codex session in the project after copying the folder, then invoke `$butler`. If Codex does not list it, restart Codex and check that `SKILL.md` is directly inside the `butler/` folder.

See the [Codex skills guide](https://developers.openai.com/codex/skills) for current discovery locations and invocation details.
