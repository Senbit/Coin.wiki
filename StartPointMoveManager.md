***
## 설명
Scene이 전환될 때 Player의 위치를 정해주는 스크립트이다. 플레이어가 어떤 Scene에서 이 Scene으로 왔는지에 따라서 소환 위치가 달라져야 하기 때문에 만들어진 스크립트이다. 위치는 [StartPoint](StartPoint) 컴포넌트를 가진 오브젝트의 Transform을 사용한다.

## Serialized Private Properties
* **GameObject** playerGameObject : Scene이 시작될 때 이 playerGameObject로 지정된 오브젝트가 특정 StartPoint로 이동하게 된다.
* **Transform** defaultStartPoint : 이전 Scene에 해당되는 StartPoint가 없는 경우 이 StartPoint로 소환된다.
* **[StartPoint](StartPoint)[]** startPoints : StartPoint들을 모아놓은 배열이다.