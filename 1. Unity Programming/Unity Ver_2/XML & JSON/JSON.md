:airplane: [예전에 공부한 JSON](../../C%23%20Ver_1/Json.md)

## :sparkles: 나는 왜 JSON을 공부하려고 할까?
#### :white_check_mark: 경험
- 회사에서도 Habit Game에서도 XML을 많이 사용했다. 반면 JSON은 직접 다뤄 봤어도 형식 자체를 깊게 공부한 적은 없다.
- Notion에서 원하는 페이지 ID 하나를 찾았다. 다음에는 본문에서 5,000원 쿠폰에 해당하는 보상 항목을 찾아 게임에서 사용하려고 한다.

<br>

#### :white_check_mark: 공부를 시작하며 든 생각
- 지금은 게임 속 기물 하나의 필드 이름과 값을 짝지어 저장하기에 JSON이 가장 편해 보인다.
- 긴 응답 문자열을 한 줄로 읽으면 원하는 값을 찾기 어렵다.<br>
  어떤 필드가 어떤 기물에 속하는지 한눈에 볼 수 있으면 좋겠다.

<br><br>

## :sparkles: 나의 JSON 도구
#### :white_check_mark: Unity에서 필요한 값 찾기
- **Newtonsoft.Json** — Habit Game에서 이미 사용하고 있다. Notion 응답의 객체와 배열을 따라가며 필요한 값을 찾을 수 있다.
- :airplane: [Unity 패키지 3.2.2](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.2/manual/index.html) · :airplane: [JSON에서 값 찾기](https://www.newtonsoft.com/json/help/html/QueryingLINQtoJSON.htm)

<br>

#### :white_check_mark: Rider에서 응답 구조 보기
- **Rider 디버거의 JSON 보기** (Codex 제안) — 디버깅 중 응답 문자열 옆의 `View`를 누르면 줄바꿈과 들여쓰기가 적용된 JSON을 볼 수 있다.
- :airplane: [JetBrains Rider에서 JSON 문자열 보기](https://www.jetbrains.com/help/rider/Visualize_data_structures.html)
