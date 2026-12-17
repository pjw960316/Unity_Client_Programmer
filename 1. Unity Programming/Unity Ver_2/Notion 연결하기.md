# Notion 연결하기

## :airplane: Official Docs

- [Notion — Personal access tokens](https://developers.notion.com/guides/get-started/personal-access-tokens)
- [Notion — API Introduction](https://developers.notion.com/reference/intro)
- [Notion — Search by title](https://developers.notion.com/reference/post-search)
- [Notion — Retrieve your token's bot user](https://developers.notion.com/reference/get-self)
- [Unity — UnityWebRequest.SendWebRequest](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Networking.UnityWebRequest.SendWebRequest.html)

<br><br>

## :sparkles: 이슈 추적

#### :one: 검색어를 큰따옴표로 감싸니 원하는 페이지를 찾았다

- `12/17 (목) [개발 몰두]` 페이지를 찾으려는데 검색 결과가 100개씩 나와, 요청이 들어간 것과 원하는 페이지가 검색된 것을 어떻게 확인해야 할지 헷갈렸다.
- 검색어를 `12/17 (목)`으로 줄이고 큰따옴표로 감싸서 보냈더니 원하는 페이지가 나왔다.

  ```csharp
  RequestNotionPage("\"12/17 (목)\"").Forget();
  ```

- C#의 `\"`는 문자열 안에 큰따옴표 한 글자를 넣는다. 그래서 Notion이 받는 `query` 값에는 `"12/17 (목)"`처럼 큰따옴표가 실제로 들어간다.

<br>

#### :two: 12월 페이지를 검색했는데 하위 일간 페이지도 나왔다

- `2026년 12월` 페이지 한 건을 찾고 싶었는데, 검색 결과에 그 아래의 `12/01` 같은 일간 페이지까지 들어왔다.
- 큰따옴표 없이 `2026년 12월`을 검색했을 때 첫 응답 100개 중 20개가 12월의 직접 하위 페이지였고, `12/01`도 포함됐다. 100개는 한 번에 받은 결과 수였고, `has_more: true`여서 다음 결과도 남아 있었다.
- 실제 API에서 검색어를 `"2026년 12월"`로 보냈더니 결과가 23개였다. 그중 `parent.page_id`가 12월 페이지인 항목은 20개였고 `12/01`도 포함됐다.
- `filter`에 `{"property":"object","value":"page"}`를 추가해 다시 요청해도 23개였고 `12/01`도 들어 있었다. 이 필터는 결과를 페이지 타입으로 제한한다. 월간 페이지 한 건을 고를 때는 응답에서 제목을 확인하고, 같은 제목이 있으면 부모 ID도 확인한다.
- 하위 내용을 읽으려면 해당 페이지 ID로 `GET /v1/blocks/{page_id}/children`을 호출한다. 검색 응답에서 하위 페이지가 함께 나온 것은 이번 요청에서 관찰한 결과다. :airplane: [Notion 제목 검색](https://developers.notion.com/reference/post-search) · :airplane: [Notion 하위 블록 조회](https://developers.notion.com/reference/get-block-children)

<br><br>

## :fire: 토큰 관리
- 환경 변수란 무엇인가? 똑똑하면서도 어리버리한 컴퓨터를 위해서 미리 경로나 값 등을 지정해 둔 것을 환경 변수(env)라고 할 수 있다. 
- 로컬 환경 변수를 이용해서 관리하는 게?

<br><br>

## :fire: PAT은 내 권한으로 Notion API에 접근하기 위한 개인용 토큰이다.
- PAT은 **Personal Access Token**의 약자다.
- PAT은 하나의 워크스페이스에 속하며, 발급한 사용자의 접근 권한을 사용한다. <br> 다시 말해, PAT이 있으면 내 노션에 접근 할 수 있다.
- 내가 접근할 수 있는 비공개 문서도 API로 읽을 수 있다. 
  - 문서를 웹에 공개할 필요는 없다.

<br><br>

## :sparkles: Unity에서 Notion에 연결하기 위해 별도 SDK를 반드시 설치해야 하는 것은 아니다.

- Notion API는 HTTPS 요청을 받고 JSON 형식으로 응답한다.
- Unity의 기본 기능인 `UnityWebRequest`로 요청할 수 있다.
- SDK는 요청과 응답 처리를 편하게 해주는 라이브러리다. 직접 HTTP 요청을 보내도 된다.
- 이번 연습에서는 기존 프로젝트의 UniTask와 UnityWebRequest를 사용한다.
- 별도의 내 서버 없이 PC에서 Notion 서버에 직접 요청한다.

<br><br>

## :sparkles: PAT은 Windows 사용자 환경 변수에서 읽는다.

- 현재는 Windows 사용자 환경 변수 `NotionToken`에 PAT을 저장한다.
- `EnvironmentVariableTarget.User`를 지정해 사용자 영역의 값을 읽는다.
- 읽은 값을 private 필드 `_notionToken`에 보관하고 요청마다 사용한다.
- 토큰 자체는 소스 코드나 Resources에 넣지 않는다.

~~~c#
_notionToken = Environment.GetEnvironmentVariable("NotionToken", EnvironmentVariableTarget.User);
~~~

<br><br>

## :sparkles: UnityWebRequest에 목적에 맞는 API URL과 HTTP 메서드를 지정한다.

- `UnityWebRequest`는 한 번의 HTTP 요청을 처리하는 객체다.
- 노트 화면을 여는 링크와 데이터를 요청하는 API 주소는 구분한다.
- `GET /v1/users/me`는 PAT을 발급한 사용자 정보를 확인하는 요청이다.
- 이번에 필요한 페이지 정보는 `POST /v1/search`로 검색해서 받아왔다.
- URL과 HTTP 메서드를 지정하고, PAT을 헤더에 넣은 뒤 `SendWebRequest()`로 전송한다.

~~~c#
using (var request = new UnityWebRequest(NOTION_SEARCH_URL, "POST"))
{
    // 인증 헤더와 검색 조건 JSON을 설정한 뒤 요청한다.
}
~~~

<br><br>

## :sparkles: UnityWebRequest.Post의 세 인자

#### :white_check_mark: 경험

- 첫 번째 인자는 Notion의 어느 기능에 요청할지 정하는 주소라고 이해했다. 페이지 검색에서는 주소가 고정되어 있으니, 찾는 대상을 바꾸려면 두 번째 인자를 보면 된다.
- 처음에는 세 번째 인자에 `application/json`을 쓰면 JSON 응답을 달라는 뜻이라고 생각했다.

<br>

#### :white_check_mark: Notion 페이지 검색에 대입하기

- **첫 번째 인자**는 요청 주소다. 제목 검색은 `/v1/search`로 보낸다.
- **두 번째 인자**는 요청 본문이다. JSON의 `query`에 찾을 제목을 넣고, Unity는 그 JSON 문자열을 UTF-8 바이트로 바꾼다.
- **세 번째 인자**는 `Content-Type` 헤더 값이다. `application/json`은 내가 보내는 본문의 형식이다. 받고 싶은 응답 형식은 `Accept: application/json`으로 알려줄 수 있다.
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

## :sparkles: 페이지 정보는 Search API로 제목을 검색해서 찾는다.

- API 주소: `https://api.notion.com/v1/search`
- HTTP 메서드: `POST`
- `query`에 검색할 제목을 넣고, `filter`로 페이지만 검색하도록 지정한다.
- 공식 문서에서 요청 주소, HTTP 메서드, 헤더, JSON 본문, 응답 형식을 확인할 수 있었다.
- 검색 조건 JSON을 `RequestNotionPage(string requestJson)`에 전달했다.

### 예시: 제목에 2026년 10월이 포함된 페이지 검색

~~~json
{
  "query": "2026년 10월",
  "filter": {
    "property": "object",
    "value": "page"
  }
}
~~~

~~~c#
var requestJson = "{\"query\":\"2026년 10월\",\"filter\":{\"property\":\"object\",\"value\":\"page\"}}";
RequestNotionPage(requestJson).Forget();
~~~

- `query`는 페이지의 제목을 검색한다. 본문이나 날짜 속성을 검색하는 조건은 아니다.
- 검색 결과의 페이지 정보에서 `id`와 속성 등을 확인할 수 있다.
- 페이지 본문은 블록으로 구성되며, 본문을 읽으려면 검색 결과의 페이지 ID로 별도 블록 조회를 해야 한다.

<br><br>

### :sparkles: `query`를 생략했을 때

> If no query param is provided, then the response contains all pages or data_sources that have been shared with the connection.

- `query`를 생략하면 제목 조건 없이, 해당 연결에 공유된 페이지 또는 데이터 소스를 조회한다.
- `filter`를 `"page"`로 지정했다면 그중 페이지만 반환한다.
- :airplane: [Notion — Search by title](https://developers.notion.com/reference/post-search)

<br><br>

## :sparkles: Unity에서 보낸 요청과 Notion의 검색 결과 확인하기

#### :white_check_mark: 경험

- Notion 페이지를 찾다가 결과가 100개씩 나와 원하는 페이지를 제대로 찾고 있는지 헷갈렸다.
- 생각해 보니 Unity가 클라이언트로서 Notion 서버에 요청을 보내고 응답을 받는 흐름이었다. 예전에 적어둔 클라이언트·서버와 응용 계층 이야기가 이 요청으로 이어졌다. :airplane: [Network](../../2.%20Computer%20Science/Network.md) · :airplane: [Socket & Session](../../2.%20Computer%20Science/Network/Socket%20%26%20Session.md)

<br>

#### :white_check_mark: 요청과 응답에서 볼 것

- **요청**은 `POST /v1/search`로 보낸다. `Authorization` 헤더에는 Bearer 토큰을, JSON 본문에는 찾을 제목인 `query`를 넣는다.
- **응답**의 `HTTP 200`은 요청이 성공했다는 뜻이다. 찾던 페이지는 `results`의 제목과 ID로 확인한다. 100개는 이번 응답에 담긴 결과 수이고, 다음 묶음이 있는지는 `has_more`로 확인한다.
