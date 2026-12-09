## :fireworks:  개인 설정

#### :white_check_mark: 플러그인과 자동완성

- Windows의 Rider 설정 폴더는 `%APPDATA%\JetBrains\Rider<버전>`이다.
  - `disabled_plugins.txt`에서 비활성화한 플러그인, `bundled_plugins.txt`에서 기본 제공 플러그인 목록을 확인한다.

<br>

#### :white_check_mark: 자동완성

- :green_circle:**ON**
  - **Show suggestions as your type**
    - 현재 입력 중인 코드를 기반으로 변수, 메서드, 클래스 등의 자동완성 후보를 표시한다.
  - **Preselect the best match to insert it by pressing dot, parentheses, and other keys**

<br>

- :red_circle:**OFF**
  - **Code Completion -> Inline 전체**
    - AI 모델을 기반으로 코드 한 줄 또는 여러 줄을 예측하여 제안한다.
    - 일반적인 자동완성과 달리, 아직 작성하지 않은 코드까지 예측한다.
    - CODEX가 코드 작성을 대부분 하고 있다.
    - 자동완성의 성능이 맘에 들지 않다.

<br>

#### :white_check_mark: Codex와 커밋 메시지

- AI Chat에서 Codex를 선택하고 처음 사용할 때 설치와 인증을 진행한다.
- ChatGPT 계정으로 연결했다면 `Managed by agent`가 표시되는지 확인한다. 업데이트 후 연동이 풀린 경우에는 다시 인증한다.
- 커밋 메시지 자동 생성을 쓸 때는 `Settings → Tools → AI Assistant → Providers & API Keys`에서 JetBrains AI 설정을 확인한다.
- :airplane: [Rider의 Codex 연결 안내](https://www.jetbrains.com/help/ai-assistant/codex-agent.html)

<br>

#### :white_check_mark: C# 검사와 코드 정리

- `Settings → Editor → Inspection Settings → Inspection Severity`에서 C# 검사 강도를 조정한다.
- 편집기에서 특정 검사만 조정할 때는 `Alt+Enter`로 해당 검사의 심각도 설정을 연다. 
- 자동 프로퍼티 제안도 검사 설정에서 필요한 것만 켠다.
- 코드 정리 시 한 줄 제어문에 붙인 중괄호를 유지하도록 불필요한 중괄호 제거 옵션을 끈다.

<br><br>

## :fireworks: 자주 쓰는 단축키

#### :white_check_mark: 내가 기록한 Visual Studio 계열 키맵

- `Settings → Keymap`에서 `Visual Studio` 또는 복사해서 만든 개인 키맵을 선택한다. 
- 아래 키는 개인 기록 기준이며 실제 할당은 Keymap에서 확인한다.

| 동작 | 단축키 |
| --- | --- |
| 선언으로 이동 | `F12` |
| 사용 위치 찾기 | `Shift+F12` |
| 파일·심볼 등 전체 검색 | `Shift` 두 번 |
| 프로젝트 본문 검색 | `Ctrl+Shift+F` |
| 줄 번호로 이동 | `Ctrl+G` |
| 이름 변경 | `Ctrl+R`, `R` |
| 코드 정리 | `Ctrl+Alt+Enter` |
| 브레이크포인트 목록 | `Ctrl+Alt+B` |
| 모든 탭 닫기 | `Ctrl+Shift+F4` |
| 상위·파생 심볼로 이동 | `Alt+Home`, `Alt+End` |

- :airplane: [Rider Windows 키맵 비교](https://www.jetbrains.com/help/rider/Keymaps_Comparison_Windows.html)