FlowKit operates as a dual-mode system:

### Editor Mode

- **Visual Authoring**: Bottom panel UI for creating and editing event sheets
- **Node Selection**: Integration with Godot's scene tree for target selection
- **Expression Editor**: Configure action/condition parameters with GDScript expressions

### Runtime Mode

- **FlowKit Engine**: Autoloaded singleton (`FlowKit`) that executes event sheets
- **Scene Detection**: Automatically loads event sheets matching the current scene
- **Event Loop**: Processes events, conditions, and actions every frame