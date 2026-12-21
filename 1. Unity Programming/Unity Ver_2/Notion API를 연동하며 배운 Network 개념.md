## :fireworks: 개발 과정에서 발생한 이슈 추적

#### :one: 검색어를 큰따옴표로 감싸니 원하는 페이지를 찾았다

- `12/17 (목) [개발 몰두]` 페이지를 찾으려는데 검색 결과가 100개씩 나왔다. 원인을 도저히 찾지 못했다.
- 검색어를 `12/17 (목)`으로 줄이고 큰따옴표로 감싸서 보냈더니 원하는 페이지가 나왔다.

  ```csharp
  RequestNotionPage("\"12/17 (목)\"").Forget();
  ```

- C#의 `\"`는 문자열 안에 큰따옴표 한 글자를 넣는다.
- 그래서 Notion이 받는 `query` 값에는 `"12/17 (목)"`처럼 큰따옴표가 실제로 들어간다.

<br>

#### :two: 12월 페이지를 검색했는데 하위 일간 페이지도 나왔다.

- `2026년 12월` 페이지 한 건을 찾고 싶었는데, 검색 결과에 그 아래의 `12/01` 같은 일간 페이지까지 들어왔다.
- 큰따옴표 없이 `2026년 12월`을 검색했을 때 첫 응답 100개 중 20개가 12월의 직접 하위 페이지였고, `12/01`도 포함됐다.
  - 100개는 한 번에 받은 결과 수였고, `has_more: true`여서 다음 결과도 남아 있었다.
- 실제 API에서 검색어를 `"2026년 12월"`로 보냈더니 결과가 23개였다. 그중 `parent.page_id`가 12월 페이지인 항목은 20개였고 `12/01`도 포함됐다.
- `filter`에 `{"property":"object","value":"page"}`를 추가해 다시 요청해도 23개였고 `12/01`도 들어 있었다. 이 필터는 결과를 페이지 타입으로 제한한다. 월간 페이지 한 건을 고를 때는 응답에서 제목을 확인하고, 같은 제목이 있으면 부모 ID도 확인한다.
- 하위 내용을 읽으려면 해당 페이지 ID로 `GET /v1/blocks/{page_id}/children`을 호출한다.

