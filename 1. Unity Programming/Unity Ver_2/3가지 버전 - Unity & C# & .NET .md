## :fireworks: Unity & C# & .NET은 각각 어디에서 관리할까?

#### :white_check_mark: 박지원 키우기에서 확인한 세 가지 항목

  | 항목 | 현재 값 | 무엇을 결정하나? | 어디에서 관리하나? |
  |---|---|---|---|
  | Unity 에디터 | 6000.0.68f1 | 프로젝트를 열고 빌드하는 엔진 버전 | Unity Hub에서 에디터를 설치하고 프로젝트를 열 버전을 선택한다. |
  | C# 언어 버전 | C# 9.0 | 컴파일할 수 있는 문법 | Unity가 스크립트 컴파일러에 언어 버전을 지정한다. |
  | .NET API 호환성 수준 | .NET Standard 2.1 | 코드에서 참조할 수 있는 기본 API 범위 | Unity가 지원하는 범위에서 Player Settings의 API Compatibility Level로 선택한다. |

<br>

#### :pushpin: Rider나 PC의 .NET SDK를 업데이트하면 달라질까?  NO
- Rider는 Unity가 생성한 프로젝트 파일을 읽어 자동 완성과 코드 검사를 제공한다. 
- Rider에서 새 문법을 인식해도 Unity가 그 문법을 컴파일할 수 있어야 게임에서 쓸 수 있다.
- .NET Standard 2.1은 여러 .NET 구현이 공통으로 제공할 API를 정한 규격이다. PC에 설치한 .NET SDK의 버전과는 별개다.
- :airplane: [예전에 정리한 .NET 버전 — Unity Ver_1의 Unity Version.md](../Unity%20Ver_1/Unity%20Version.md#1-net-version)

<br><br>

## :fire: 개인 프로젝트에서는 나의 성향을 고려해서 <br> LTS 버전이 아닌 항상 최신 버전으로 사용한다. 

#### :white_check_mark: 경험
- 스마트폰 앱도 매일 최신 버전으로 업데이트한다. 
- 새 기술을 빨리 써 보면서 안정성도 챙기고 싶다.
- Unity 7을 쓰면 C# 14를 쓸 수 있고, CLR위에서 동작한다고 하더라.
  - newtonsoft Json이 아닌 공식 microsoft의 Json!

<br>

#### :white_check_mark: 최신 LTS에 머물 때와 새 Update를 따라갈 때의 차이
- **Unity 6의 LTS와 Update는 모두 정식 릴리스이며, 같은 수준의 품질 검증을 거친다.**

  | 비교 항목 | 최신 LTS 유지 | 최신 Update로 전환 |
  |---|---|---|
  | 새 기술 도입 | 다음 LTS까지 기다린다 | 지원하는 Update가 나오면 바로 도입할 수 있다 |
  | 유지보수 | 같은 버전에서 장기간 수정 사항을 받는다 | 다음 릴리스가 나올 때까지 지원받는다 |
  | 프로젝트 마이그레이션 | 드물다 | 지원을 이어가려면 더 자주 옮겨야 한다 |
  | 새 기술을 프로젝트에서 써 볼 기회 | 적다 | 많다 |

- LTS를 선택하면 **같은 엔진 버전으로 오래 유지보수할 수 있는 대신, 새 기술을 도입하는 시점이 늦어진다.**
- :airplane: [Unity 6 릴리스와 지원 정책](https://unity.com/releases/unity-6/support)
