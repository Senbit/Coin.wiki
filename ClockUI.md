***
## 설명
[DefaultUI](DefaultUI)에서 사용하는 Clock UI이다. [TimeUI](TimeUI)를 상속했으며, TimeUI에 Clock UI의 시곗바늘을 제어할 수 있는 기능을 추가한 클래스다.

## Serialized Private Properties
* **RectTransform** shortNeedle : 짧은 바늘 UI의 RectTransform
* **RectTransform** longNeedle : 긴 바늘 UI의 RectTransform

## Public Properties
* void SetTime() : [GameManager](GameManager)에 저장된 시간으로 시간을 맞춘다.

***

## Inhertied Members
## Serialized Private Properties
* **Text** dayText : "일" 텍스트
* **Text** timeText : "시간" 텍스트