# 변경 이력

## [2026.1226.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.12.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1225.1]

- `ask_user` 도구 설명을 사용자 선택·승인·명확화 시 채팅 선택지 대신 호출하라는 간결한 안내로 다듬습니다. 지원 기능과 대화형 TUI 요구사항은 그대로 유지합니다.

## [2026.1223.2]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.11.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1223.1]

- Herdr Core와 기존 소비자를 구분하도록 `@pi/presence`를 `v2-20261223-1`로 맞춥니다. 같은 Pi에서 사용하는 Presence 확장을 함께 업데이트하고 Pi를 완전히 재시작하세요.

## [2026.1212.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.10.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1205.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.8.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1129.1]

- 호환성 CI에서 여덟 Pi 패키지의 exact `1.7.0` 그래프를 검사합니다. Pi `1.5.1` 잠금 기준과 런타임 동작은 유지합니다.

## [2026.1121.1]

- 패키지 버전 `2026.1121.1`에 대응하는 릴리스 태그는 `v20261121-1`입니다.
- 개발 의존성·override·lockfile은 exact Pi `1.5.1`로 맞추고, current compatibility CI에서는 전체 여덟 Pi runtime package를 exact `1.6.0`으로 검사합니다. optional peer·shared presence Git pin·legacy 회귀 lane은 유지합니다.
- Pi `1.6.0`의 readonly 렌더 결과를 테스트에서 그대로 읽도록 타입을 수정했습니다. 공개 UI와 도구 동작은 바뀌지 않습니다.

## [2026.1104.2]

- 패키지 버전은 날짜와 당일 릴리스 순서를 나타내는 하이픈 없는 `YYYY.MMDD.N` 형식의 SemVer를 사용합니다. `2026.1104.2`는 사전 릴리스가 아닌 정식 버전이며 대응하는 릴리스 태그는 `v20261104-2`입니다.
- 기존 `0.1.1` 변경 이력과 이전 태그는 보존합니다. 호스트 의존성·런타임 동작·immutable Git pin은 변경하지 않습니다.

## [0.1.1]

- 지원 호스트·개발 의존성·override·lockfile·현재 CI의 전체 여덟 Pi package graph를 새 `pi-schema`를 포함한 exact Pi `1.5.0`으로 갱신합니다. optional peer·shared presence Git pin·legacy 회귀 lane은 유지합니다.
- inline `ctx.ui.custom()`에 native `blocked.kind: "question"`과 고정 메시지 `Waiting for questionnaire answers`를 전달합니다. 보이는 설문·덮임·복원·종료 상태는 호스트가 관리하고 질문·옵션·답변·취소 사유·세션 ID는 메시지에 담지 않습니다. shared presence 계약은 바뀌지 않습니다.
- Pi 호스트의 inline custom 대화상자 스택을 실제 메서드와 fake TUI로 검증합니다. 확인창 취소 뒤 부분 답변 설문 복원, 가려진 설문 abort 시 위 대화상자 유지, mount 전 abort와 native blocked 상태를 확인하며 별도 앱 측 큐는 추가하지 않습니다.
- 실제 Pi 1.5 호스트의 인수 변환·JSON Schema 거부와 도구 정규화 경계를 검증합니다. `sequential`·`model-only`·공개 UI·답변·취소·구조화 결과 계약은 유지합니다.
- 패키지 버전을 `0.1.1`로 올리고 Pi의 확장 업데이트 안내에서 읽을 수 있는 버전 제목을 사용합니다. 이전 날짜 태그 이력은 그대로 보존합니다.

## v20261016-1

- 지원 호스트·개발 의존성·override·lockfile·현재 CI graph를 exact Pi `1.3.0`으로 갱신합니다. optional peer·Git 의존성·공개 UI·답변·presence 계약은 유지합니다.

## v20261013-1

