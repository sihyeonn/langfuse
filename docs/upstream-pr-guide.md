# upstream(langfuse/langfuse) 에 이슈·PR 을 올리는 방법

- 작성일: 2026-12-02
- 용도: `langfuse/langfuse` 에 외부 기여자로 이슈·PR 을 올릴 때 보는 개인 메모. 이 fork(`sihyeonn/langfuse`)의 `docs/upstream-pr-guide` 브랜치에만 둔다.
- 기준 시점: upstream main `896d83e7f` (2026-12-01). 봇·CI 구성은 자주 바뀌므로 올리기 전에 한 번 다시 확인한다.

## 1. 왜 이 문서가 필요한가

2026-11-25 ~ 12-01 에 AI Gateway 버그 이슈 3건을 올리고 각각 수정 PR 을 함께 올렸다. 이슈는 3건 모두 버그로 인정돼 고쳐졌지만, 내 PR 은 하나도 머지되지 않았다. 모두 메인테이너가 Cursor 에이전트로 만든 자체 PR 로 대체됐고, 크레딧(co-author)도 붙지 않았다.

| 이슈 | 내 PR | 대체한 PR | 내 PR 이 먼저 열려 있던 시간 |
| --- | --- | --- | --- |
| #20832 키 필터 | #20834 | #20835 | 3분 (사실상 동시 작업) |
| #20837 MultiSelect | #20839 | #20860 (설계가 다른 재작성) | 약 2시간 25분 |
| #21203 거절 요청 원문 기록 | #21204 | #21233 (테스트 외 로직 동일) | 약 6시간 20분 |

외부 PR 이 아예 안 받아지는 저장소는 아니다. 2026-09 ~ 11 기준 외부 기여자 PR 은 약 45건 머지, 약 143건 미머지였고(작성자 소속은 프로필과 PR 수로 추정한 값), 머지된 것 중 절반가량은 이슈를 연 사람이 자기 PR 로 고친 경우였다. 다만 머지되는 쪽은 redis, SSO, 검색 이스케이프처럼 팀이 지금 집중하지 않는 영역의 작은 수정이 대부분이다. AI Gateway 처럼 핵심 팀이 매일 설계를 바꾸는 영역은 대체될 확률이 높다고 보고 움직인다.

## 2. upstream 쪽에서 실제로 일어나는 일

- 이슈를 올리면 1초 안에 `linear-code[bot]` 이 라벨을 붙이고 담당자를 배정한다. 이슈가 Linear 로 동기화되고, 담당자가 Cursor 에이전트에 넘기는 흐름이다. 대체 PR 의 커밋 작성자는 `cursoragent, <담당자>` 로 찍힌다.
- 에이전트를 돌리기 전에 이슈에 연결된 외부 PR 을 확인하는 단계가 없다. 저장소의 에이전트 지침(`.agents/AGENTS.md`, git-workflow, cursor-agents-workflow 스킬)에도 그런 규칙은 없다.
- fork PR 은 메인테이너 승인 전까지 CI 가 돌지 않는다. CI/CD, CodeQL, Semgrep, 프리뷰 빌드 등 대부분이 `action_required` 로 멈춘다. Claude 자동 리뷰도 fork 에서는 꺼져 있고, `ai-review-gate` 는 Cursor Bugbot 결과나 사람 승인을 기다린다. 메인테이너 입장에서는 외부 PR 을 리뷰하는 것보다 에이전트를 돌리는 쪽이 싸다.
- 이슈 품질이 높을수록 대체되기 쉽다. 파일·함수·재현 절차까지 적힌 이슈는 그대로 에이전트 입력이 된다. 그렇다고 이슈를 대충 쓰자는 뜻은 아니고, 아래 절차로 내 PR 을 먼저 보게 만드는 것이 목표다.
- `CONTRIBUTING.md` 는 "significant changes" 전에 이슈에서 먼저 논의하라고 하고, 논의 없는 변경은 거절될 수 있다고 적는다.

## 3. 올리기 전

- 로컬 기준이 upstream 최신인지 확인한다. 이 클론은 `origin` 이 fork 라서 `origin/main` 이 멈춰 있을 수 있다. `git fetch https://github.com/langfuse/langfuse.git main` 후 `FETCH_HEAD` 기준으로 작업한다.
- 같은 문제를 다루는 열린 이슈·PR 이 있는지 검색한다. 이미 머지된 수정과 겹치지 않는지 `git log FETCH_HEAD -S <함수명>` 으로도 본다.
- 보안·프라이버시 성격의 버그(예: 마스킹돼야 할 값이 저장됨)는 공개 이슈 대신 `security@langfuse.com` 으로 먼저 보낸다. #21203 은 공개 이슈로 올렸고 `security` 라벨이 붙었다.
- 업무 맥락이 섞이지 않게 한다. 내부 호스트명, 내부 티켓 번호, 내부 모델 서빙 주소 대신 `vllm.example.com` 같은 예시를 쓴다.

## 4. 이슈 작성

