## :sparkles: Open에서 Presenter가 연결되는 View

#### :white_check_mark: 경험

- UI가 열릴 때 View가 먼저 만들어지고, Screen이 초기화되면서 Presenter 생성을 요청하는 흐름으로 이해했다.
- UI Presenter의 기반에서는 연결된 View를 Screen 타입으로 들고 있도록 하고 싶다. 이렇게 하면 Presenter가 관리하는 화면의 범위가 타입에 드러난다.
- Widget은 자체 Presenter를 두지 않는다. Screen의 자식으로 배치된 Widget은 그 Screen이 파괴될 때 함께 파괴된다.