- 지원 호스트·개발 의존성·override·lockfile·현재 CI graph를 exact Pi `1.2.0`으로 갱신하고, 현재 graph에서 더 이상 사용하지 않는 `chord`를 제거했습니다. 구버전 회귀 lane은 유지합니다.
- Shared `@pi/presence`를 immutable `v2-20261013-1`로 동기화합니다. `model-only`·공개 UI·답변·V2 presence 계약은 유지합니다.

## v20261009-1

- Shared `@pi/presence`를 immutable `v2-20261009-1`로 동기화했습니다. V2 protocol·runtime API·ABI는 유지합니다.

- 지원 호스트·개발 의존성·override·lockfile·현재 CI graph를 exact Pi `1.1.0`으로 갱신했습니다. `model-only`·공개 UI·답변·presence 계약은 유지합니다.

## v20261004-1

- Shared `@pi/presence`를 immutable `v2-20261004-1`로 동기화했습니다. 기존 release와 peeled commit·V2 protocol·ABI는 같습니다.

- 지원 호스트·개발 의존성·lockfile·current CI graph를 exact Pi `1.0.2`로 동기화했습니다. 도구·답변·presence 계약은 유지합니다.

## v20261001-1

### 변경

- 지원 호스트와 `pi-coding-agent`·`pi-tui` 개발 의존성을 Pi 0.99.2로 맞췄습니다. `ask_user`는 `model-only`로 등록해 모델에 직접 노출하고 codemode·다른 도구의 중첩 호출 대상에서 제외합니다.
- 답변 종류별 길이·개수 제한이 있는 `outputSchema`와 간결한 `structuredContent`(`answers`, `cancelled`, 선택적 `cancelReason`)를 추가했습니다. 질문 배열은 중복하지 않으며 기존 모델용 텍스트·전체 `details`·공개 UI·제출 가드와 `isError` 미설정 의미를 유지합니다.
- shared `@pi/presence`를 `github:spi-ca/pi-presence#v2-20261001-1`로 고정하고 현재 문서 링크를 갱신했습니다. V2 채널·alias와 content-free observer 계약은 유지합니다.

### 개발

- CI 현재 graph를 `agent-core`·`ai`·`codemode`·`coding-agent`·`mcp`·`telemetry`·`tui`와 `chord` 전체 exact 0.99.2로 검증합니다. 이전 0.87.1 lane은 회귀 검사로 유지하되 지원 호스트로 보증하지 않습니다.
- 등록·네 답변 종류·빈/부분 취소·invalid/unavailable/abort 반환의 스키마, mutation 공유 격리와 presence 개인정보 검사를 추가했습니다. provider-free 패키지 smoke도 새 등록·비대화형 결과 계약을 검사합니다.

## v20260915-1

### 수정

- 사용자 선택·승인·명확화가 필요할 때 일반 텍스트 선택지 대신 `ask_user`를 호출하도록 도구 설명을 명확히 했습니다. 중복 옵션 안내를 줄이고 대화형 TUI 필요 조건을 명시했습니다.

## v20260907-2

### 수정

- 가능한 완료·취소 결과가 Pi의 50KB·2000줄 한도를 넘는 설문은 UI를 열기 전에 거부하고, 다중 선택 기계값은 JSON 배열로 표시해 출력 경계를 보장합니다.
- 키 바인딩 대체는 명시적으로 비어 있거나 실패한 동작에만 적용하고, 다른 선택·편집 동작이 소유한 키와 제출 불가능한 자유 입력 항목을 가로채지 않습니다.

### 개발

- CI에서 lockfile 기준과 현재 호환성 Pi graph를 검증하고, pack tarball을 격리 consumer에 설치·import하는 smoke를 실행합니다.

### 추가

