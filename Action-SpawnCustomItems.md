# Action: SpawnCustomItems

Spawns custom items (from Exiled CustomItems API) at the player's position.

## YAML Configuration

```yaml
- message: "A special custom item appears!"
  chance: 100
  actions:
    - type: SpawnCustomItems
      parameters:
        items: [MyCustomItem1, MyCustomItem2]
```

- `items`: List of custom item names (required).
