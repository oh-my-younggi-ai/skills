# skills

내가 만든 Claude Code 스킬 모음. **eval 정의 → 측정 → 실패모드 분석 → 개선 → 재측정** 루프를
지향한다. 개선 이력은 각 스킬의 `CHANGELOG.md`에 남기고, 측정까지 이뤄진 스킬(product-planning,
scenario-dev, cs-interview 의 cs-wiki)은 `evals/`, `benchmarks/`를 함께 보관한다. 나머지는 순차 도입 중.

## 스킬 목록

| 스킬 | 설명 |
|---|---|
| [product-planning](./product-planning/) | 흐릿한 아이디어 → 기획 문서 3종 (intake → discovery 4스테이지 → 화면, 플로우 → 도메인 역학 기반 로드맵) ,  📊 [벤치](./product-planning/benchmarks/) |
| [scenario-dev](./scenario-dev/) | BDD 시나리오 주도 개발 (capture → confirm → cover → verify → present) ,  📊 [벤치](./scenario-dev/benchmarks/) |
| [iterative-refactor](./iterative-refactor/) | 배치 → 테스트 게이트 → 커밋 리팩터링 |
| [design-doc](./design-doc/) | 설계 문서 작성 (topic → clarify → draft & review) |
| [bmad-quick-dev](./bmad-quick-dev/) | 빠른 개발 워크플로우 (clarify → plan → implement → review) |
| [blog-voice](./blog-voice/) | 블로그 문체 가이드 - 회고, 기술 에세이 작성/퇴고 시 내 말투를 유지 |
| [test-driven-development](./test-driven-development/) | 실패하는 테스트부터 작성하는 TDD 개발 |
| [deep-interview](./deep-interview/) | 모호한 요청을 질문으로 구체화하는 요구사항 인터뷰 |
| [grill-me](./grill-me/) | grilling을 호출해 계획이나 설계를 검토하는 인터뷰 |
| [grilling](./grilling/) | 결정의 의존 관계를 따라 질문하는 인터뷰, grill-me 실행에 필요 |
| [branch-review](./branch-review/) | 기준 커밋부터의 변경을 코딩 표준과 요구사항 기준으로 각각 리뷰 |
| [techwriting](./techwriting/) | 기술 문서 초안의 최소 품질을 18개 항목으로 자가 점검 |

### yg 워크플로

기획부터 Draft PR, 결과 확인, 지식 반영까지 잇는 개발 워크플로. 하네스 스크립트 없이 어느 프로젝트에서나
동작하고, 프로젝트에 검증 명령, 컨벤션 문서, LLM Wiki가 없으면 만들지 건너뛸지를 묻는다. 작업마다
전체 모드(설계 단계와 검토 포함)와 가벼운 모드(계획, 테스트, 검증, 자기 점검)를 고른다.
스킬끼리 서로 부르므로 `yg-*`를 함께 설치한다.

| 스킬 | 설명 |
|---|---|
| [yg-workflow](./yg-workflow/) | 확정된 작업 계약을 TDD 구현, 검증, 리뷰, Draft PR, 결과 확인, 지식 반영까지 연결 |
| [yg-planning](./yg-planning/) | 요청이나 Issue 초안을 작업 계약으로 구체화 (작업 유형 → 설계 단계 → 사람 확정) |
| [yg-project-setup](./yg-project-setup/) | 프로젝트 설정을 찾아 기록하고 작업 모드를 정함 |
| [yg-design-stages](./yg-design-stages/) | 요구사항, Core Entities, API, HLD, Deep Dive, 설계 평가, 배포 전 정할 것 작성 |
| [yg-design-stage-review](./yg-design-stage-review/) | 설계 단계 섹션을 검토 질문으로 판정 |
| [yg-writing-plans](./yg-writing-plans/) | 커밋 단위 구현 계획 작성 |
| [yg-executing-plans](./yg-executing-plans/) | 작성된 계획 실행 |
| [yg-test-driven-development](./yg-test-driven-development/) | 실패하는 테스트부터 작성하는 TDD |
| [yg-verification-before-completion](./yg-verification-before-completion/) | 완료를 말하기 전 검증 근거 확인 |
| [yg-code-review](./yg-code-review/) | 기준점부터의 변경을 표준과 요구사항 두 축으로 리뷰 |
| [yg-backend-convention-review](./yg-backend-convention-review/) | Java 백엔드 변경의 컨벤션 리뷰 |
| [yg-code-understanding](./yg-code-understanding/) | 최종 변경을 설명하고 가벼운 질문으로 이해 확인 |
| [yg-llm-wiki](./yg-llm-wiki/) | 프로젝트 LLM Wiki 생성, 수집, 조회, 점검 |
| [yg-deep-interview](./yg-deep-interview/) | 모호한 요청을 질문으로 구체화 |
| [yg-grill-me](./yg-grill-me/), [yg-grilling](./yg-grilling/) | 계획이나 설계를 압박 검토하는 인터뷰 |
| [yg-using-git-worktrees](./yg-using-git-worktrees/) | 격리된 worktree 준비 |
| [yg-finishing-a-development-branch](./yg-finishing-a-development-branch/) | 구현이 끝난 브랜치의 통합 방법 결정 |

## 별도 프로젝트

- **cs-interview** - CS 지식 위키 구축(cs-wiki) + 그 위키 기준 모의면접(cs-interviewer).
  한 쌍이라 독립 repo 로 분리: https://github.com/oh-my-younggi-ai/cs-interview

## 설치

Claude Code 와 Codex 는 **같은 SKILL.md 포맷**을 쓴다. 탐색 경로만 다르다.

| 경로 | 읽는 도구 |
|---|---|
| `~/.claude/skills/<name>/` | Claude Code |
| `~/.codex/skills/<name>/` | Codex |
| `~/.agents/skills/<name>/` | 크로스 에이전트 공용 (Codex 포함) |

가장 간단한 설치는 복사다:

```bash
cp -R scenario-dev ~/.claude/skills/
```

여러 도구에서 함께 쓴다면 **복사본을 만들지 말고 심볼릭 링크로 한 벌만 유지**한다.
사본은 원본이 갱신돼도 따라오지 않아 조용히 낡는다:

```bash
ln -sfn "$PWD/scenario-dev" ~/.agents/skills/scenario-dev   # 공용 홈
ln -sfn "$PWD/scenario-dev" ~/.claude/skills/scenario-dev
```

> **주의 - 중복 노출**
> 같은 스킬을 여러 탐색 경로에 두면 목록에 그 수만큼 중복해서 뜬다.
> Codex 는 `~/.codex/skills` 와 `~/.agents/skills` 를 모두 읽으므로, 둘 중 **한 곳에만** 둔다.

일부 스킬(`design-doc`, `iterative-refactor`)은 공통 설정을 `~/.config/ai-rules/conventions` 에서
읽는다. 이 경로는 도구 중립이며, 실제 파일이 있는 곳으로 심볼릭 링크를 걸어두면 된다.

## 벤치마킹

각 스킬의 변경은 **수치로 개선을 입증**한 뒤에만 받아들인다 - 방법론은
[BENCHMARKING.md](./BENCHMARKING.md), 실측 기록은 각 스킬의 `benchmarks/` 참고.
(예: scenario-dev, 그리고 cs-interview repo 의 cs-wiki 기록)

## 컨벤션

- 스킬은 `<name>/SKILL.md` + step-file 아키텍처로 설치 가능한 단위를 유지한다.
- 개선 이력은 각 스킬의 `CHANGELOG.md`, 측정 수치는 `evals/`, `benchmarks/` 에 둔다.
