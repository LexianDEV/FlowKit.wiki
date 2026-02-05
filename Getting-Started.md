## 🚀 Getting Started

### Installation

1. Download or clone this repository
2. Copy the `flowkit` folder into your Godot project's `addons/` directory
3. Enable the plugin in **Project → Project Settings → Plugins**
4. The FlowKit panel will appear at the bottom of the editor

### Creating Your First Event Sheet

1. Open a scene in the Godot editor
2. Click the **FlowKit** tab in the bottom panel
3. Click **"Create Event Sheet"** to initialize an event sheet for the current scene
4. Add an event block:
   - Click **"Add Event"** and select an event type (e.g., `On Process`)
   - Select the target node from your scene tree
5. Add conditions (optional):
   - Click **"Add Condition"** on the event block
   - Choose condition type and configure parameters
6. Add actions:
   - Click **"Add Action"** on the event block
   - Select target node and action type
   - Configure action parameters using expressions
7. Save your event sheet (**File → Save**)

Event sheets are automatically loaded and executed when their associated scene runs.