---
type: meta
---

## 규칙

- 고친 뒤 확인: `claude plugin validate ./session-topic`, `claude plugin test ./session-topic`, `tsc -p session-topic` (Claude Code가 mod를 한 번 불러 `session-topic/.claude-plugin/types/`를 만든 뒤). 한 세션에서 돌려 보기: `claude --plugin-dir ./session-topic`.
- `install.sh`와 플러그인 설치를 함께 쓰지 않음.

## 목록

- `session-topic/`: mod (`hooks/`: 주제를 만들고 보이는 모듈, `tests/`, `tsconfig.json`).
- `install.sh`: 이 mod의 로컬 사본을 모든 세션에서 돌게 함 (`~/.claude/mods/`에 복사하고 `CLAUDE_CODE_PLUGIN_DIRS`에 더함).
- `README.md`, `LICENSE`.
