## 🔧 Creating Custom Providers

FlowKit's provider system makes it easy to extend functionality. Providers are automatically discovered through the registry system.

### 🗂️ File Locations
You need to make sure that your custom actions, conditions, and events are in the right places on disk. Otherwise, the registry system won't detect them.
- Actions: addons/flowkit/actions
- Conditions: addons/flowkit/conditions
- Events: addons/flowkit/events
- Behaviors: addons/flowkit/behaviors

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

## 📐 Advanced providers

These are advanced providers that require more complex logic and have additional methods to implement.

### ▶️ Creating a Custom Behavior

Behaviors are configurable scripts that can be edited within the Godot editor, here is the template for a behavior

```gdscript
extends Resource

func get_description() -> String: # <-- Description of the behavior
	return "A simple behavior."

func get_id() -> String: # <-- Id of the behavior
	return "my_behavior"

func get_name() -> String: # <-- Name of the behavior
	return "My Behavior"

func get_inputs() -> Array[Dictionary]: # <-- Define inputs to appear in the inspector.
	## Returns an array of input definitions
	## Each dictionary should have:
	## - "name": String - the input parameter name
	## - "type": String - the type of the input (e.g., "String", "float", "int")
	## - "default": Variant - the default value for this input
	return []

func get_supported_types() -> Array[String]: # <-- Define supported nodes.
	## Returns an array of node class names this behavior supports
	## e.g., ["CharacterBody2D"] or ["Node2D", "Node3D"]
	return []

func apply(node: Node, inputs: Dictionary) -> void:
	## Called to apply/activate this behavior on a node
	## This is where the behavior logic should be implemented
	pass

func remove(node: Node) -> void:
	## Called to remove/deactivate this behavior from a node
	pass

func process(node: Node, delta: float, inputs: Dictionary) -> void:
	## Called every frame while the behavior is active on a node
	## Override this for behaviors that need per-frame updates
	pass

func physics_process(node: Node, delta: float, inputs: Dictionary) -> void:
	## Called every physics frame while the behavior is active on a node
	## Override this for behaviors that need physics-based updates
	pass
```