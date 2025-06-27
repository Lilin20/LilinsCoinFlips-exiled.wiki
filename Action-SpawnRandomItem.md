# Action: SpawnRandomItem

Spawns a random item from a provided list at the player's position.

## YAML Configuration

```yaml
- message: "You received a random item!"
  chance: 100
  actions:
    - type: SpawnRandomItem
      parameters:
        items: [GunCOM15, Medkit, Adrenaline]
```

- `items`: List of possible item type names (required).
