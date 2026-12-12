---
type: meta
---

claude-session-topic에서 AI가 지킬 것과 목록. 사람이 읽는 설명: `README.md`.

- 고친 뒤 확인: `claude plugin validate ./session-topic` (manifest, hooks, 모듈이 부르는 것), `claude plugin test ./session-topic` (테스트), `tsc -p session-topic` (타입. Claude Code가 mod를 한 번 불러 `session-topic/.claude-plugin/types/`를 만든 뒤).
    - 한 세션에서 돌려 보기: `claude --plugin-dir ./session-topic`.
- 값(`RECENT_MESSAGES`, `CLIP_CHARS`, `MAX_LABEL_CHARS`, `RECENT_ROWS`, `SYSTEM`, 모델, `DEFAULT_PREFIX`)은 `session-topic/hooks/register.tsx` 맨 위. 바꾸면 README 「Changing the code」의 표를 맞춤.
- 새로 고치는 때(`prompt.submit`, 답이 끝날 때)를 바꾸면 그 테스트도 함께 바꿈.
- `install.sh`(세션마다 로컬 사본)와 플러그인 설치를 함께 쓰지 않음: 요청이 둘씩 나감.
- 동작을 바꾸면 README의 그 설명(새로 고치는 때, 비용과 개인정보, 알려진 한계)을 맞춤.

목록:

- `session-topic/`: mod (`hooks/`: 주제를 만들고 보이는 모듈, `tests/`, `tsconfig.json`).
- `install.sh`: 이 mod의 로컬 사본을 모든 세션에서 돌게 함 (`~/.claude/mods/`에 복사하고 `CLAUDE_CODE_PLUGIN_DIRS`에 더함).
- `README.md`, `LICENSE`.
