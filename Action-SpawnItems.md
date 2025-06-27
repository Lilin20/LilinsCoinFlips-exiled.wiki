# Action: SpawnItems

Spawns one or more items at the player's position.

## YAML Configuration

```yaml
- message: "A few items appear next to you!"
  chance: 100
  actions:
    - type: SpawnItems
      parameters:
        items: [KeycardScientist, Medkit, Flashlight]
```

- `message`: Message shown to the player.
- `action`: Must be `SpawnItems`.
- `chance`: Probability weight for this effect.
- `items`: List of item type names to spawn (required).
