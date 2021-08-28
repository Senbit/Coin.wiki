***
##설명
상태창에서 각 상태를 표시하는 UI이다. 이름, 슬라이더, 값으로 이루어져 있다.
[DefaultUI](DefaultUI)에서 사용한다.

## Serialized Private Properties
* **Text** nameText : 이름
* **Slider** slider : 슬라이더
* **Text** valueText : 값

## Public Methods
* string GetName() : 이름을 반환한다.
* int GetValue() : 값을 반환한다.
* void SetValue(int newValue) : 값을 입력한다.