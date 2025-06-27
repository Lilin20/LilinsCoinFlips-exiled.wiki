# Action: RandomEffect

Applies a random status effect to the player.

## YAML Configuration

```yaml
- message: "You feel strange..."
  chance: 100
  actions:
    - type: RandomEffect
      parameters:
        effects: [Bleeding, Amnesia, Scp207]
        duration: 10
        intensity: 2
```

- `effects`: List of effect names (required).
- `duration`: Duration in seconds (optional, default 5).
- `intensity`: Intensity (optional, default 1).
