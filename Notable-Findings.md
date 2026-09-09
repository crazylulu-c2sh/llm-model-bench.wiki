# 특이사항 로그

벤치 결과를 해석할 때 참고할, 모델별로 관찰된 특이 동작을 기록합니다. 하네스 버그가 아니라 **모델 자체의 특성**으로 원인이 확인된 것들이 대상입니다 — 다른 모델과 비교하기 전에 이 페이지를 먼저 확인하면 오해를 줄일 수 있습니다.

---

## deepseek-coder-6.7b-base — chat_hello/chat_ping에서 가짜 턴을 계속 생성 (2026-09-09)

**증상**: `chat_hello`/`chat_ping` 같은 단순 1턴 시나리오에서 응답이 한 번에 끝나지 않고, `Human: ...` / `AI: ...` 형태의 가짜 대화 턴을 계속 이어 붙입니다(같은 Q&A를 반복하기도 함). 결과적으로 `max_tokens`까지 꽉 채워집니다.

**원인** (코드 추적 + 같은 시점 다른 모델과 DB 비교로 확인):

- 이 모델은 `packages/shared/src/llm-profiles.ts`의 어떤 profile family 정규식에도 매칭되지 않아 `family: "unknown"`으로 분류됩니다.
- `unknown` family는 `getLlmProfileDefinition`이 `null`을 반환해 `stopSequences`가 전혀 설정되지 않습니다 — 즉 이 모델에는 어떤 stop 시퀀스도 전송되지 않습니다.
- 게다가 이름의 `-base`가 알려주듯 이 모델은 **instruct 튜닝이 안 된 base(pretrain) 모델**이라, 한 턴에서 응답을 멈추는 법 자체를 학습하지 않았습니다. stop 시퀀스가 없으니 `max_tokens`에 도달할 때까지 대화 형식을 그럴듯하게 계속 이어서 생성합니다.
- 같은 시점 다른 instruct 모델(예: `gemma-4-e4b-coord-v2`)의 `chat_ping` 결과는 정상적인 단일 응답이었습니다 — 하네스 전체의 버그가 아니라 이 모델(및 같은 부류의 base 모델)에 국한된 현상입니다.

**결론**: 하네스 버그 아님. Base(비instruct) 모델을 chat 시나리오로 벤치할 때 흔히 나타나는 특성입니다. 이런 모델의 벤치 결과(특히 정성 채점이 없는 `chat_hello`/`chat_ping` 등)를 볼 때는 "응답이 이상하다"가 아니라 "base 모델이라 stop 없이 끝까지 생성했다"로 해석하세요.
