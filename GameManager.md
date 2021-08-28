## 설명
게임을 진행하면서 필요한 정보들을 저장하고 있는 유니티 컴포넌트이다.

***

## Public Properties
* **[TimeData](GameManager.TimeData)** timeData : 현재 시간

## Public Methods
* **void AddStatusValue(StatusName statusName, int value)** : 지정된 Status에 값을 더한다.
* **int GetStatusValue(StatusName statusName)** : 지정된 Status에 값을 반환한다.
* **void SetStatusValue(StatusName statusName, int value)** : 지정된 Status에 값을 설정한다.

## Enumerator
* **[StatusName](GameManager.StatusName)** : 캐릭터의 여러 상태의 이름

## Struct
* **[TimeData](GameManager.TimeData)** : 현재 시간을 저장하는 구조체