- `.github/ISSUE_TEMPLATE/bug_report.yml` 의 항목 순서를 그대로 따른다: Describe the bug / Steps to reproduce / Cloud or self-hosted / version(`main at <sha>`) / Additional information / Are you interested in contributing.
- 재현 절차는 메인테이너가 그대로 따라 했을 때 재현되는지 코드로 확인한다. #21307 초안의 재현 4단계는 API 포맷 필터가 조건부로만 나타난다는 걸 놓쳐서 리뷰에서 고쳤다. 가능하면 `pnpm run seed -- <scenario>` 로 재현 데이터를 만드는 절차를 쓴다.
- 영향 범위를 과장하지 않는다. 화면 표시만 틀리는지, 저장·라우팅까지 틀리는지 호출 경로를 따라가 확인하고 그만큼만 쓴다.
- 접근 방식에 트레이드오프가 있으면 이슈에서 먼저 묻는다. 마지막 항목은 예를 들어 이렇게 쓴다.

```
Yes. I have a fix ready in #<PR>. Happy to change the approach, or to close it if you would rather fix this yourselves.
```

## 5. PR 작성

- fork 의 브랜치에서 upstream `main` 으로 연다. 이슈를 올린 직후 바로 연다. 배정과 에이전트 작업은 이슈 생성 직후 시작되므로 늦을수록 겹친다.
- 제목은 conventional commits(`fix(ai-gateway): ...`), 본문 첫 줄에 `Fixes #<issue>` 를 쓴다. PR 템플릿(What does this PR do / Type of change / Mandatory Tasks)을 유지한다.
- 커밋은 하나로 정리하고 `Signed-off-by` 를 붙인다. `Co-Authored-By: Claude` 같은 AI 표기와 "Generated with ..." 문구는 넣지 않는다. #17876 에서는 외부 기여자가 이 트레일러 때문에 CLA 체크가 pending 에 머문다고 의심했고, PR 은 "CLA cannot be signed" 로 닫혔다.
- 테스트는 upstream `AGENTS.md` 규칙대로 한다. 수정 전에 실패하는 테스트 하나를 먼저 쓰고, 수정 없이 실패하는 것을 직접 확인한 뒤 남긴다. 수정 없이도 통과하는 테스트는 리뷰 봇이 지적한다. 같은 폴더 형제 테스트의 관례(`// @vitest-environment node`, `@/src/...` 절대 경로 import)를 따른다.
- 권한 경계를 점검한다. `gateway:read` 처럼 낮은 권한으로 열린 API 응답에 필드를 더하면, 그전까지 admin 에게만 보이던 값(예: 연결 base URL)이 새로 노출된다. #20920 은 URL 대신 서버에서 계산한 불리언(`customBaseUrl`)을 내려주는 방식으로 바꿨다.
- 검증 결과는 요약 줄 그대로 PR 본문에 적는다. 로컬에서 못 돌린 테스트(예: Postgres 가 필요한 servertest)는 못 돌렸다고 쓰고 CI 에 맡긴다고 적는다.

### 로컬 검증 명령과 주의점

```sh
pnpm --filter web run test-client <file>          # client 테스트
pnpm --filter web run test <file>                 # server 테스트 (DB 필요)
pnpm exec turbo run lint --filter=web --force     # Tasks 와 Cached 줄을 같이 본다
pnpm --filter=shared run db:generate && pnpm --filter=shared run build
pnpm --filter=web run typecheck
pnpm exec knip
pnpm run format:check
```

- upstream 은 node 24, pnpm 12.23.0 을 요구한다. 기본 node 가 다르면 pre-commit hook 이 실패한다.
- `896d83e7f` 기준 web lint 는 변경과 무관한 `boundaries(dependencies)` 오류 272건으로 실패한다. 내 변경 전후로 건수가 같은지, 내가 바꾼 파일이 오류 목록에 없는지 확인하고 그 사실을 PR 에 적는다.

## 6. 올린 뒤

- 이슈에서 배정된 담당자를 mention 해 PR 리뷰를 직접 부탁한다. 요청은 하나만 담는다.

```
@<assignee> #<PR> already implements the fix on current main, so this one may not need a separate PR from your side. Could you take a look at it?
```

- 대체됐으면 내 PR 은 `Superseded by #<PR>, which fixed #<issue>. Closing.` 한 줄을 달고 닫는다. 열어 두면 리뷰 대기열만 차지한다.
- 대체 PR 이 내 구현과 거의 같으면, 머지된 그 PR 에 다음부터 co-author 를 넣어 달라고 정중하게 부탁한다. 선례가 있다: #17134 는 메인테이너가 외부 기여자를 co-author 로 넣었고, #19666 은 외부 기여자 PR 에 메인테이너가 co-author 로 합류해 머지했다. squash 머지된 커밋에는 나중에 co-author 를 추가할 수 없으므로 "다음부터" 로 부탁한다.
- 몇 주 동안 반응이 없으면 Discussion 에 외부 기여 경로를 묻는다. Discussion #15253 에서 외부 기여자가 3개월 무응답을 지적한 뒤에야 메인테이너가 답한 사례가 있다.

## 7. 기록

| 날짜 | 이슈 | PR | 결과 |
| --- | --- | --- | --- |
| 2026-11-25 | #20832 | #20834 | #20835 로 대체, 직접 닫음 |
| 2026-11-25 | #20837 | #20839 | #20860 으로 대체, 2026-12-02 댓글 달고 닫음 |
| 2026-11-26 | (이슈 없이 PR) | #20920 | 2026-12-02 #21307 을 열고 upstream main 기준으로 다시 써 리뷰 요청 |
| 2026-12-01 | #21203 | #21204 | #21233 으로 대체, 2026-12-02 닫고 #21233 에 co-author 요청 |

새로 올릴 때마다 이 표에 한 줄씩 더한다.
