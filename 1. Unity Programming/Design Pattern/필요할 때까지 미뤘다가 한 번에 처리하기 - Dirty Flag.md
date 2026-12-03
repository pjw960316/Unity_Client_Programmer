## :fireworks: 필요할 때까지 미뤘다가 한 번에 처리하기 - Dirty Flag

#### :white_check_mark: 경험

- XML 저장 비용을 공부하다가 <br> 여러 변경을 필요할 때까지 모아 두고 한 번에 처리하는 Dirty Flag 패턴에 도달했다.
- Dirty Flag는 '아직 저장할 변경이 있다’는 표시다.
- 저장 시점에 이 표시를 확인하고, 저장에 성공하면 해제한다.

<br><br>

## :fireworks: XML Serialize 과정에서의 Dirty Flag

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

<br>

#### :white_check_mark: 강제 종료 상황에 대해서

- Dirty Flag를 켜 둬도 메모리에만 있던 변경은 게임이 강제 종료되면 사라진다.
- 유실되면 곤란한 정보는 남겨야 하는 시점에 Serialize해서 파일에 저장한다.
- 유실돼도 괜찮은 정보는 저장을 미루거나 생략할 수 있다. <br> 다시 계산할 수 있는 값은 저장된 원본을 Deserialize한 뒤 계산한다.

<br>

#### :white_check_mark: YAGNI 관점으로 보면 <br> Dirty Flag는 실제로 렉이 발생했을 때 만들어 본다.

- 중복 저장이 많다 → 변경이 없을 때 건너뛰거나, 함께 처리해도 되는 변경을 모으는 데 Dirty Flag가 도움이 된다.

> 저장 한 번이 오래 걸린다 → Dirty Flag를 붙여도 한 번에 드는 비용은 그대로입니다. 이 경우에는 직렬화나 파일 쓰기 자체를 살펴봐야 합니다.

> YAGNI 관점에서 중요한 판단은 필요한 시점에 한 번 저장하는 구조로 시작하고, 줄일 수 있는 저장이 확인됐을 때 Dirty Flag를 도입한다는 겁니다.