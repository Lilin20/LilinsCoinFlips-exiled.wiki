# 📌 Description
The `SpawnItems` action spawns one or more vanilla SCP:SL items at the player's current position. This is useful for rewarding players with gear or resources during a coin flip.

## 🛠️ Parameters
Parameter | Type | Description
-- | -- | --
items | list | List of item names to spawn

You can find valid item names inside your RA-Menu.

## ✅ Example

```yaml
- message: "You've received some items!"
  chance: 25
  actions:
    - type: "SpawnItems"
      parameters:
        items:
          - "Medkit"
          - "Painkillers"
          - "KeycardJanitor"
```