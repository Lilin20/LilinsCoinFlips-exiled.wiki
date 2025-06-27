# Action: TeleportToRoom

Teleports the player to a specific room.

## YAML Configuration

```yaml
- message: "You were teleported!"
  chance: 100
  actions:
    - type: TeleportToRoom
      parameters:
        room: HCZ_049
```

- `room`: Name of the room (required).
