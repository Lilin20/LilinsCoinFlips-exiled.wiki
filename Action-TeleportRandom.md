# Action: TeleportRandom

Teleports the player to a random room from a provided list.

## YAML Configuration

```yaml
- message: "Random teleportation!"
  chance: 100
  actions:
    - type: TeleportRandom
      parameters:
        possiblerooms: [LCZ_ClassDSpawn, HCZ_Testroom, EZ_Intercom]
```

- `possiblerooms`: List of room names (required).
