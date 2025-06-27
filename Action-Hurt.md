# Action: Hurt

Hurts the player by a specified amount.

## YAML Configuration

```yaml
- message: "Ouch! That hurt."
  chance: 100
  actions:
    - type: Hurt
      parameters:
        amount: 25
```

- `amount`: Amount of damage to deal (required).
