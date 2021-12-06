# Porting from v5.0-alpha.1 to v5.0-alpha.2

_Read through everything before porting a manifest!_

## Steps

1. Re-add the mod to the lookup table. Remember to order mods alphabetically!

Example for 1:

```yaml
mods:
    # other mods above
  - modId: fabricsit
    oldModIds: ~
  - modId: fabricskyboxes
    oldModIds: ~
  - modId: fabrishot
    oldModIds: ~
    # other mods below
```

WIP