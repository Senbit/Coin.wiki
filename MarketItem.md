
***
## 설명
거래소 선택 화면에서, 거래소 리스트를 표시해주는 스크립트이다. MarketItem 스크립트와 같은 위치의 Prefab을 사용한다.<br>
[MarketListGetter](MarketListGetter)에서 사용한다.

## Serialized Private Properties
* **Button** button : 버튼. 같은 Object의 Button Component를 넣어주면 된다. 각 MarketItem 마다 다른 이벤트를 적용해주기 위해서 참조한다.
* **Image** icon : 거래소 아이콘
* **Text** nameText : 거래소 이름
* **Text** symbolText : 거래소 심볼

## Public Methods
* void AddButtonEvent(UnityAction buttonEvent) : button에 이벤트를 추가한다.
* void SetData(Sprite icon, string name, string symbol) : MarketItem에 아이콘, 이름, 심볼을 적용한다.