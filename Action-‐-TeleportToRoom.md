# 📌 Description
Teleports the player to a specific room by name.

## 🛠️ Parameters

Parameter | Type | Description
-- | -- | --
room | string | RoomType

## ✅ Example

```yaml
- message: "You were teleported!"
  chance: 20
  actions:
    - type: "TeleportToRoom"
      parameters:
        room: "LczArmory"

```