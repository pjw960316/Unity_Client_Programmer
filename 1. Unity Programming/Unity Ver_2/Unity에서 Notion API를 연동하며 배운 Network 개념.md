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

## :fireworks: Notion과의 연결 과정

#### :white_check_mark: 경험

- 어렴풋 알고 있는 것.
- Notion Web Server에게 일단 정상 통신 (이게 네트워크 7계층?) 됐는지 확인 받음
- 그리고 이제 PAT 인증 받으면 무한히 web과 통신한다고 생각했다. 세션이 끊기면
- 요 부분을 내가 대학 때 배운 Network와 연결지으면 되겠다.

<br>

#### :white_check_mark: 실제 통신 흐름

- HTTP/1.1 또는 HTTP/2로 새로운 연결을 수립하는 경우의 흐름이다.

  ```mermaid
  sequenceDiagram
      participant U as Unity (Client)
      participant N as Notion (Server)
      Note over U: 요청 객체에 URL, Header(PAT), Body 설정
      Note over U: SendWebRequest 호출 및 DNS 조회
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


<br>

#### :white_check_mark:
토큰 관리
- 환경 변수란 무엇인가? 똑똑하면서도 어리버리한 컴퓨터를 위해서 미리 경로나 값 등을 지정해 둔 것을 환경 변수(env)라고 할 수 있다.
- 로컬 환경 변수를 이용해서 관리하는 게?

<br><br>

## :fire: PAT은 내 권한으로 Notion API에 접근하기 위한 개인용 토큰이다.
- PAT은 **Personal Access Token**의 약자다.
- PAT은 하나의 워크스페이스에 속하며, 발급한 사용자의 접근 권한을 사용한다. <br> 다시 말해, PAT이 있으면 내 노션에 접근 할 수 있다.
- 내가 접근할 수 있는 비공개 문서도 API로 읽을 수 있다.
  - 문서를 웹에 공개할 필요는 없다.

<br><br>

## :sparkles: Unity와 Notion의 HTTP 통신

- Notion API는 HTTPS 요청을 받고 JSON 형식으로 응답한다. Unity의 기본 기능인 `UnityWebRequest`로 요청할 수 있다.
- SDK는 요청과 응답 처리를 편하게 해주는 라이브러리다. 이번 연습에서는 기존 프로젝트의 UniTask와 UnityWebRequest를 사용하여 PC에서 Notion 서버에 직접 요청한다.

<br><br>

## :sparkles: PAT은 Windows 사용자 환경 변수에서 읽는다.

- 현재는 Windows 사용자 환경 변수 `NotionToken`에 PAT을 저장한다.
- 읽은 값을 private 필드 `_notionToken`에 보관하고 요청마다 사용한다.
- 토큰 자체는 소스 코드나 Resources에 넣지 않는다.

<br><br>

## :sparkles: HTTP 요청의 Content-Type과 Accept

#### :white_check_mark: 경험

- 첫 번째 인자는 Notion의 어느 기능에 요청할지 정하는 주소라고 이해했다. 페이지 검색에서는 주소가 고정되어 있으니, 찾는 대상을 바꾸려면 두 번째 인자를 보면 된다.
- 처음에는 세 번째 인자에 `application/json`을 쓰면 JSON 응답을 달라는 뜻이라고 생각했다.

<br>

#### :white_check_mark: 헤더의 의미

- `Content-Type: application/json`은 내가 보내는 본문의 형식이다. 받고 싶은 응답 형식은 `Accept: application/json`으로 알려줄 수 있다.
- :airplane: [UnityWebRequest.Post 문서](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/networking/unitywebrequest/post#poststring-string-string)

<br><br>

## :sparkles: 부모 페이지와 자식 페이지는 같은 Page 타입이다

#### :white_check_mark: 경험

- 계획표가 `계획표 → 2026년 12월 → 12월 17일`처럼 여러 단계라서, 12월과 12월 17일을 같은 종류의 페이지로 봐도 되는지 궁금했다.
- 확인해 보니 둘 다 `Page`다. 12월 페이지가 부모이고 12월 17일 페이지가 그 아래 자식이다.

<br>

#### :white_check_mark: API에서 확인하는 값

- `object`는 객체 종류다. 두 페이지 모두 `page`이고, `id`는 페이지마다 다르다.
- `parent`는 어디에 속하는지 나타낸다. 12월 17일 페이지의 `parent.page_id`는 12월 페이지의 ID다. 검색에서 같은 제목이 여럿 나오면 부모 ID를 확인해서 원하는 달의 페이지를 고를 수 있다.
- :airplane: [Notion Page 객체](https://developers.notion.com/reference/page) · :airplane: [Notion Parent 객체](https://developers.notion.com/reference/parent-object)

<br><br>

## :sparkles: Unity에서 보낸 요청과 Notion의 검색 결과 확인하기

#### :white_check_mark: 경험

- Notion 페이지를 찾다가 결과가 100개씩 나와 원하는 페이지를 제대로 찾고 있는지 헷갈렸다.
- 생각해 보니 Unity가 클라이언트로서 Notion 서버에 요청을 보내고 응답을 받는 흐름이었다. 예전에 적어둔 클라이언트·서버와 응용 계층 이야기가 이 요청으로 이어졌다. :airplane: [Network](../../2.%20Computer%20Science/Network.md) · :airplane: [Socket & Session](../../2.%20Computer%20Science/Network/Socket%20%26%20Session.md)

<br>

#### :white_check_mark: 요청과 응답에서 볼 것

- 노트 화면을 여는 링크와 데이터를 요청하는 API 주소는 구분한다. 페이지 검색은 `POST /v1/search`로 요청한다.
- `Authorization` 헤더에는 Bearer 토큰을, JSON 본문에는 찾을 제목인 `query`를 넣는다.
- `query`는 제목을 검색하는 조건이다. 생략하면 해당 연결에 공유된 페이지 또는 데이터 소스를 조회한다. `filter`가 `page`이면 페이지만 반환한다.
- `HTTP 200`은 요청이 성공했다는 뜻이다. 찾던 페이지는 `results`의 제목과 ID로 확인하고, 다음 결과가 있는지는 `has_more`로 확인한다.
- :airplane: [Notion — Search by title](https://developers.notion.com/reference/post-search)

<br><br>

## :airplane: Official Docs

- [Notion — Personal access tokens](https://developers.notion.com/guides/get-started/personal-access-tokens)
- [Notion — API Introduction](https://developers.notion.com/reference/intro)
- [Notion — Search by title](https://developers.notion.com/reference/post-search)
- [Notion — Retrieve your token's bot user](https://developers.notion.com/reference/get-self)
- [Unity — UnityWebRequest.SendWebRequest](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Networking.UnityWebRequest.SendWebRequest.html)