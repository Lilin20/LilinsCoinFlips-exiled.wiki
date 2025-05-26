# 📌 Description
Teleports the player to a random room from a list.

## 🛠️ Parameters

Parameter | Type | Description
-- | -- | --
possiblerooms | list | List of RoomType names

## ✅ Example
```yaml
- message: "You're somewhere else now..."
  chance: 25
  actions:
    - type: "TeleportRandom"
      parameters:
        possiblerooms:
          - "LczArmory"
          - "HczTestroom"
          - "EzCafeteria"
```