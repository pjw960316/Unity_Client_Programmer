## :sparkles: 같은 C#을 쓰는데 왜 서버팀은 새 문법을 먼저 쓸 수 있었을까?

#### :white_check_mark: 경험
- 회사에서 Unity를 쓰지 않는 서버팀은 최신 C#을 사용했고, 새로운 기술을 도입하는 속도도 빨랐다.<br>
  같은 C#을 쓰는 우리 Unity 클라이언트팀은 새 문법을 바로 써 볼 수 없었다. 나는 그게 늘 아쉬웠다.
- 당시에는 프로젝트의 Unity 버전을 한 번 올리는 것도 큰일이었다.<br>
  지금은 혼자 만드는 ‘박지원 키우기’에서 최신 C#과 .NET을 써 보고 싶다.

<br>

#### :white_check_mark: C# 버전은 어디서 결정될까?
- Unity를 쓰지 않는 .NET 프로젝트에서는 팀이 대상 .NET 버전과 SDK를 선택할 수 있다. 이 선택에 따라 기본 C# 버전도 달라진다.
- Unity 프로젝트에서는 에디터가 게임 스크립트를 컴파일한다. 내가 설치한 Unity가 어떤 C# 문법과 .NET API를 지원하는지부터 확인해야 한다.
- :airplane: [Microsoft의 대상 프레임워크와 기본 C# 버전](https://learn.microsoft.com/ko-kr/dotnet/csharp/language-reference/language-versioning)

<br><br>

## :sparkles: Unity, C#, .NET은 각각 어디에서 관리할까?

#### :white_check_mark: 박지원 키우기에서 확인한 세 가지 항목
- 2026년 12월 30일에 프로젝트 설정과 Unity가 실제로 사용한 컴파일 옵션을 확인했다.

  | 항목 | 현재 값 | 무엇을 결정하나? | 어디에서 관리하나? |
  |---|---|---|---|
  | Unity 에디터 | 6000.0.68f1 | 프로젝트를 열고 빌드하는 엔진 버전 | Unity Hub에서 에디터를 설치하고 프로젝트를 열 버전을 선택한다. |
  | C# 언어 버전 | C# 9.0 | 컴파일할 수 있는 문법 | Unity가 스크립트 컴파일러에 언어 버전을 지정한다. |
  | .NET API 호환성 수준 | .NET Standard 2.1 | 코드에서 참조할 수 있는 기본 API 범위 | Unity가 지원하는 범위에서 Player Settings의 API Compatibility Level로 선택한다. |

<br>

#### :pushpin: Rider나 PC의 .NET SDK를 업데이트하면 달라질까?
- Rider는 Unity가 생성한 프로젝트 파일을 읽어 자동 완성과 코드 검사를 제공한다. Rider에서 새 문법을 인식해도 Unity가 그 문법을 컴파일할 수 있어야 게임에서 쓸 수 있다.
- .NET Standard 2.1은 여러 .NET 구현이 공통으로 제공할 API를 정한 규격이다. PC에 설치한 .NET SDK의 버전과는 별개다.
- :airplane: [예전에 정리한 .NET 버전 — Unity Ver_1의 Unity Version.md](../Unity%20Ver_1/Unity%20Version.md#1-net-version)
- :airplane: [Rider가 C# 버전을 확인하는 방법](https://www.jetbrains.com/help/rider/File_Scoped_Namespaces.html) · :airplane: [Unity의 .NET API 호환성 수준](https://docs.unity.com/en-us/engine/6000.0/manual/programming-environment/overview-of-dot-net-in-unity/dotnet-profile-support)

<br><br>

## :sparkles: Unity는 항상 LTS를 선택해야 할까?

#### :white_check_mark: Unity 6의 정식 릴리스 선택 기준
- Unity 6에서는 LTS와 Update 모두 실제 게임 제작에 쓸 수 있다. 어느 정도 기간 동안 같은 버전을 유지할지, 지금 필요한 기능이 있는지에 따라 선택한다.
  - **LTS**는 한 버전에 오래 머물며 수정 사항을 받기 좋다. 출시를 앞두고 버전을 고정하거나 라이브 서비스를 운영할 때 적합하다.
  - **Update**는 개발 중에 새 기능이나 플랫폼 지원이 필요할 때 고려한다. 다음 릴리스가 나오면 지원이 끝나므로 이후 업데이트 일정도 함께 잡아야 한다.
- :airplane: [Unity 6 릴리스와 지원 정책](https://unity.com/releases/unity-6/support)

<br>

#### :white_check_mark: 최신 LTS로 올리면 최신 C#을 쓸 수 있을까?
- **Unity 6.7 LTS**에서도 C# 9를 사용한다. 현재 쓰는 6.0 LTS의 일반 지원이 끝났으므로 6.7로 옮길 이유는 있지만, 새 C# 문법을 쓰려는 목적은 달성할 수 없다.
- **Unity 7**은 차세대 엔진을 가리키고 **Alpha**는 정식 출시 전의 단계를 뜻한다. 7.0 Alpha 22부터 Android를 포함한 지원 플랫폼에서 .NET 10과 C# 14를 시험할 수 있다.
- :airplane: [Unity 6.7의 C# 언어 버전](https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/overview-of-dot-net-in-unity/csharp-compiler) · :airplane: [Unity 7.0 Alpha 22 발표](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338/106)

<br>

#### :white_check_mark: 박지원 키우기에서 검토할 방법 (Codex 제안)
- 연휴에 집 PC에서 프로젝트 복사본으로 먼저 시험한다. 6.7 LTS로 옮길 때는 기존 XML 저장 데이터가 열리는지, Android 실기기에서 로컬 알림이 동작하는지 확인한 뒤 노트북도 같은 버전으로 맞춘다.
- C# 14를 경험하는 게 목적이라면 Unity 7 Alpha의 별도 실험 프로젝트에서 먼저 써 본다.

<br><br>

## :sparkles: .NET에서 지원하는 JSON 라이브러리가 Unity에 보이지 않았던 이유

#### :white_check_mark: 경험
- Microsoft의 문서를 보고 박지원 키우기에서 `System.Text.Json`을 써 보고 싶었다.<br>
  프로젝트에서 바로 쓸 수 없어서 처음에는 .NET 버전이 낮은 탓이라고 생각했다.

<br>

#### :white_check_mark: 패키지의 지원 범위와 프로젝트의 참조 목록
- `System.Text.Json`의 NuGet 패키지는 .NET Standard 2.0 이상을 지원한다. 박지원 키우기의 .NET Standard 2.1도 이 범위에 들어간다.
- 당시 Unity가 컴파일할 때 참조한 목록에는 `Newtonsoft.Json`만 있었고 `System.Text.Json`은 없었다. 호환되는 패키지도 프로젝트에서 참조해야 사용할 수 있다.
- :airplane: [Microsoft의 System.Text.Json 지원 범위](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/migrate-from-newtonsoft) · :airplane: [이어서 공부할 JSON](XML%20%26%20JSON/JSON.md)
