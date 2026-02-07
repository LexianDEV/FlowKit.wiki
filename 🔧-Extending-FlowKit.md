## 🔧 Creating Custom Providers

FlowKit's provider system makes it easy to extend functionality. Providers are automatically discovered through the registry system.

### 🗂️ File Locations
You need to make sure that your custom actions, conditions, and events are in the right places on disk. Otherwise, the registry system won't detect them.
- Actions: addons/flowkit/actions
- Conditions: addons/flowkit/conditions
- Events: addons/flowkit/events

### ⚙️ Creating a Custom Action
```gdscript
extends FKAction

func get_id() -> String:
    return "my_custom_action"

func get_name() -> String:
    return "My Custom Action" # In other words, the display name. This is what shows up in the Actions list after you pick a Node to target.

func get_supported_types() -> Array:
    return ["Node2D"]

func get_inputs() -> Array:
    return [
        {"name": "amount", "type": "float", "description": Insert desc here"},
        {"name": "message", "type": "String", "description": Insert desc here"}
    ]

func execute(targetNode: Node, inputs: Dictionary) -> void:
    var amount = inputs.get("amount", 0.0)
    var message = inputs.get("message", "")
    print(message, " - ", amount)
````

### 🔀 Creating a Custom Condition

```gdscript
extends FKCondition

func get_id() -> String:
    return "my_custom_condition"

func get_name() -> String:
    return "My Custom Condition"

func get_supported_types() -> Array:
    return ["Node"]

func get_inputs() -> Array:
    return [{"name": "threshold", "type": "float"}]

func check(node: Node, inputs: Dictionary) -> bool:
    var threshold = inputs.get("threshold", 0.0)
    return true
```

### ⚡ Creating a Custom Event

```gdscript
extends FKEvent

func get_id() -> String:
    return "on_custom_event"

func get_name() -> String:
    return "On Custom Event"

func get_supported_types() -> Array:
    return ["Node"]

func poll(node: Node) -> bool:
    return false
```