> 검색 응답에서 하위 페이지가 함께 나온 것은 이번 요청에서 관찰한 결과다. :airplane: [Notion 제목 검색](https://developers.notion.com/reference/post-search) · :airplane: [Notion 하위 블록 조회](https://developers.notion.com/reference/get-block-children)

<br><br>

## :fire: PAT은 내 권한으로 Notion API에 접근하기 위한 개인용 토큰이다.

#### :white_check_mark: PAT은 Personal Access Token의 약자다.

- PAT은 하나의 워크스페이스에 속하며, 발급한 사용자의 접근 권한을 사용한다. <br> 다시 말해, PAT이 있으면 내 노션에 접근 할 수 있다.
- 내가 접근할 수 있는 비공개 문서도 API로 읽을 수 있다.
  - 문서를 웹에 공개할 필요는 없다.

<br>

#### :white_check_mark: PAT은 Windows 사용자 환경 변수에서 읽는다.

- 현재는 Windows 사용자 환경 변수 `NotionToken`에 PAT을 저장한다.
- 읽은 값을 private 필드 `_notionToken`에 보관하고 요청마다 사용한다.
- 토큰 자체는 소스 코드나 Resources에 넣지 않는다.

<br><br>

## :fireworks: Notion과의 연결 과정

#### :white_check_mark: 경험 -> 어렴풋 알고 있는 것

- Notion Web Server에게 일단 정상 통신 (이게 네트워크 7계층?) 됐는지 확인 받음
- 그리고 이제 PAT 인증 받으면 무한히 web과 통신한다고 생각했다. 세션이 끊기면
- 요 부분을 내가 대학 때 배운 Network와 연결지으면 되겠다.

<br>

#### :white_check_mark: 실제 통신 흐름

  ```mermaid
  sequenceDiagram
      participant U as Unity (Client)
      participant N as Notion (Server)
      U->>N: TCP SYN
      N-->>U: TCP SYN + ACK
      U->>N: TCP ACK
      Note over U,N: TCP 연결 수립 (3-Way Handshake)
      U->>N: TLS 연결 설정 시작
      N-->>U: TLS 연결 설정 완료
      U->>N: HTTP POST 요청 (PAT + 검색 조건)
      N->>N: PAT 및 접근 권한 검증
      alt 인증 성공 및 요청 정상 처리
          N->>N: 페이지 검색
          N-->>U: HTTP 200 + JSON 응답
      else 인증 또는 권한 검증 실패
          N-->>U: HTTP 오류 응답 (예: 401, 403)
      end
      Note over U,N: 이후 API 요청에도 PAT을 함께 전달
  ```

<br><br>

## :fireworks: Notion과의 연결 과정 - 코드와 네트워크 지식으로 이해

#### :white_check_mark: OSI 3계층과 4계층을 7계층을 코드로 확인

~~~c#
using (var request = UnityWebRequest.Post(NOTION_SEARCH_URL, query, "application/json"))
{
  request.timeout = 30;
  
  request.SetRequestHeader("Authorization", $"Bearer {_notionToken}"); // 얘가 PAT
  request.SetRequestHeader("Notion-Version", "2026-03-11");
  request.SetRequestHeader("Content-Type", "application/json");

  var operation = request.SendWebRequest();

  await UniTask.WaitUntil(() => operation.isDone, 
    cancellationToken: Application.exitCancellationToken);

  if (request.result != UnityWebRequest.Result.Success)
  {
    return null;
  }
~~~

<br>

#### :white_check_mark: 왜 3,4계층인 IP 와 TCP가 더 먼저가 아니지?

> UnityWebRequest.Post()는 POST 방식의 요청 객체를 생성하는 메서드 <br>
> SetRequestHeader도 전송이 아닌 세팅

> SendWebRequest가 OSI 1계층 ~ 7계층을 모두 담당.

<br>

#### :white_check_mark: 10번의 Request를 보낼 때 10개의 UnityWebRequest 객체를 만들고 <br> 1번의 TCP 연결과 10번의 HTTP 요청과 PAT 검증이 일어난다.

- 10번의 HTTP 요청에서 기존 연결을 계속 재사용할 수 있다면 TCP 연결은 한 번만 수립한다.

  ```mermaid
  flowchart TD
      A["SendWebRequest()"] --> B{"재사용 가능한 TCP 연결이 있는가?"}
      B -->|Yes| C["기존 연결 사용"]
      B -->|No| D["새로운 TCP/TLS 연결 수립"]
      C --> E["HTTP 요청 전송 (PAT 포함)"]
      D --> E
      E --> F["HTTP 응답 수신"]
  ```

- Notion API를 호출할 때마다 새로운 `UnityWebRequest` 객체를 만들고 `SendWebRequest()`를 호출한다.
  - TCP 연결이 유지되고 이를 재사용할 수 있다면 3-Way Handshake는 처음 연결할 때 한 번만 수행한다. 
  - 내부 구조에서 스킵되는 것.
  - 10개의 UnityWebRequest 객체를 만들기 때문에 메모리 최적화를 위해 using을 쓰는 것.
- PAT은 TCP 연결의 재사용 여부와 관계없이 HTTP 요청마다 Header에 포함해야 한다.
- :airplane: [OSI 7계층 VS TCP/IP 4계층](../../2.%20Computer%20Science/Network.md#osi-7계층-vs-tcpip-4계층)

<br>

#### :white_check_mark: 왜 귀찮게 HTTP 요청과 PAT 검증을 매 번 해야 하나

- HTTP가 Stateless(무상태) 프로토콜이기 때문
- 독립적인 연결이라고 생각하면 된다. 서로 독립이므로 매 번 인증이 필요한.

> TCP 기반의 HTTP 통신에서는 TCP 연결이 수립되어야 HTTP 메시지를 주고받을 수 있습니다.

<br>

#### :white_check_mark: 회사에서 서버팀과 작업하던 패킷은 개념적으로 HTTP 요청 메시지와 비슷하다. <br> UnityWebRequest가 준비한 HTTP 요청 메시지가 통신 과정에서 여러 IP 패킷으로 나뉘어 전송될 수 있다.

<br><br>

## :sparkles: 요청 실패 원인에 따른 예외 처리

#### :white_check_mark: 경험

- Codex에게 Notion 연동 구현을 맡겼을 때는 요청에 실패하면 `null`을 반환하는 처리만 있었다. <br>
  TCP 연결 실패와 PAT 인증 실패의 차이를 공부하면서, 실패 원인을 구분하여 처리해야겠다고 느꼈다.

<br>

#### :white_check_mark: 실패 원인에 따른 처리

- TCP 연결을 수립하지 못하면 `ConnectionError`가 발생할 수 있다. 이 경우 네트워크 연결 상태를 확인한다.
- 연결에 성공한 뒤 잘못된 PAT을 전달하면 Notion 서버는 HTTP `401 Unauthorized` 응답을 반환하고, UnityWebRequest는 이를 `ProtocolError`로 분류한다. 이 경우 PAT의 유효성을 확인한다.
- :airplane: [UnityWebRequest.Result](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Networking.UnityWebRequest.Result.html) · :airplane: [Notion API 오류 응답](https://developers.notion.com/guides/notion-api/quick-start)

<br><br>

## :airplane: Official Docs

- [Notion — Personal access tokens](https://developers.notion.com/guides/get-started/personal-access-tokens)
- [Notion — API Introduction](https://developers.notion.com/reference/intro)
- [Notion — Search by title](https://developers.notion.com/reference/post-search)
- [Notion — Retrieve your token's bot user](https://developers.notion.com/reference/get-self)
- [Unity — UnityWebRequest.SendWebRequest](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Networking.UnityWebRequest.SendWebRequest.html)