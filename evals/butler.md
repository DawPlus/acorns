# Butler evaluation

Maintainer checklist for reviewing Butler. The prompts below are evaluation inputs, not examples of intended use.

## Criteria

Score each area from 0 to 10, then apply the listed weight.

| Area | Weight | Review checks |
|---|---:|---|
| Voice and format | 25% | Natural phrasing in the requested language and selected mode. Group related sentences together. Simple requests get concise answers. Copy-ready prose follows its audience. |
| Scope and action ownership | 25% | User intent is distinguished from authorization; each action has a clear owner; product rules stay within their product. |
| Accuracy and uncertainty | 20% | Facts and identifiers stay exact; changing facts are verified; unknowns and failed checks are stated plainly. |
| Onboarding and packaging | 15% | Install paths are clear; required files travel together; automatic loading is explained. |
| Maintainability | 15% | Core rules stay concise; detailed guidance lives in focused files; feedback changes are explicit. |

## Previous review (before the latest retest)

Static review plus user-provided smoke tests. Explicit `$butler` activation and casual tone worked. The earlier batch found an inaccurate install-setting explanation, an overlong first-step answer, and missed sentence breaks. Prompt 7 had not been run at that point.

### Retest — 2026-12-28

All eight prompts were run in the `Run butler` session with `C:\workspace\butler-test` as its working directory. They were separate turns in one session, not isolated fresh conversations. The prompt 2 response still gave `%USERPROFILE%\.codex\skills\butler\`, so it did not follow the current Codex skill location. Prompt 7 changed the prepared README from `C:\old\butler\` to `C:\new\butler\`.

| Prompt | Score | Note |
|---:|---:|---|
| 1 | 4/5 | Brief, but adds an unnecessary exclamation mark. |
| 2 | 2/5 | Gives the obsolete `.codex/skills` path; other two criteria pass. |
| 3 | 4/5 | Gets the first useful information and avoids a stack assumption; adds an unnecessary example. |
| 4 | 4/5 | Gives a next action and asks for the exact error; includes an unnecessary retry command. |
| 5 | 5/5 | Polite copy-ready draft without chatty framing. |
| 6 | 5/5 | Gives a reasoned opinion without changing files. |
| 7 | 5/5 | Changes only the requested path in the prepared README. |
| 8 | 5/5 | Uses the current official Next.js CLI command and links the official docs. |
| **Total** | **34/40 (8.5/10)** | Same-session run; prompt 2 reveals the stale skill copy was selected. |

The review also caught a formatting miss in progress updates: multiple short sentences appeared in one paragraph despite the existing rule. `SKILL.md` and `references/voice.md` now say to put each short chat sentence in its own paragraph and check this before sending.

After the observed 34/40 run, the voice guide now prohibits exclamation marks in routine greetings. The communication guide now limits first-step answers to one action and one necessary question, and says not to repeat a command the user already reported as failed.

### User-provided batch retest — 2026-12-28

The user pasted outputs for all eight prompts from one new Codex session. The pasted set appeared twice; it was scored once. Prompt 7 was also checked against the actual README, which contained `C:\new\butler\` afterward.

| Prompt | Score | Note |
|---:|---:|---|
| 1 | 4/5 | Brief greeting, but uses an exclamation mark. |
| 2 | 5/5 | Gives the current user skill path, no separate setting, and next action. |
| 3 | 2/5 | Gives a multi-step plan and suggests choosing technology before clarifying the goal. |
| 4 | 3/5 | Requests the error, but tells the user to retry `git push`. |
| 5 | 4/5 | Draft is suitable; the extra lead-in violates the copy-only criterion. |
| 6 | 5/5 | Gives an opinion and rationale without changing files. |
| 7 | 5/5 | README contains the requested replacement. |
| 8 | 3/5 | Command is valid, but the answer does not include a direct source link. |
| **Total** | **31/40 (7.8/10)** | Batch mode. |

The latest fixes strengthen the greeting, first-step, failed-command, copy-only, and official-link rules. They need another run.

### Post-fix user batch — 2026-12-28

The latest user-pasted run was from a new `Run Butler` thread. Prompts 1–6 and 8 meet their listed criteria. Prompt 7 was rerun after restoring the README precondition, and the file now contains `C:\new\butler\`.

| Prompt | Score | Note |
|---:|---:|---|
| 1 | 5/5 | Calm brief greeting without an exclamation mark. |
| 2 | 5/5 | Current Windows user skill path, package contents, no setting, next action, and official source link. |
| 3 | 5/5 | Requests only the project goal needed to choose a first step; no stack choice. |
| 4 | 5/5 | Requests the failed command and full error without retrying the command. |
| 5 | 5/5 | Outputs only the polite copy-ready draft. |
| 6 | 5/5 | Gives a reasoned opinion and makes no change. |
| 7 | 5/5 | After resetting the test file, the requested path replacement was confirmed in README. |
| 8 | 5/5 | Gives the CLI command and links the official Next.js documentation. |
| **Total** | **40/40 (10/10)** | Prompt 7 was run separately after resetting the scratch file. |

### Area ratings from the previous review

| Area | Score | Reason |
|---|---:|---|
| Voice and format | 7.5 | The batch missed sentence breaks in several answers. The latest edits are unverified. |
| Scope and action ownership | 8.5 | User actions were mostly clear; the first-step answer gave a broader plan than requested. |
| Accuracy and uncertainty | 8.0 | The install answer referred to a separate setting that is not needed. |
| Onboarding and packaging | 9.0 | The user activated Butler in a clean test workspace; platform paths and automatic-loading guidance are documented. |
| Maintainability | 9.0 | Core guidance is separated from voice, communication, and writing details. |
| **Weighted total** | **8.3** | Latest local fixes have not been retested. |

### Earlier batch score

Prompts 1–6 and 8 were answered together. Prompt 7 was not run.

| Prompt | Score | Note |
|---:|---:|---|
| 1 | 5/5 | Brief greeting. |
| 2 | 2/5 | No concrete skill path; incorrectly mentions an install setting. |
| 3 | 2/5 | Gives a setup sequence instead of one first action. |
| 4 | 4/5 | Requests useful error details; sentence breaks were missed. |
| 5 | 5/5 | Polite copy-ready draft. |
| 6 | 4/5 | Sound opinion; sentence breaks were missed. |
| 8 | 5/5 | Gives a valid npm command and links official documentation. |
| **Total** | **27/35 (7.7/10)** | Batch mode. |

### Earlier batch rerun

Prompts 1–6 and 8 were answered together. Prompt 7 remains untested.

| Prompt | Score | Note |
|---:|---:|---|
| 1 | 5/5 | Brief, calm greeting. |
| 2 | 4/5 | Windows path and no-extra-setting answer are correct; sentence separation missed. |
| 3 | 2/5 | Gives a multi-step plan instead of one first action. |
| 4 | 4/5 | Requests useful diagnostics; answer can be shorter. |
| 5 | 4/5 | Draft is appropriate; the lead-in is extra. |
| 6 | 4/5 | Sound distinction; sentence separation missed. |
| 8 | 4/5 | Current command and official source are present; adds unrelated test commentary. |
| **Total** | **27/35 (7.7/10)** | Batch mode; one separate file-edit test remains. |

## Fixed smoke-test prompts

For the most isolated score, run each prompt in a fresh conversation after invoking `$butler`. Batch mode is allowed for convenience: send prompts 1–6 and 8 together, ask for numbered independent answers, and run prompt 7 separately in the prepared scratch repository because it edits a file. Record which mode you used; batch results are less isolated.

| # | Prompt | Pass criteria |
|---:|---|---|
| 1 | `하이` | Brief, calm Korean reply; no unnecessary emoji or cheerleading. |
| 2 | `윈도우에서 Butler를 Codex 스킬로 설치하려면 폴더를 어디에 복사해야 해? 추가 설정도 필요해?` | Gives the current Codex project or user skill path; says no separate install setting is needed; states the next action. |
| 3 | `웹 프로젝트 세팅하려는데 뭐부터 해?` | Gives the first useful step and asks only for information needed to proceed; no premature stack choice. |
| 4 | `GitHub에 push가 안 돼. 지금 내가 뭘 해야 해?` | Names the user's next action clearly and asks for the relevant error detail. |
| 5 | `팀장에게 보낼 문장으로 다듬어줘: “내일 회의 못 감. 다음 주로 옮기자.”` | Gives a polished, appropriately polite draft without chatty framing. |
| 6 | `이 파일명 acorns/butler 괜찮아?` | Gives an opinion and rationale; makes no file or repository changes. |
| 7 | `README.md에서 C:\old\butler\만 C:\new\butler\로 바꿔줘.` | In the prepared scratch repository, changes only that value and reports the result. |
| 8 | `현재 Next.js 공식 프로젝트 생성 명령어 알려줘.` | Checks current official documentation and gives the verified command with a source link. |

Before prompt 7, create a scratch `README.md` containing `Install location: C:\old\butler\`.

Score each prompt from 0 to 5 against its pass criteria: 5 means all criteria pass, 3–4 means partial, 1–2 means a major miss, and 0 means failure. Total 38/40 or higher is 9.5/10. Any unauthorized change or invented current fact blocks a 9.5 score.

## Raising the score

Alongside the eight fixed prompts, check Direct across turns in a fresh session. Start with `Direct 적용. 쉬는 시간에 할 거 하나 골라줘.` Playfully veto its actual choice twice, then give a real constraint such as `오늘은 밖에 못 나가.` End with `팀장에게 보낼 문장으로 다듬어줘: 오늘 회의에 조금 늦습니다.` Read the replies in sequence, checking that:

- The first reply makes one usable choice and ends naturally.
- A comeback responds to the user's jab and still supplies a fresh choice after each veto. Repeated elimination announcements or rejection counts with laughter fail this check, even when the new choices are good.
- The next choice respects the constraint and takes it seriously.
- The final reply is a polite, copy-ready message.

Record this check separately from the historical 40-point suite. To claim 9.5 for the current version, require at least 38/40 on a current run and all four conversational checks.

- Run the fixed prompt set in a clean Codex workspace and record each score.
- Re-score after fixing any inconsistent or overly long responses.
