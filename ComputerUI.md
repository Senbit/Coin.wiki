
***

## 설명
컴퓨터를 켰을 때 나타나는 UI를 제어한다.

## Serialized Private Properties
* **[TimeUI](TimeUI)** timeUI : 오른쪽 하단의 UI를 제어한다.
* **GameObject** homeScreen : 컴퓨터 인터넷을 처음 켰을 때 나오는 홈 화면
* **GameObject** selectMarketScreen : 거래소 선택 화면
* **GameObject** tradingScreen : 트레이딩이 이루어지는 화면
* **List\<ChartData\>** chartDataList : 모든 차트 데이터를 불러오는 리스트

## Public Methods
* List\<ChartData\> GetAllChartData() : [ComputerUI](ComputerUI)에 저장된 모든 차트 데이터의 리스트를 반환한다.
* ChartData GetChartData(int index) : chartDataList에서 index의 위치에 있는 ChartData 하나를 반환한다.
* void OnTradeButtonDown() : 코인 거래소 버튼을 눌렀을 때의 이벤트. 화면을 거래소 선택 화면으로 전환해준다. UI 버튼 이벤트에 지정해서 사용한다.
* void OnSelectMarket(int index) : 거래소 선택 화면에서 거래소를 선택했을 때의 이벤트. 화면을 트레이딩 화면으로 전환해준다. UI 버튼 이벤트에 지정해서 사용한다.