***
## 설명
MarketListGetter는 특정 GameObject의 Child에 [ComputerUI](ComputerUI)에 등록된 ChartData를 이용해 만들어진 [MarketItem](MarketItem)들을 넣어준다.

## Serialized Private Properties
* **[ComputerUI](ComputerUI)** computerUI : computerUI. 이 ComputerUI에서 ChartData를 가져온다.
* **GameObject** marketItemPrefab : MarketList의 아이템이 될 MarketItem Prefab이다.

## Public Methods
* void Refresh() : MarketList를 새로 고친다.