| Data  | Structure  | &  Algorithm |
| ----- | ---------- | ------------ |
2021/11/19  ~
박지원

서론
| - ‘Data Structure And  | Algorithm 구글 번역’을  | 읽습니다. |
| ---------------------- | ------------------ | ----- |
- 그  후에  ‘Data  Structure  And Algorithm 원서’의 내용을  다시  읽고  필기합니다.
- 윤성우 자료구조를 참고합니다.
| - 자료구조에 대한 깊은 이해를 위해 다시 한 번  |     | 공부합니다. |
| ---------------------------- | --- | ------ |
- 구글  번역은  완벽하지  않아  읽기가  쉽지 않고  , 원서의  내용이  윤성우  자료구조와  맥락이  비슷하
여  윤성우 자료구조를 기반으로  공부했습니다.

목차
1강_Introduction
2강_Array
| 3강_Lists  | ,  Vector |          |
| --------- | --------- | -------- |
| 4강_Stack  | ,  Queue  | ,  Deque |
| 5강_Map    | ,  Set    |          |
6강_Tree

<1강_Introduction>

<STL 자료구조 분류>
- multiset은 #include <set>을 선언하면 사용할 수 있습니다.
- multimap은 #include <map>을 선언하면 사용할 수 있습니다.
- unordered_multiset은 #include <unordered_set>을 선언하면
사용할 수 있습니다.
- unordered_multimap은 #include <unordered_smap>을 선언
하면 사용할 수 있습니다.
- Reference : https://www.cplusplus.com/reference/stl/

<2강_Array>
1. C#에서 배열은 왜 Heap에 저장될까?
2. 배열의 선언 방식에 따른 메모리 위치
3. 배열은 메모리에 연속적으로 데이터가 저장됩니다. (stack , data , heap 영역에서 모두 마찬가지)
4. index의 기준이 1인 문제
- index를 1부터 주어주는 문제가 종종 존재합니다. 그 때 vector를 사용할 경우 v[0]에 쓰레기 값을 넣어주고 복잡해지기 때문에 arr를 이용하고
arr[1]부터 문제 전체를 생각합니다.
- 구현은 결국 흐름이기 때문에 문제에서 주어진 대로 구현하면 됩니다.

<3강_Lists , Vector>
1. Array vs Linked-List
*** Array와 Vector는 완벽히 동일하지는 않지만 동일하게 생각해도 무방합니다. ***
1) 정의

2) 차이점
- Array는 연속적으로 데이터를 저장하지만 , Linked-List는 흩
어져서 데이터를 저장하고 포인터로 연결합니다.
- 포인터를 저장하기 때문에 단순히 생각하면 Linked-List가 메
모리를 더 많이 사용할 것 같지만 , 개수가 자주 변하는 데이터
의 경우 Array는 과하게 많은 메모리를 할당하지만 Linked-List
는 1대1로 메모리를 할당하기 때문에 더 유연합니다.
- Array는 index를 통해 원소를 바로 찾을 수 있으나 ,
Linked-List는 traverse(횡단)해야 합니다.
- Array의 연속적인 성질 때문에 캐시에서 유리합니다.

3) Array의 메모리 효율성이 떨어질 수 있는 이유
- 기존의 Array 나 Vector에 할당된 메모리 보다 많은 데이터가 저장되어야 한다면 미리 동적 할당을 하기 때문에 비효율성이 발생합니다.

2. Vector를 미리 할당 하는 3가지 기술
1) 초기화
- 첫 번째 방식은 capacity 자체를 추가로 더 할당해줍니다.
- 두 번째 방식은 size == capacity로 합니다. 만약 10001번째 원소를 추가하려면 capacity를 늘리는 오버헤드가 발생합니다.
2) reserve
- capacity가 증가되는 것을 보면 메모리는 할당하지만 초기화되지 않은 상태로 둡니다.
- size 자체는 0이므로 값 할당은 불가능합니다.

3) resize
- 메모리도 할당하고 , size도 할당되므로 값을 넣을 수 있습니다.

