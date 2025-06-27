# Action: ChangeRole

Changes the player's role to a random role from a provided list.

## YAML Configuration

```yaml
- message: "You've been changed to another role!"
  chance: 100
  actions:
    - type: ChangeRole
      parameters:
        roles: [Scp173, Scientist, NtfCommander]
```

- `roles`: List of possible role names (required).
