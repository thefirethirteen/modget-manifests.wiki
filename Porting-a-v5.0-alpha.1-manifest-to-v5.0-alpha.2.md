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

2. In the modId manifest: <br>
* Change the schema to `../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json`
* Remove the `id` key ()
* Remove the `alternativeNames` array ()
* Remove extra indentation
* Add `manifestSpecVersion: "5.0-alpha.2"` above tags
* Remove the `loaders` array under `packages` ()
* Change `packageId` (under `packages`) to `publisher` and leave only the publisher, not the entire package

Example for 2:

Starting with:
```yaml
# yaml-language-server: $schema=../../../doc/validation-schemas/4.0/lookup-table.json

- id: fabricskyboxes
  alternativeNames:
    - fabric-skyboxes
  tags:
    - cosmetic
    - utility
    - miscellaneous
    - optifine-alternative
  packages:
    - packageId: fabricskyboxes.AMereBagatelle
      loaders:
        - fabric
```
Final result:
```yaml
# yaml-language-server: $schema=../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json

manifestSpecVersion: "5.0-alpha.2"
tags:
  - cosmetic
  - utility
  - miscellaneous
  - optifine-alternative
packages:
  - publisher: AMereBagatelle
```

WIP