# 📌 Description
Spawns one or more **custom items** (from other plugins) at the player's position.

Parameter | Type | Description
-- | -- | --
items | list | List of CustomItem names

## ✅ Example

```yaml
- message: "You found something special!"
  chance: 15
  actions:
    - type: "SpawnCustomItems"
      parameters:
        items:
          - "CustomItemName1"
          - "CustomItemName2"
```