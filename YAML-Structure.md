# 📄 YAML Structure
This page explains how to define custom coin flip effects using YAML files (`good.yaml` and `bad.yaml`). These files allow you to add, modify or remove effects without touching the plugin code.

***

## 🧾 Basic Format
Each YAML file is a list of effects. Every effect includes:

Field | Type | Description
-- | -- | --
message | string | Message shown to the player when this effect is triggered
chance | int | Weight for random selection (higher = more likely)
actions | list<object> | One or more actions that are run sequentially when triggered

### ✅ Example

```yaml
- message: "You've been healed and teleported!"
  chance: 15
  actions:
    - type: "SpawnItems"
      parameters:
        items:
          - "Medkit"
          - "Painkillers"
```
This effect has a 15% chance (relative to other effects) of giving the player healing items.


***

## 🔁 Multiple Actions

You can define multiple actions inside one effect. They are executed in the order they appear. This allows you to combine mechanics.

### ✅ Example
```yaml
- message: "You've been healed and teleported!"
  chance: 15
  actions:
    - type: "SpawnItems"
      parameters:
        items:
          - "Medkit"
          - "Painkillers"
    - type: "TeleportToRoom"
      parameters:
        room: "LczArmory"
```
This effect has a 15% chance (relative to other effects) of giving the player healing items and teleporting them to the LCZ armory.


***

## 🧠 Tips

* Make sure your YAML file is properly formatted - indent with spaces, not tabs.
* Use tools like [yamllint.com](https://yamllint.com) to validate your files.
* All action types must be valid and match the ones supported by the plugin.