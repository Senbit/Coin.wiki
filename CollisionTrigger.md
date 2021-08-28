
***
## 설명
Player가 닿을 시 이벤트를 실행하도록 하는 컴포넌트. 이 컴포넌트를 사용하려면 같은 오브젝트에 isTrigger가 체크된 Collider 컴포넌트가 있어야 한다.
그리고 Player가 접촉했을 때를 위해 만들어진 컴포넌트로, 닿는 오브젝트의 태그가 **Player**로 설정되어야 한다.

## Serialized Private Properties
* **[InteractionUI](InteractionUI)** interactionUI : Collision Trigger에 닿을 시 표시할 Interaction UI이다. 아무것도 표시하지 않는 경우 null로 설정해주면 된다.
* **bool** interactToInvokeEvent : true이면 interact 키를 눌러야 이벤트가 실행되고, false이면 Collider에 닿자마자 이벤트가 실행된다.
* **UnityEvent** action : 실행할 이벤트

## Public Methods
* void InvokeTriggerEvent(InputAction.CallbackContext context) : action에 등록된 이벤트를 외부에서 실행시키는 메서드. interactToInvokeEvent가 true일때, Player Input의 이벤트에 등록해서 사용한다.

* void MoveToScene(string destinationScene) : CollisionTrigger에 닿거나 Interact 버튼을 누르면 Scene 전환을 시켜준다.