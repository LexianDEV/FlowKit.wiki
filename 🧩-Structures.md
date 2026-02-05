### Event Sheets

```

FKEventSheet (Resource)
└─ events: Array[FKEventBlock]
├─ event_id: String (e.g., "on_process")
├─ target_node: NodePath
├─ conditions: Array[FKEventCondition]
│   ├─ condition_id: String
│   ├─ target_node: NodePath
│   └─ inputs: Dictionary
└─ actions: Array[FKEventAction]
├─ action_id: String
├─ target_node: NodePath
└─ inputs: Dictionary

````

## 📁 Plugin Folder

```
flowkit/
├── flowkit.gd
├── registry.gd
├── actions/
├── conditions/
├── events/
├── resources/
├── runtime/
├── ui/
└── saved/
```