
***
## 설명
[Computer UI](ComputerUI) 등에서 사용되는 "일"과 "시간" 텍스트로 이루어진 UI이다. 시간은 항상 [GameManager](GameManager)에 저장된 timeData값을 이용한다.

## Serialized Private Properties
* **Text** dayText : "일" 텍스트
* **Text** timeText : "시간" 텍스트

## Public Methods
* virtual void SetTime() : [GameManager](GameManager)에 저장된 [TimeData](TimeData)로 시간을 설정한다.