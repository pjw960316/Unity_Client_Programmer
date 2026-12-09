## :fire: Jetbrains Air의 가치는 Codex 1호, Codex 2호 ... Codex n호를 쉽게 돌릴 수 있는 것

#### :white_check_mark: GPT의 내용

> Parallel Sessions가 가치 있어 보입니다.

> 굳이 Claude나 Gemini를 추가할 필요도 없습니다. 동일한 Codex를 여러 세션으로 운용하면 됩니다.

<br>

#### :white_check_mark: 기본 정보

- Codex끼리 프로젝트와 커밋은 공유한다.
- Codex끼리 대화 내용은 자동으로 공유하지 못한다. 
  - 하지만, 수동으로 직접 1호에게 2호의 대화 기록을 가져오라고 명령하면 가져온다.
- Codex마다 각각의 모델과 추론수준을 설정할 수 있다.
- Codex 1호를 돌리는 동안 2호를 돌릴 수 있다.
- Codex끼리 책임을 분리 할 수 있다.
  - 개발자 관점에서는 하나의 클래스가 담당하던 기능을 책임에 따라 나누는 것과 비슷하다고 보았다.

<br>

#### :white_check_mark: 각각의 codex의 책임은 다른 문서에 적었다.

- :airplane:[Codex 병렬 운영](https://github.com/pjw960316/Unity_Client_Programmer/blob/main/1.%20Unity%20Programming/AI-Assisted-Development/Codex%20%EB%B3%91%EB%A0%AC%20%EC%9A%B4%EC%98%81.md)

<br><br>

## :fireworks: Codex 1호 & Codex 2호가 <br> Codex 1호 & Junie 1호보다 낫다.

#### :white_check_mark: 경험

- Codex 1호·2호를 사용하는 방식과 Codex 1호·Junie 1호를 사용하는 방식의 성능과 편의성을 비교했다.
- 같은 Codex 플랫폼을 사용하면 자원이나 사용량 측면에서 불리한 점이 있는지 궁금했다.
- 현재는 Codex 두 호기로 시작하는 쪽이 좋겠다고 생각했다. 같은 6.1 Sol 모델을 사용하면서 각 에이전트의 추론 강도를 다르게 설정할 수 있기 때문이다.

<br>

#### :white_check_mark: 선택의 판단 기준

- Codex 두 호기는 익숙한 설정과 작업 방식을 유지하면서 역할별 지침과 추론 강도를 조정하기 편하다.
- Codex·Junie 조합은 서로 다른 인증·사용량 체계를 이용할 경우 사용량을 분산할 수 있다. 다만 추가 에이전트의 설정과 동작 방식에 적응하는 비용도 생긴다.
- 에이전트의 플랫폼만으로 어느 조합이 더 빠르거나 결과물이 더 정확하다고 단정할 수 없다. 모델, 추론 강도, 작업 내용과 도구 사용 방식도 영향을 준다.
- 현재 선택은 편의성과 역할 분담을 기준으로 한 판단이며, 두 조합의 실제 성능을 측정해 내린 결론은 아니다.

<br>

#### :pushpin: 사용량과 서버 자원을 구분하기

- 두 Codex를 같은 ChatGPT 구독으로 실행하면 해당 구독의 사용량 한도를 함께 사용한다. 이것을 하나의 고정된 연산 자원을 정확히 절반씩 나누는 구조로 이해하지 않는다.
- Junie를 별도 서비스로 이용해도 기반 모델과 인프라까지 모두 독립적이라고 단정할 수 없다. 현재 Junie Lite도 OpenAI 모델을 사용하며, 기반 모델은 변경될 수 있다.
- 두 호기의 역할을 나누어도 공통 자료를 반복해서 읽으면 사용량이 늘 수 있다.
- :airplane: [ChatGPT와 Codex 사용량 한도 안내](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)
- :airplane: [Junie Lite 공식 설명](https://junie.jetbrains.com/docs/junie-lite.html)

<br><br>

## :sparkles: 작업에 따라 추론 강도를 조절하기

#### :white_check_mark: Codex의 운영 제안

- 1호는 복잡한 설계·구현·원인 분석에 높은 추론 강도를 사용하는 것으로 시작한다.
- 2호는 단순한 형식 정리나 편집에는 낮음 또는 중간을, 판단 변화 추출이나 기술 내용 검토에는 높은 추론 강도를 사용하는 것으로 시작한다.
- 문서 작업도 사용자의 생각과 선택 이유를 해석해야 한다면 충분한 추론이 필요하다. 문서 담당이라는 이유만으로 항상 낮게 설정하지 않는다.
- Air의 프리셋에 역할별 모델·추론 강도·개별 지침을 저장하면 세션을 시작할 때 같은 설정을 다시 적용하기 편하다.
- :airplane: [Air 프리셋 공식 안내](https://www.jetbrains.com/help/air/air-in-ides-presets.html)

<br>

#### :pushpin: 추론 강도와 자원 배분

- 추론 강도는 각 요청을 해결하기 위해 모델이 들이는 노력을 조절하는 설정이다. 두 호기 사이의 서버 자원 배분 비율을 정하는 설정은 아니다.
- 2호의 추론 강도를 낮췄다고 그만큼 1호가 빨라진다고 전제하지 않는다.
- 우선 Codex 두 호기로 운영하면서 편의성과 결과물을 확인한다. 사용량 한도가 실제로 작업을 자주 끊거나 Junie가 특정 작업에서 더 나은 결과를 낼 때 다른 조합을 검토하는 것은 Codex의 제안이다.

<br><br>

## :sparkles: 병렬 실행의 시간과 메모리

#### :white_check_mark: 직렬 실행과의 차이

- 독립적인 두 작업은 동시에 진행하면 전체 완료 시간을 줄일 수 있다. 각 답변 자체가 빨라지는 것은 아니다.
- 앞 작업의 결과가 필요한 후속 질문은 1호와 이어서 진행하고, 기다리는 동안 처리할 독립적인 문서 업무는 2호에 맡기는 방식이 적합하다는 것이 Codex의 제안이다.
- OpenAI 서비스에 연결하는 현재 구성에서는 모델 추론은 서버에서 수행한다. PC에는 추가 세션과 도구 실행에 필요한 메모리가 들지만, Rider 전체 메모리가 두 배가 된다는 뜻은 아니다.
- 공통 자료를 양쪽에서 반복해서 읽으면 토큰 사용량이 늘 수 있다. 실제 시간 단축과 PC 메모리 증가량은 아직 측정하지 않았다.
- :airplane: [병렬 작업의 효과와 비용](https://learn.chatgpt.com/docs/agent-configuration/subagents#why-subagent-workflows-help)
