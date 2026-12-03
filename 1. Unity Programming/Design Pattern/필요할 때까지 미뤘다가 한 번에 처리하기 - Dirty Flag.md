## :fireworks: 필요할 때까지 미뤘다가 한 번에 처리하기 - Dirty Flag

#### :white_check_mark: 경험

- XML 저장 비용을 공부하다가 <br> 여러 변경을 필요할 때까지 모아 두고 한 번에 처리하는 Dirty Flag 패턴에 도달했다.

<br>

#### :white_check_mark: XML 저장에서의 Dirty Flag

- Dirty Flag는 '아직 저장할 변경이 있다’는 표시다.
- 저장 시점에 이 표시를 확인하고, 저장에 성공하면 해제한다.

<br>

#### :white_check_mark: 고민 지점

- Dirty Flag는 어디서 관리해야 할까?
  - 전문 싱글턴 매니저?
  - 각각의 클래스? 핸들러 추가?
- Dirty Flag는 어떤 xml 데이터가 변경될 때 적용해야 할까?
  - 데이터의 중요도?
  - 렉의 유무?
- Dirty Flag가 True지만 게임이 강제 종료된다면 데이터는 유실될텐데?
  - 유니티는 이에 대한 해법을 제공하는가?

<br>

#### :white_check_mark: 각각의 클래스에 있는 게 맞다고 판단

- 책임 범위는 적은 게 좋으니.