| <4강_Stack ,  | Queue  | , Deque> |     |     |     |     |     |     |
| ------------ | ------ | -------- | --- | --- | --- | --- | --- | --- |
1. Stack & Queue
- 자료구조의 모든 원소를 나열하려면 pop()을 통해 빼고 top() OR front() OR back()으로 확인하는 방법 밖에 없습니다.
- 다시 말해 , range based for문으로 원소를 나열 할 수 없습니다.
<Stack과 Queue에서 실수하기 좋은 자료구조 전체 원소 탐색>
- 위의 반복문을 사용 하면 올바르게 Queue의 모든 원소를 탐색합니다.
|     |     |     | -  아래의  반복문을  | 사용  하면  | q3.size()가  | 계속  감소하기  | 때문에  반복문이  | 의도한  |
| --- | --- | --- | ------------- | ------- | ----------- | --------- | ---------- | ---- |
대로 동작하지 않아 모든 원소를 탐색하지 못합니다.

2. Deque (=Double Enabled Queue)
= Queue와 Vector의 단점을 보완해서 만든 Sequence 자료구조
- 간단한 구조가 요구되는 문제에서는 Vector OR Queue를 사용하지만 , 조금 더 복잡한 경우 완벽한 상위호환인 Deque을 사용합시다.
ex) {1,2,3,4,5}를 Queue로 만들면 push와 pop을 통해 오른쪽으로 밀 수 있지만(ex : 5,1,2,3,4) 왼쪽으로는 밀 수 없습니다. 그러나 Deque은 양방
향 모두 가능합니다.
- Deque의 가장 큰 장점은 Vector와 90% 이상 method가 같으면서 Queue의 기능이 추가된 것 입니다. (Vector 앞부분에 push , pop 가능)

3. priority_queue
1) STL
- priority_queue는 #include <queue> 헤더에 존재합니다.
- queue와 사용방식은 비슷하나 queue에서 pop 되는 순서를 개발자가 직접 지정할 수 있습니다.
2) 기본
- 간단한 선언을 통해 작은 순서, 큰 순서는 해결할 수 있습니다.
3) 사용자 지정 순서는 Deque으로 해결합니다.
- 만약 사용자가 지정한 순서대로 담는 자료가 나온다면 Cmp 같은 함수를 만들어서 해결 할 수 있을 것 같지만 priority_queue에서는 그 방식이
복잡하고 실전에서 사용하지 못할 것 같습니다.
- 그러므로 deque을 이용합시다. deque은 기존처럼 사용자 지정 함수에 대한 정렬이 자유롭습니다.
- 만약 priority_queue 대신 deque을 사용해서 풀지 못하는 문제를 발견하면 현재 문서를 개선합니다.

<5강_Map , Set>
1. Map
*** Set은 Map과 동일하나 value가 없는 차이만 존재하기 때문에 필기 하지 않았습니다. ***
1) Map 선언
2) Map 데이터 추가
3) Map 데이터 전체 출력

4) Key로 삭제
5) Key가 map에 존재하는지 확인하기

6) Value로 Key 찾기
- Value로 key를 찾는 경우는 Find의 log(n) 이점을 살리지 못하고
n의 시간으로 찾기 때문에 좋은 방식은 아닙니다. 하지만 필요한 경
우에는 사용합니다.
7) 해당 Key의 Value 변경 (map도 결국 first와 second를 사용하면 값을 변경할 수 있고 , auto를 사용하는 경우 반드시 &을 붙여야 합니다.)
8) 해당 Value의 Key 변경 : 2단계

9) 출력결과
10) Find의 시간복잡도 (Set과 동일)

2. map 안에 자료구조 넣기
1) map의 독특한 성질
- 이런 방식으로 추가가 가능합니다.
2) 응용
- 위의 방식을 응용하면 이렇게 가능합니다.
- 이건 안 됩니다.

3. Unordered_map
- Find가 O(1)이므로 Find에 매우 유리합니다.
- Key를 기준으로 하여금 자동으로 정렬되지 않습니다.
- Sort로 정렬이 불가능합니다.
- 동일한 방식으로 unordered_set이 존재합니다.

- Reference : https://en.cppreference.com/w/cpp/container/unordered_map

