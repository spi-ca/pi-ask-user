# 개발 안내

## 도구와 타입 경로

이 패키지는 `package.json`의 `engines.bun`에 선언된 Bun `>=1.4.2`를 사용합니다. 특정 Bun 버전에 고정하지 않으며 CI는 최신 안정 버전을 사용합니다. Pi 타입은 devDependency `@earendil-works/pi-coding-agent`와 `@earendil-works/pi-tui`의 `node_modules` 설치본에서 해석되며, host 인수 검증 테스트는 명시적 devDependency `@earendil-works/pi-ai`의 validator를 사용합니다. Pi 개발 의존성과 locked baseline은 exact `1.5.1`이며 current compatibility CI는 별도로 exact `1.10.0`을 검사합니다. optional peer dependency는 `*`이므로 소비자의 Pi 최소 버전을 메타데이터로 강제하지 않지만, 이전 버전 지원을 보증하지 않습니다. `pi-schema`를 포함한 전체 여덟 Pi runtime package를 `overrides`로 exact `1.5.1`에 고정해 transitive range drift를 막습니다. Pi 1.2 runtime에서 제거된 `chord`는 현재 graph에 넣지 않습니다.

```bash
bun install --frozen-lockfile
bun run lint
bun run lint:fix
bun run check
bun run test
bun run ci
bun pm pack --dry-run
```

`ci`는 Biome lint, 타입 검사, 테스트를 순서대로 실행하며, 변경을 검증된 것으로 취급하기 전에 반드시 통과해야 합니다. `lint:fix`는 Biome이 안전하게 고칠 수 있는 형식을 적용합니다. `pack --dry-run`은 배포하지 않고 패키지 포함 파일을 확인합니다.

## 프로젝트 구조

```text
index.ts                — 안정적인 Pi 확장 진입점, package.json의 pi.extensions가 참조
ui.ts                   — 다른 확장용 공개 설문 UI 경로, 등록·presence 부작용 없음
src/types.ts            — 질문·옵션·답변·취소 사유·결과의 공유 값 타입
src/questions.ts        — typebox 파라미터 스키마와 신뢰할 수 없는 입력 정규화
src/sanitize.ts         — 모델 제공 표시 문자열과 사용자 입력의 안전 처리·길이 제한
src/state.ts            — 탭·커서·필터·다중 선택·답변·오류·단발 확정 상태 머신
src/render.ts           — 폭 계산, 뷰포트, 매달린 들여쓰기, 옵션·요약 문자열의 순수 포매팅
src/keys.ts             — Pi 키 바인딩 해석과 기본값 대체
src/component.ts        — 상태 머신을 Pi TUI에 연결하는 키 처리·편집기·테마 렌더링
src/presence.ts         — 선택적 process-local presence producer
src/result.ts           — 간결한 도구 출력 스키마와 details에서 분리된 답변 스냅샷
src/tool.ts             — ask_user 도구 등록, 결과 형성, 취소 처리
test/questions.test.ts  — 정규화, 기본값·범위·크기 제한, 오류 메시지, 선택된 스키마 제약 테스트
test/sanitize.test.ts   — 표시 문자열 정제와 code-point 절단 테스트
test/state.test.ts      — 탭·커서·필터·다중 선택·자유 입력·단발 확정 상태 전이 테스트
test/render.test.ts     — 폭 경계, 뷰포트, 들여쓰기, 옵션·요약·도움말 문자열 테스트
test/keys.test.ts       — 사용자 키 바인딩, 표시 레이블, fallback 테스트
test/component.test.ts  — 실제 pi-tui 편집기와 fake TUI/theme으로 키 입력부터 렌더 출력까지 검증
test/presence.test.ts   — shared consumer fanout으로 ask-user projection lifecycle, 실패 격리, 개인정보 canary 테스트
test/result.test.ts     — 답변 variant별 출력 스키마, code-point·배열·index 상한, 스냅샷 테스트
test/tool.test.ts       — 오류 결과, 결과 텍스트, 호출 라벨 포매팅 테스트
test/entrypoint.test.ts — 등록·출력 스키마, host 인수 변환·검증, mutation 격리·presence 비노출, 호스트 대화상자 스택·blocked·취소, 렌더러 테스트
test/helpers/           — fake theme·fake TUI, 정규화 기본값 질문 factory(`question.ts`), shared consumer/event-bus test helper
docs/                   — 주제별 문서
```

