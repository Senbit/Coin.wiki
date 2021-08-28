***
## 설명
거래소 선택 후 나오는 화면이다. 매도/매수(미구현) 화면과 차트 화면이 포함되어 있다.
Enable되는 순간 [ComputerUI](ComputerUI)에 저장된 선택된 ChartData를 가져오고, 거래소 정보를 표시한다. 그리고 마우스 스크롤로 확대/축소를 할 수 있다.

## Serialized Private Properties
* **[ComputerUI](ComputerUI)** computerUI : ComputerUI. 거래소 선택화면에서 선택된 ChartData를 가져올 수 있다.
* **Image** iconImage : 거래소 아이콘
* **Text** marketNameText : 거래소 이름
* **Text** symbolText : 거래소 심볼
* **RectTransform** contentRectTransform : 차트 뷰에서 캔들을 그리는 영역을 나타내는 RectTransform
* **GameObject** redCandleGameObject : 적색 캔들 Prefab. 적색 Image를 컴포넌트로 가진다.
* **GameObject** greenCandleGameObject : 녹색 캔들 Prefab. 녹색 Image를 컴포넌트로 가진다.