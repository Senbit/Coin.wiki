***
## 설명
StartPoint는 [StartPointMoveManager](StartPointMoveManager)에서 사용하는 Scene이 시작될 때 Player가 소환될 시작점이다. 이전 Scene의 이름을 저장하고, StartPointMoveManager는 실제 이전 Scene과 등록된 이전 Scene을 비교해서 시작점을 정한다.

## Serialized Private Properties
* **string** lastScene : 이전 Scene의 이름