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
e. g.
```yaml
# yaml-language-server: $schema=../../../doc/validation-schemas/4.0/lookup-table.json

- id: architectury
  alternativeNames:
    - architectury-api
  tags:
    - api
    - library
  packages:
    - packageId: architectury.architectury
      loaders:
        - fabric
```
* Change the schema to `# yaml-language-server: $schema=../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json` <br>
`# yaml-language-server: $schema=../../../doc/validation-schemas/4.0/lookup-table.json` becomes `# yaml-language-server: $schema=../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json`
* Remove the `id` key () <br>
`- id: architectury` disappears
* Remove the `alternativeNames` array () <br>
```yaml
  alternativeNames:
    - architectury-api
```
disappears
* Remove extra indentation
```yaml
# yaml-language-server: $schema=../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json

  tags:
    - api
    - library
  packages:
    - packageId: architectury.architectury
      loaders:
        - fabric
```
becomes
```yaml
# yaml-language-server: $schema=../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json

tags:
  - api
  - library
packages:
  - packageId: architectury.architectury
    loaders:
      - fabric
```
* Add `manifestSpecVersion: "5.0-alpha.2"` above tags
```yaml
manifestSpecVersion: "5.0-alpha.2"
tags:
```
* Remove the `loaders` array under `packages` ()
```yaml
    loaders:
      - fabric
```
disappears
* Change `packageId` (under `packages`) to `publisher` and leave only the publisher, not the entire package
```yaml
packages:
  - packageId: architectury.architectury
```
becomes
```yaml
packages:
  - publisher: architectury
```

WIP