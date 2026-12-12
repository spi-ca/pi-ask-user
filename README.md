# pi-ask-user

Pi TUI에서 사용자에게 선택형 질문을 하고 구조화된 답변을 에이전트에게 돌려주는 확장 패키지입니다. 단일·다중 선택, 건너뛰기, 자유 입력, 검토를 지원합니다.

저장소: <https://github.com/spi-ca/pi-ask-user>

개발·검증 기준은 **Pi 1.5.1**이며, **Pi 1.10.0**은 별도 호환성 CI에서 검사합니다. `ask_user`는 `exposure: "model-only"`로 모델에 직접 노출되며 codemode·다른 도구의 중첩 호출 대상이 아닙니다. optional peer의 `*`는 이전 Pi 지원 보증이 아닙니다.

## 핵심 기능

- **선택·검토** — 단일 선택이 기본이며, `multiSelect: true`이면 Space로 여러 옵션을 토글하고 설정된 확인 키로 확정합니다. `optional` 질문은 건너뛸 수 있고, `requireReview`는 질문 하나도 검토 탭을 거치게 합니다.
- **기본값과 범위** — `defaultValues`로 다중 선택을 미리 고르고, `minSelections`·`maxSelections`로 선택 수를 제한합니다. 단일 선택의 기본값은 답변을 확정하지 않고 커서만 옮깁니다.
- **자유 입력** — 기본으로 활성인 `allowOther`가 옵션 목록 끝에 자유 입력 행을 추가합니다. 다중 선택에서는 선택한 옵션과 입력 텍스트를 함께 제출하며, 입력도 선택 하나로 계산합니다. 최대 선택 수를 넘기는 입력·토글은 거부합니다.
- **긴 목록 탐색** — 화면 높이에 맞는 옵션 창, `↑ N more`/`↓ N more` 표시, `/` 필터, 숫자 바로 선택을 제공합니다.
- **fullscreen 마우스 조작** — Pi fullscreen에서 옵션·설명·탭을 클릭할 수 있습니다. 클릭은 키보드와 같은 선택 흐름을 따르며, 옵션 위 휠은 한 항목씩 이동합니다.
- **구조화된 결과** — `outputSchema`에 맞는 `structuredContent`는 답변(`single`/`multi`/`custom`/`skipped`), `cancelled`, 선택적 `cancelReason`만 담습니다. 질문 배열은 중복하지 않으며 기존 `details`에는 전체 정규화 질문·답변을 보존합니다. 텍스트 결과에는 모델이 사용할 기계값도 JSON 배열로 표시해 쉼표가 든 값도 모호하지 않습니다.
- **결과 한도 보장** — UI를 열기 전에 완전 답변과 취소 뒤 부분 답변의 가능한 최대 텍스트가 Pi의 50KB·2000줄 한도를 넘는 설문을 거부합니다. 답변 레코드·식별자·자유 입력을 자르거나 숨기지 않으며, 전체 정규화 질문과 답변은 계속 `details`로 보존합니다.
- **안전한 표시** — 모델이 제공한 표시 문자열과 라이브로 보이는 필터·자유 입력에서 제어·bidi 문자를 제거하고 길이를 제한한 뒤 렌더링합니다.
- **선택적 presence** — 질문이 열려 있는 동안 shared [`@pi/presence`](https://github.com/spi-ca/pi-presence/tree/v2-20261013-1)로 content-free `interaction` pending state를 발행하고 종료 시 철회합니다. 질문 내용·답변·취소 사유·세션 ID는 전송하지 않으며, shared protocol 규칙은 [`docs/configuration.md`](docs/configuration.md)의 immutable 링크를 따릅니다.

## 설치

Pi extension을 포함한 제3자 패키지는 **full system access**로 실행됩니다. 설치 전 소스와 Git ref를 검토하세요.

```bash
# 전역 설치
pi install git:github.com/spi-ca/pi-ask-user@v20261001-1

# 제거
pi remove git:github.com/spi-ca/pi-ask-user
```

프로젝트에만 설치하려면 프로젝트 루트에서 `-l`을 붙입니다.

```bash
pi install -l git:github.com/spi-ca/pi-ask-user@v20261001-1
```

### 로컬 경로 설치·개발

개발 중에는 현재 디렉터리를 로컬 패키지로 설치할 수 있습니다. Pi는 경로를 복사하지 않고 참조합니다.

```bash
bun install --frozen-lockfile
bun run ci
pi install /absolute/path/to/pi-ask-user
```

코드를 바꾼 뒤 실행 중인 Pi에서 `/reload`를 실행합니다. 일회성 점검에는 `pi -e /absolute/path/to/pi-ask-user/index.ts`를 사용할 수 있습니다.

## 빠른 시작

에이전트가 `ask_user` 도구를 호출합니다.

단일 질문:

```json
{
  "questions": [
    {
      "id": "runtime",
      "label": "Runtime",
      "prompt": "어떤 런타임으로 실행할까요?",
      "options": [
        { "value": "bun", "label": "Bun", "description": "권장" },
        { "value": "node", "label": "Node.js" }
      ]
    }
  ]
}
```

기본값·범위가 있는 다중 선택과 선택적 질문:

```json
{
  "questions": [
    {
      "id": "targets",
      "label": "Targets",
      "prompt": "어떤 플랫폼을 지원할까요?",
      "multiSelect": true,
      "defaultValues": ["linux"],
      "minSelections": 1,
      "maxSelections": 2,
      "options": [
        { "value": "macos", "label": "macOS" },
        { "value": "linux", "label": "Linux" }
      ]
    },
    {
      "id": "release",
      "label": "Release",
      "prompt": "릴리스 방식을 고르세요.",
      "optional": true,
      "allowOther": false,
      "options": [
        { "value": "tag", "label": "Git tag" },
        { "value": "manual", "label": "수동 배포" }
      ]
    }
  ]
}
```

`id`는 필수이고 공백을 제거한 뒤 비어 있지 않아야 하며 호출 안에서 고유해야 합니다. `label`을 생략하면 `id`를 표시에 사용합니다. `options`는 최소 하나가 필요합니다. 전체 검증 규칙과 답변 형식은 [`docs/usage.md`](docs/usage.md)를 참고하세요.

## 키 조작

위·아래 이동·확인·취소는 Pi의 `tui.select.up`/`down`/`confirm`/`cancel` 키 바인딩을 따르며 도움말에도 해석된 실제 설정값을 표시합니다. `matches()`만 있고 `getKeys()`가 없는 관리자는 `matches()`의 거부도 권위 있으므로 기본 키로 대체하지 않으며, 도움말은 실제 키를 추측하지 않고 `Configured key`로 표시합니다. `getKeys()`가 명시적으로 빈 목록을 주거나 `getKeys()`/`matches()` 호출이 실패할 때만 기본 키를 검토합니다. 이때도 다른 설정된 선택 동작이 그 입력을 소유하면 대체 키는 비활성화되며 도움말에는 `Unbound`로 표시합니다. 예를 들어 `confirm=[]`, `cancel=[Enter]`이면 Enter는 취소만 하고 확인의 Enter 대체는 생기지 않습니다. 이는 모달 프롬프트의 완전한 미바인딩은 복구하되 사용자 설정 동작을 덮어쓰지 않기 위함입니다.

| 키 | 동작 |
| --- | --- |
| 설정된 위·아래 이동 키 | 옵션 이동 |
| 설정된 확인 키 | 단일 선택, 다중 선택 확정, 검토 탭 제출 |
| `Space` | 다중 선택 토글 (필터 중에도 동작) |
| `1`–`9` | 표시된 번호의 옵션을 선택하거나 다중 선택을 토글 |
| `/` | 레이블·값·설명을 대소문자 없이 필터링 시작 |
| `a` / `c` | 다중 선택에서 모두 선택 / 모두 지우기 |
| `Tab` / `Shift+Tab`, `←` / `→` | 질문·검토 탭 이동 |
| `Esc` | 편집·필터 중이 아닌 질문 화면에서는 바인딩과 무관하게 항상 설문을 취소 |
| 설정된 취소 키 | 질문을 취소합니다. 자유 입력 중에는 편집만 취소하고, 필터 중에는 필터만 지웁니다 |
| fullscreen 마우스 | 옵션 레이블·설명 클릭, 질문/검토 탭 이동, 옵션 위 휠 한 행 이동 (`press`는 커서·focus만 이동) |

마우스 동작은 Pi fullscreen에만 적용됩니다. 다중 선택의 클릭은 해당 항목만 토글하고 확정하지 않으며, 자유 입력 중 다른 옵션·탭을 클릭하면 편집 버퍼를 취소합니다. 장식·빈 공간과 옵션 밖의 휠은 처리하지 않습니다.

자유 입력 편집기는 Pi의 `tui.input.submit` 바인딩으로 제출하므로 도움말도 그 키와 해석된 취소 키를 표시합니다. 선택 목록의 확인 키와는 별개입니다. `submit`을 비워도 `Enter`가 다른 편집기 동작에 할당되지 않았을 때만 `Enter`를 대체 제출 키로 사용합니다. 예를 들어 `tui.input.newLine`에 `Enter`를 할당하면 그 동작을 가로채지 않으며, 제출할 키가 없으므로 자유 입력 항목을 표시하지 않습니다.

## 동작 요약

- 비대화형(`ctx.mode !== "tui"`) 세션에서는 UI를 열지 않고 오류 결과(`cancelReason: "unavailable"`)를 돌려줍니다. 잘못된 파라미터도 UI를 열기 전에 `cancelReason: "invalid"` 오류 결과로 보고합니다.
- 질문 하나는 답변 즉시 제출하지만 `requireReview: true`이면 검토 탭으로 이동합니다. 여러 질문은 답변 뒤 다음 미응답 질문으로 이동하고, 모두 답한 뒤 검토 탭에서 제출합니다.
- 취소된 UI 결과에는 `cancelReason`과 이미 답한 항목이 남습니다. 자유 입력은 앞뒤 공백을 제거해 저장합니다. 가능한 결과가 Pi의 50KB·2000줄 제한을 넘는 설문은 UI를 열지 않고 오류 결과로 반환하므로 어떤 답변 레코드도 텍스트에서 잘리지 않습니다.
- 도구는 `sequential` 실행 모드라 두 질문이 동시에 TUI를 점유하지 않습니다.
- Pi 1.5의 native program status에는 보이는 설문을 `question` 대기로 보고하며 고정 메시지만 전달합니다. 다른 대화상자에 가려지거나 복원·종료될 때의 상태는 호스트가 관리하며 shared presence와 독립적입니다.
- presence 출력은 best-effort입니다. 이벤트 발행 실패나 소비자 부재는 질문 진행에 영향을 주지 않습니다.

## 문서

| 주제 | 문서 |
| --- | --- |
| 도구 호출 형식, 검증 규칙, 답변 형식 | [`docs/usage.md`](docs/usage.md) |
| 다른 확장에서 설문 컴포넌트 사용 | [`docs/ui.md`](docs/ui.md) |
| presence 이벤트 계약과 설정 경계 | [`docs/configuration.md`](docs/configuration.md) |
| 개발 워크플로, 프로젝트 구조, 검증 범위 | [`docs/development.md`](docs/development.md) |
| 변경 이력 | [`CHANGELOG.md`](CHANGELOG.md) |

## 검증

```bash
bun run ci
bun pm pack --dry-run
```

`bun run ci`는 Biome lint, 타입 검사, 테스트를 순서대로 실행합니다. presence 테스트는 shared consumer handle과 실제 in-process event-bus fanout으로 ask-user lifecycle projection, source 재활성화, teardown, observer 오류 격리, 개인정보 canary를 검증합니다. `questions.test.ts`는 선택된 TypeBox 스키마 제약을 확인하며, entrypoint 테스트는 public `ask_user` 등록·runtime 경로(결과·취소·답변 UI 계약, 완료·사용자 취소·abort·UI 오류·실행 중 session shutdown)를 확인합니다. `@pi/presence`는 [`github:spi-ca/pi-presence#v2-20261013-1`](https://github.com/spi-ca/pi-presence/tree/v2-20261013-1)에 정확히 고정합니다. 자세한 범위는 [`docs/development.md`](docs/development.md)를 참고하세요.

## 라이선스

MIT. 자세한 내용은 [`LICENSE`](LICENSE)와 [`NOTICE`](NOTICE)를 참고하세요.
