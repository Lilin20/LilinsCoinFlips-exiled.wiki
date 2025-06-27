# Action: GiveCandy

Gives the player a random SCP-330 candy from a provided list.

## YAML Configuration

```yaml
- message: "You got a candy!"
  chance: 100
  actions:
    - type: GiveCandy
      parameters:
        validcandies: [Pink, Purple, Yellow]
```

- `validcandies`: List of candy names (required).
