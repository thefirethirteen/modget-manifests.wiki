# Porting from v5.0-alpha.1 to v5.0-alpha.2

_Read through everything before porting a manifest!_

## Terminology

modId manifest = a manifest file for a mod <br>
publisher manifest = a manifest file for a mod published by a specific publisher <br>
version manifest = a manifest file for a version of a package <br>

## Substitutions

_modid_ = the mod's modid <br>
_publisher_ = the publisher of a variant of the mod <br>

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