루트 `index.ts`는 그대로 둡니다. `package.json`의 `pi.extensions`가 이 파일을 확장 진입점으로 참조하기 때문입니다. `exports`의 `.`도 이 파일을 가리키며 `./ui`만 별도 공개 컴포넌트 경로입니다. `src/*`는 내부 구현이므로 다른 패키지에서 직접 참조하지 않습니다. [`ui.md`](ui.md)에 반환값과 제출 가드 사용법을 설명합니다. `src/`는 하위 디렉터리 없이 평면 구조이며 각 모듈이 타입·검증·상태·포매팅·렌더링·presence·도구 등록 중 하나의 책임만 갖습니다.

의존 방향은 `types`·`sanitize` → `questions` → `render` → `state` → `component` → `tool` → `index`이며, `result`는 `questions`·`sanitize`·`types`에 의존하고 `tool`에서만 사용하며 `keys`는 `component`만, `presence`는 `tool`만 사용합니다. `questions`, `sanitize`, `render`, `state`는 실제 터미널 없이 검증할 수 있습니다. `render`는 ANSI 폭 계산을 위해 `pi-tui` 유틸리티를 사용하지만 TUI 컴포넌트를 만들지 않습니다.

## 변경 불변 조건

- 신뢰할 수 없는 도구 인수는 UI를 열기 전에 `normalizeQuestions`에서 검증합니다. 오류는 예외가 아니라 문자열로 반환하고 취소된 결과로 보고합니다.
- 모델이 제공한 표시 문자열은 `normalizeQuestions`에서 정제하며, 그 아래 단계는 이를 다시 검사하지 않습니다. 다만 정규화 전 도구 호출 줄과 정규화된 `details`가 없는 결과 텍스트는 `src/tool.ts`에서 직접 정제합니다.
- 답변 의미는 `src/state.ts`에만 둡니다. `src/component.ts`는 키를 상태 전이로 옮기고 스냅샷을 그리는 역할만 합니다.
- 필터 중에도 답변은 보이는 행이 아니라 원래 옵션 위치로 식별합니다. 필터·뷰포트·숫자 조작을 바꿔도 선택의 `index`와 값이 달라지면 안 됩니다.
- 다중 선택의 자유 입력 추가분은 하나의 선택으로 계산합니다. 최소·최대 범위 검사, 카운터, 확정 답변이 모두 같은 계산을 써야 합니다.
- 확정은 단발입니다. `submit`이 여러 번 호출되어도 결과 콜백은 한 번만 실행되어야 합니다. 선택적 동기식 `canSubmit`은 취소가 아닌 제출 직전 상태 머신에서 실행하며, 거부하면 답변과 UI가 살아 있어야 합니다. 취소에는 적용하지 않습니다.
- 취소는 순서에 의존하지 않아야 합니다. abort가 컴포넌트 mount 전에 도착해도 취소로 수렴해야 하고, 컴포넌트는 그대로 반환해 host가 정리할 수 있어야 합니다.
- `id`는 공백 제거 후 비교·저장합니다. 다른 사용자 제공 문자열은 자동으로 `trim`하지 않습니다. 예외는 저장 시점의 자유 입력 답변입니다.
- 렌더 결과는 요청한 폭을 넘지 않아야 합니다. 새 표시 문자열을 추가하면 `wrapLines`/`wrapLinesWithPrefix`를 통과시킵니다. 옵션 뷰포트는 터미널 높이에서 3–10행으로 계산합니다.
- 렌더 캐시는 폭·상태 revision·터미널 행 수를 함께 키로 씁니다. 렌더 라인, 옵션/탭 hit region, editor region은 반드시 같은 generation에서 만들고 invalidate 시 함께 폐기합니다. 새 상태를 추가하면 변경 시 `revision`이 증가하도록 합니다.
- fullscreen mouse는 label/description과 탭의 실제 cell region만 처리합니다. 옵션 위 휠은 경계에서도 소비하고, editor region은 local 좌표로 `Editor.handleMouse`에 전달합니다. 클릭으로 편집을 벗어날 때는 editor buffer와 editing state를 함께 비웁니다.
- 사용 가능한 `KeybindingsManager`가 있으면 `tui.select.up`/`down`/`confirm`/`cancel` 바인딩이 권위 있습니다. 관리자가 바인딩하지 않은 키는 동작하지 않으며, 관리자 부재·오류와 "해당 동작에 바인딩된 키가 하나도 없는 경우"에만 기본 키로 대체합니다. 마지막 예외는 모달 프롬프트에서 확인 키가 사라져 답변이 불가능해지는 상황을 막기 위한 것이고, 이때 도움말도 대체한 키를 표시해 표시와 동작을 일치시켜야 합니다.
- 자유 입력 편집기는 `tui.select.confirm`이 아니라 `tui.input.submit`으로 제출합니다. 편집기 도움말은 실제로 제출되는 키를 표시해야 합니다.
- 편집·필터 중이 아닌 질문 화면의 `Esc`는 바인딩 설정과 무관하게 항상 설문을 취소하는 escape hatch여야 합니다.
- 라이브로 렌더링되는 필터 텍스트와 자유 입력 편집기 버퍼는 답변 기록 시점뿐 아니라 입력 시점에도 제어·bidi 문자를 제거하고 각각의 길이 제한을 적용해야 합니다. 편집기 버퍼를 다시 쓰는 것은 실제로 위험하거나 길이를 초과한 입력에만 한정합니다. `setText`는 커서를 끝으로 옮기고 undo 스냅샷을 남기므로 입력마다 호출해서는 안 됩니다.
- 다중 선택 자유 입력이 최대 개수를 넘겨 거부되면 입력을 저장하지 않고, 이전에 확정된 답변도 함께 지웁니다. 검토 탭이 사용자가 이미 벗어난 값을 제출할 수 있으면 안 됩니다.
- presence는 관찰용입니다. shared producer 생성·발행·철회·비활성화 또는 event-bus 전달 실패와 소비자 부재가 질문 실패로 이어져서는 안 됩니다. source 점유로 활성화가 실패해도 session epoch·pending 요청·token accounting을 초기화하지 않고 나중에 재시도합니다.
- shared protocol의 lifecycle·ordinal·replay·fence 규칙을 이 저장소에 구현하거나 문서로 복제하지 않습니다. ask-user의 pending projection만 유지하며, 상세 계약은 [`configuration.md`](configuration.md)의 immutable shared-document 링크를 따릅니다.
- presence payload에 질문·옵션·답변 내용을 넣지 않습니다. 새 필드를 추가하면 [`configuration.md`](configuration.md)의 개인정보 범위와 canary 테스트를 함께 갱신합니다.
- 도구의 inline `ctx.ui.custom()`은 `blocked.kind: "question"`과 고정 메시지 `Waiting for questionnaire answers`만 호스트에 전달합니다. native status의 가시성·덮임·복원·해제는 호스트가 소유하며 shared presence의 pending projection과 별개입니다. 질문·옵션·답변·취소 사유·세션 ID를 메시지에 넣지 않습니다.
- 도구는 `sequential` 실행 모드와 `model-only` 노출을 유지합니다. 동시 질문의 TUI 경합과 프로그램 경유의 중첩 질문을 막습니다.
- `structuredContent`는 질문을 제외한 `{ answers, cancelled, cancelReason? }`이며 반환 경로마다 출력 스키마를 만족해야 합니다. 기존 `content`·`details`와 `isError` 미설정 의미를 유지하고, 구조화 답변 객체·선택 배열을 `details`와 공유하지 않습니다. presence에는 이 결과를 전달하지 않습니다.

