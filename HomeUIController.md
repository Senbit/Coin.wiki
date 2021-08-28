
***
## 설명
집에 있을 때 UI를 제어하는 컴포넌트이다.

## Public Properties
* **float** fadeSpeed : 화면전환 속도

## Serialized Private Properties
* **GameObject** room : 맵 GameObject, 컴퓨터 UI를 띄울 때 맵을 Enable/Disable 시킬 때 쓰인다.
* **Image** transitionPanel : 화면전환에 쓰이는 Panel이다.
* **GameObject** controllerCanvas : 컨트롤러를 Enable/Disable 시킬 때 쓰인다.
* **[DefaultUI](DefaultUI)** defaultUI : 방에 있을 때 기본 UI
* **[ComputerUI](ComputerUI)** computerUI : 컴퓨터를 켰을 때 UI

## Public Methods
* void NextDay() : 화면전환과 함께 다음날로 시간을 설정한다.