4. Unordered_Map을 깊게 이해하기 위한 Hash Table의 개념
*** C++에서는 Unordered_set 과 Unordered_map으로 STL에 존재하고 있으며 , 아래의 내용은 STL의 근간인 Hash에 대한 설명입니다. ***
1) 정의
- Map과 동일하게 Key 와 Value로 구성된 자료구조
- 원하는 key의 value를 얻는데 걸리는 시간은 O(1)입니다.
- Hash Table에 데이터를 추가하는데 걸리는 시간도 O(1)입니다.
ex) pizza의 가격을 찾고 싶으면 key로 ‘pizza’를 검색하면 value로 ‘10’을 리턴 합니다.

2) 어떻게 이렇게 빠를까?
- Hash Table에는 Key , Value 말고도 내부적으로 Hash Function과 Index-Value 구조의 배열이 존재합니다.
- Hash Function은 (Key , Value)를 입력 받고 훌륭하게 개발된 Hash Function에 따라서 Index를 출력합니다.
- 출력으로 받은 Index를 Value와 연결시켜서 Index-Value 구조의 배열을 구현합니다.
- 그 결과 , 개발자가 Hash Table에 Key를 Input으로 던져 주면 Hash Function을 이용해서 연산을 해서 Index를 찾고 (여기서 1의 시간 복잡도
를 사용) Index에 연결된 Value를 Output으로 Return 합니다.

3) Hash Table의 장단점

4) Hash Table의 충돌을 해결하는 방법
- OS에서 배웠나? 어디서 배움 , 그거 보고 필기
5) 개발자가 원하는 어떤 아이템이 자료구조에 존재하는지 찾고 싶을 때
- 지금까지는 O(log n)인 Set에서 Find를 통해 찾았습니다.
- 하지만 , Key에 아이템을 저장하고 , Value로 True를 저장하면 O(1)인 Hash Table에서 바로 찾을 수 있습니다.
- Reference : https://www.youtube.com/watch?v=HraOg7W3VAM

<6강_Tree>
1. Tree
= 가계도와 같은 계층적인 구조를 표현할 때 사용할 수 있는 자료구조
- 기존의 다른 자료구조들은 데이터를 저장하고 꺼내는 것에 초점을 두었다면 트리는 데이터의 표현에 초점을 두어야 합니다.
- 가지를 늘려가며 뻗어나가는 자료구조
- Tree의 노드의 개수가 N개 일 때 간선의 개수는 N-1개
- Tree는 Heap(자료구조)같은 방식처럼 배열로 구현할 수 있고 , pointer_1에 left 자식과 pointer_2에 right 자식을 저장하는 linked-list 방식으
로 구현할 수 있습니다.
<기본 용어>

2. Binary Search Tree (이진 탐색 트리)
1) Binary tree vs Binary Search tree
| -  최대  2개이므로  | 자식이  0개  | 또는  1개여도  |
| ------------- | -------- | --------- |
Binary Tree를 만족합니다.

2) BST 개념
- ‘왼쪽 자식의 값 < 부모 노드의 값 < 오른쪽 자식 노드의 값’ 성질을 이용하면 빠르게 원하는 값을 찾을 수 있습니다.
- 중복된 노드가 없어야 합니다.

3) BST 구현
① 개념적 구현
- 최초의 노드는 루트에 삽입합니다.
- 그 후에 입력 값으로 들어오는 노드는 루트부터 크기를 비교하며 아래로 내려가 올바른 위치에 저장합니다.
- 올바르게 노드를 추가하면 무한하게 BST가 유지됩니다.

② 프로그래밍 구현 (배열)
- Vector 같은 자료구조는 STL이 존재하고 프로그래밍 구현이 간단하기에 직관적으로 이해가 갔으나 Tree는 STL도 없고 , 프로그래밍 구현이 익
숙하지 않았습니다.
- Tree는 무엇인가를 저장하고 꺼내야 한다는 관점으로 바라보는 자료구조가 아니라 무엇인가를 표현하는 자료구조이므로 위의 생각은 당연합니다.
- 그러나 , 배열을 통해 Tree를 표현하고 구현할 수 있습니다.
- 다음과 같이 배열의 Index에 대한 규칙을 만들어 , 해당 Index에는 어떤 노드가 들어갈지 설정하면 배열로 트리를 표현할 수 있습니다.
③ 프로그래밍 구현 (링크드 리스트)