## 검증 범위

`bun run ci`는 먼저 `biome check .`로 lint를 실행한 뒤, 입력 정규화와 오류 메시지·크기 제한·기본값·선택 범위, 선택된 TypeBox 스키마 제약, 표시 문자열 정제와 code-point 절단, 탭·커서·필터·뷰포트·다중 선택·자유 입력 상태 전이, 단발 확정, 폭 경계와 들여쓰기, 옵션·요약·도움말 문자열, 키보드와 fullscreen mouse(옵션·설명·탭 click/press, 휠, editor forwarding, resize hit cache) 동작, 사용자 키 바인딩과 기본값 대체, 실제 `pi-tui` 편집기를 사용한 키 입력·렌더 출력, ask-user presence projection·실패 격리·개인정보 canary, 도구 등록 표면과 비대화형·완료·취소·abort 경로, 호출·결과 렌더러를 실행합니다. 이 목록은 실행되는 테스트의 대표 범위이며, 측정되었거나 완전한 커버리지를 뜻하지 않습니다.

### 결정론적 protocol 검증

`test/helpers/presence-consumer.ts`는 local fixture가 아니라 shared `@pi/presence` consumer handle을 실제 synchronous event-bus fanout에 연결합니다. 테스트는 consumer-first와 producer-first의 ask-user projection, concurrent pending 변화, source 점유 뒤 activation 재시도, session teardown과 stale token, throwing emitter, questionnaire 개인정보 canary를 확인합니다. entrypoint 테스트는 public tool 경유로 완료·사용자 취소·abort·동기 UI/factory 오류·비동기 거부·실행 중 session shutdown의 projection과 개인정보 canary를 확인합니다. shared parser·routing·registry와 protocol-specific lifecycle 검증은 shared package의 test suite가 소유합니다.

