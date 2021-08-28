
***

## 설명
캐릭터가 방에 있을 때 나타나는 UI를 제어한다. 왼쪽 상단의 시계나 상태창 등이 있다.

## Serialized Private Properties
* **[ClockUI](ClockUI)** clockUI : 왼쪽 상단의 시계를 제어한다.
* **[StatusUI](StatusUI)[]** statusGroup : 상태창의 상태 값들을 참조해서 값을 바꿀 수 있다.<br>
StatusUI에는 DefaultUI와 StatusUI 스크립트와 같은 위치에 있는 StatusUI Prefab을 넣어줘야 한다.

## Public Methods
* void UpdateTime() : 현재 시간을 GameManager에 저장된 시간으로 업데이트한다.