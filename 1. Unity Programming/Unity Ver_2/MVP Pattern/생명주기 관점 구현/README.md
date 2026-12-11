## :sparkles: UI의 Open과 Close

#### :white_check_mark: Open은 View에서 시작한다

- UI GameObject에 붙은 `MonoBehaviour` 컴포넌트가 View다. View가 초기화될 때 Presenter 생성을 요청한다.

  ```mermaid
  flowchart TD
      A["게임 실행"] --> B["UI GameObject 생성"]
      B --> C["View 초기화 (Awake)"]
      C --> D["View가 Presenter 생성 요청"]
      D --> E["PresenterManager가 Presenter 생성 및 연결"]
      E --> F["UI 사용"]
  ```

<br>

#### :white_check_mark: Close는 Presenter에서 시작한다

- 사용자가 UI를 닫으면 View는 닫기 요청을 전달한다. Presenter가 그 요청을 받아 `Close()`를 호출한다.

  ```mermaid
  flowchart TD
      A["사용자가 닫기 버튼 클릭"] --> B["View가 Presenter에 닫기 요청 전달"]
      B --> C["Presenter가 Close() 호출"]
      C --> D["Presenter가 View에 ClosePopup() 호출"]
      D --> E["View가 구독 정리 후 GameObject 파괴 예약"]
      E --> F["Presenter가 자기 구독 해제 및 등록 제거"]
      F --> G["Unity가 View의 GameObject 파괴"]
  ```