### 연동 경계

대부분의 테스트는 fake TUI/theme과 same-process event bus를 사용합니다. Pi 1.4.0 이상의 설치본에서는 실제 `InteractiveMode`의 대화상자 메서드를 fake TUI/editor에 연결해 확인창 취소 후 부분 답변 설문 복원, 가려진 설문 abort 시 위 대화상자 유지, inline mount 전 abort를 추가로 검증합니다. 세션·터미널을 시작하지 않고 내장 테마만 watcher 없이 초기화하며 provider·인증은 사용하지 않습니다. Pi 1.5.0 이상에서는 추가로 실제 호스트의 `validateToolArguments()`를 사용해 숫자·불리언·단일 항목 배열 변환, optional null 제거, 스키마 거부와 정규화 의미 검사를 확인합니다. native `blocked`는 실제 호스트 메서드와 가짜 status sink로 보이는 설문·덮는 확인창·복원·제출·사용자 취소·가려진 abort·mount 전 abort를 확인하며 터미널 프로토콜 자체를 실행하지 않습니다. legacy lane은 호스트 스택 테스트 세 개와 Pi 1.5.0 이상을 위한 테스트 세 개를 건너뜁니다. 호스트가 스택을 소유하며 앱 측 큐는 추가하지 않습니다. socket, CLI, polling, process 실행, persistent connection, background daemon을 구현하거나 검증하지 않습니다. 실제 환경에서는 설치된 shared consumer의 local presentation만 별도로 확인할 수 있습니다. 공유 protocol dependency는 [`github:spi-ca/pi-presence#v2-20261013-1`](https://github.com/spi-ca/pi-presence/tree/v2-20261013-1)에 정확히 고정합니다.

## 관련 문서

- [`usage.md`](usage.md) — 도구 호출 형식, 검증 규칙, 반환 형식
- [`ui.md`](ui.md) — 외부 확장용 설문 컴포넌트 공개 경로와 제출 가드
- [`configuration.md`](configuration.md) — presence 이벤트 계약과 개인정보 범위

## 문서 작성 방식

- `README.md`는 짧고 신호가 높은 진입 문서로 유지합니다.
- 자세한 동작은 주제별 문서에 둡니다.
- 전체 구현 목록보다 안정적인 개념을 우선합니다.
- 중복된 명령 목록은 최소화하고 `package.json`과 맞춥니다.
- 사람이 읽는 문서(`README.md`, `docs/*.md`)는 한국어로, 에이전트가 읽는 문서(`AGENTS.md`)는 영어로 씁니다.

## 자동 CI 호환성 매트릭스

push와 pull request CI는 provider 인증 정보나 네트워크 acceptance를 실행하지 않습니다. `bun run ci`, `bun pm pack --dry-run`, 그리고 tarball을 격리된 임시 consumer에 설치해 registration stub으로 import하는 smoke를 실행합니다. smoke는 lifecycle script를 끄고 `KIRO_API_KEY`를 제거하며 `PI_OFFLINE=1`을 설정합니다. CI는 다음 세 lane 모두 `setup-bun`의 `latest`로 최신 안정 Bun을 선택합니다. 실제 실행 버전이 `setup-bun`의 `bun-version` 출력과 일치하고 `Bun.semver.satisfies`로 `>=1.4.2`를 만족하는지 검사한 뒤, Bun 버전과 `cc`의 위치·버전을 로그로 확인합니다.

| lane | Bun | Pi development graph | install |
| --- | --- | --- | --- |
| locked baseline | 최신 안정 버전 (`>=1.4.2`) | exact 1.5.1 lockfile graph | `bun install --frozen-lockfile` |
| current compatibility | 최신 안정 버전 (`>=1.4.2`) | 전체 runtime package를 exact 1.10.0으로 맞춘 임시 graph | `bun install --no-save` |
| legacy regression (not supported host) | 최신 안정 버전 (`>=1.4.2`) | 이전 exact 0.87.1 graph | `bun install --no-save` |

각 lane의 repository 설치 graph verifier는 Bun의 hoisted link와 `.bun` store 안의 nested symlink를 모두 순회해 설치된 모든 `@earendil-works/pi-*`의 버전을 확인합니다. baseline과 current graph는 `pi-agent-core`·`pi-ai`·`pi-codemode`·`pi-coding-agent`·`pi-mcp`·`pi-schema`·`pi-telemetry`·`pi-tui`를 각각 exact `1.5.1`과 `1.10.0`으로 검사하며 현재 runtime에서 제거된 `chord`를 요구하지 않습니다. runtime에 없는 obsolete `pi-client`·`pi-protocol`이 설치되면 실패합니다. legacy graph는 codemode·mcp 없는 이전 stack과 chord를 exact `0.87.1`로 검사합니다. 별도로 tarball smoke의 격리 consumer는 wildcard 또는 transitive drift를 막는 결정적 호환성 harness로서 선택된 전체 exact Pi graph와 선언된 non-Pi peer를 의도적으로 주입합니다. 이는 최소 peer 설치를 증명하는 검사는 아닙니다. compatibility/legacy lane은 optional peer의 `*`가 최신 버전을 고르게 두지 않고 임시 manifest의 개발 의존성과 overrides를 선택된 exact graph로 맞춥니다. legacy lane은 이전 TUI/state/import의 회귀 검사용이며, 이전 호스트가 새 `exposure`·`outputSchema` 계약을 적용한다는 증거가 아닙니다. 작업 뒤 manifest와 lockfile은 원래 상태인지 검사하므로 lockfile 변경을 만들지 않습니다. 이는 hosted CI의 구성 범위이며, 로컬에서 재설치·다운로드하거나 실제 Pi TUI/provider acceptance를 수행했다는 뜻은 아닙니다.