- Pi 0.85 fullscreen mouse를 지원합니다. 옵션 레이블·설명과 질문/검토 탭을 cell 기반 hit region으로 처리하고, 옵션 위 휠 이동과 자유 입력 editor mouse forwarding을 제공합니다.
- 질문 필드 확장. `optional`(건너뛰기 행과 `skipped` 답변), `requireReview`(단일 질문도 검토 탭을 거침), `defaultValues`(옵션 값 미리 선택·커서 배치), `minSelections`/`maxSelections`(다중 선택 개수 범위), `otherLabel`·`otherPlaceholder`·`otherMaxLength`(자유 입력 표시와 길이 상한)를 추가했습니다.
- 다중 선택과 자유 입력을 함께 사용할 수 있습니다. `multi` 답변에 `custom` 필드가 추가되며, 입력한 텍스트는 선택 하나로 계산됩니다.
- 긴 목록 탐색. 화면 높이에 맞춘 옵션 창과 `↑ N more`/`↓ N more` 표시, 숫자 키 1–9 즉시 선택, `/` 필터(레이블·값·설명 대소문자 무시), 다중 선택 전체 선택(`a`)·해제(`c`)를 추가했습니다.
- 결과 텍스트에 기계값을 함께 담습니다. `Runtime: Bun [bun]` 형태이며 값이 레이블과 같으면 생략합니다.
- `cancelReason`(`user`/`aborted`/`unavailable`/`invalid`)을 결과에 추가하고 취소 텍스트에 사유와 그때까지의 답변을 담습니다.
- 사용자 키 설정을 따릅니다. `↑`/`↓`/`Enter`/`Esc`는 Pi의 `tui.select.*` 바인딩을 사용하고 도움말에 실제 키를 표시합니다.
- 검토 탭에서 확인 키를 누르면 첫 미답변 질문으로 이동하고, 답변한 질문으로 돌아가면 커서가 그 답변 위치로 복원됩니다.

### 보안

- 표시 문자열을 정규화 단계에서 정제합니다. escape·C0·C1 제어 문자와 bidi 제어 문자를 제거하고, 탭·CR을 공백으로 접고, code point 기준으로 길이를 제한합니다. 질문 텍스트는 모델이 작성하고 모델은 파일과 웹 콘텐츠를 읽으므로 터미널 이스케이프 주입 경계입니다.
- 필터 텍스트와 편집기 버퍼처럼 화면에 바로 그려지는 입력도 입력 시점에 정제합니다. `pi-tui`의 붙여넣기 필터는 U+0020 미만 code unit만 제거합니다.
- 입력 크기 상한을 추가했습니다. 질문 20개, 질문당 옵션 50개, `defaultValues` 50개, 표시 문자열 1000 code point, 프롬프트 20줄, 기계값 200 code point, `id` 64 code point입니다.
- 옵션 `value` 중복을 거부합니다.
- 평범한 질문 화면에서 `Esc`는 설정과 무관하게 항상 질문을 취소합니다.

### 변경

- presence를 shared `@pi/presence` typed interaction producer로 전환했습니다. shared protocol lifecycle은 고정된 upstream 문서를 따르며, 이 패키지는 pending projection과 content-free withdrawal만 담당합니다.
- 단일 질문은 `requireReview`가 없으면 검토 탭을 만들지 않습니다.
- 답변 후 다음 질문이 아니라 다음 **미답변** 질문으로 이동합니다.
- 키 바인딩 관리자가 있으면 그 결과를 그대로 따릅니다. 확인 키를 다른 키로 옮기면 `Enter`는 더 이상 선택하지 않습니다.

### 개발

- Biome 2.3.14를 추가하고 `lint`·`lint:fix` 스크립트를 만들었습니다. `ci`는 `lint → check → test` 순서로 실행합니다.

## v0.1.0

- 초기 릴리스. Pi TUI에서 선택형 질문을 하는 `ask_user` 도구를 등록합니다.
- 단일 선택, 다중 선택, 자유 입력과 다중 질문 탭·검토 탭 흐름을 지원합니다.
- 선택적 process-local presence 연동을 포함합니다. 보류 중인 상호작용 상태만 관찰자에게 알리고 questionnaire 내용을 전송하지 않습니다.
- `~/.pi/agent/extensions/ask-user.ts` 단일 파일 구현을 `index.ts` + 평면 `src/` 모듈로 분리하고 단위 테스트와 CI 검증을 추가했습니다.