4) BST 순회
- 자신 방문 및 출력을 print의 P라고 합니다.
- 왼쪽 자식 방문을 Left의 L이라고 합니다.
- 오른쪽 자식 방문을 Right의 R이라고 합니다.
- 순회의 구분은 P의 위치입니다.
- 모든 순회는 L을 R 보다 먼저 하기로 약속했습니다.
- 전위 순회 = PLR
- 중위 순회 = LPR
- 후위 순회 = LRP
- 재귀적으로 순회를 천천히 생각해봅시다.
5) BST의 시간복잡도와 단점
- 저장 순서에 따라 트리의 불균형이 발생할 수 있어 탐색의 성능에 큰 차이를 보이는 단점이 존재합니다.
- 불균형이 심각하면 탐색의 시간복잡도가 매우 증가하여 선형탐색과 같은 O(N)의 시간 복잡도를 갖게 됩니다.

3. 자동으로 균형을 맞추는 Balanced Binary Search Tree (균형 이진 탐색 트리)
- BST처럼 노드를 삽입하지만 , 삽입 과정에서 자동으로 트리의 균형을 맞추기 위해 조작을 하는 Binary Search Tree
1) Red-Black Tree
- 삽입과 삭제에 유리합니다.
- 모든 노드를 트리에 삽입할 때 루트를 제외하고는 항상 붉은 색으로 삽입합니다. 삽입할 때 마다 위의 5가지 조건 중 1개라도 만족하지 않는다면
re-coloring(노드의 색을 변경) OR re-constructing(노드의 자리 변경)을 통해 Red-Black Tree를 유지하도록 합니다.
- STL의 set과 map은 Red-Black tree로 구현되어 최악의 경우에도 log(n)의 탐색을 보장합니다.

2) AVL (Adelson-Velsky and Landis)
① 선행 개념
<Height (높이)>
- Leaf 노드의 높이는 0 이며 , Null 노드의 높이는 -1입니다.
- 부모 노드의 높이는 Max(left 자식의 높이 , right 자식의 높이) + 1
<Balanced Factor (균형도)>
- Leaf 노드의 균형도는 항상 0입니다.
- 부모 노드의 균형도 = 좌측 자식 노드의 높이 - 우측 자식 노드의 높이
- 균형도는 부호가 존재하므로 양수라면 좌측에 쏠린 트리이고 , 음수라면 우측에 쏠린 트리가 됩니다.
② 균형도를 이용한 AVL
- 균형도를 이용하여 삽입과 삭제 시에 트리의 균형을 맞춥니다.
- 트리의 균형도가 -1 , 0 , 1 이면 균형 트리입니다
- 균형도를 유지하며 BST를 구현합니다.
- 탐색에 유리합니다.

<7. 전체적인 내용>
1. 자료구조 복사
1) 기본 문법
- 문법 : 복사를 하려는 자료구조 = 복사를 당하는 자료구조
- 일반 배열은 memcpy를 사용해서 복사합니다.

2) Copy(3)
1) Question
2) Answer : ‘v2 = v1’만 사용합시다.

2. == 비교
- ‘==’ 으로 두 자료구조가 같은지 비교할 수 있습니다.

3. 시간복잡도

- 세부적인 시간 복잡도 : https://alyssaq.github.io/stl-complexities

4. 중첩 자료구조 (Nested)
1) 개요
- 자료구조 안에 자료구조를 넣는 형식은 매우 빈번하게
사용됩니다.
| -  좌측의  작성한  | 코드처럼  | 중첩된  자료구조를  | 구현합시 |
| ------------ | ----- | ----------- | ---- |
다.
- 출력할 때 ranged for문과 auto 그리고 이중 for문을
| 사용하면  쉽게  | 자료구조  전체  | 자료를  탐색할  | 수  있습니 |
| --------- | --------- | --------- | ------ |
다.

2) 중첩 자료구조에서 포인터로 삭제가 가능할 것 같지만 불가능합니다.
- 자료구조 Array 안에 Vector가 저장되어 있습니다.
- Array 전체를 비우기 위해 arr->clear()를 하면 될 것 같
지만 불가능합니다.
- 반복문으로 array 원소의 vector를 하나씩 clear 해줘야
합니다.