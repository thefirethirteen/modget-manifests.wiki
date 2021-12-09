# Porting from v5.0-alpha.1 to v5.0-alpha.2

_Read through everything before porting a manifest!_

## Substitutions

_modid_ = the mod's modid <br>
_publisher_ = the publisher of a variant of the mod <br>

_letter_ = first letter of _modid_

## Terminology

modId manifest = a manifest file for a mod (/manifests/_letter_/_modid_/_modid_.yaml)<br>
publisher manifest = a manifest file for a mod published by a specific publisher (/manifests/_letter_/_modid_/_publisher_/_modid_._publisher_.yaml)<br>
version manifest = a manifest file for a version of a package (/manifests/_letter_/_modid_/_publisher_/\*.x/\*.\*.x/\*) <br>

sub-step = a step that belongs to another step (e. g. step 3 of step 2 or step 2, sub-step 3)

## Steps

### 1. Re-add the mod to the lookup table. Remember to order mods alphabetically!

Example: Adding `fabricskyboxes`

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

### 2. In the publisher manifest
1. Change the schema to `../../../../doc/validation-schemas/5.0-alpha.2/publisher-manifest.json`
2. Change `manifestSpecVersion` to `"5.0-alpha.2"`
3. Add a `loaders` array under `updatedAlternatives` (get `loaders`' contents from [step 3](#3-in-the-modid-manifest), sub-step 5)
4. Turn the `name` key into a `names` array with an `official` key and an `others` array. Put the value of the former `name` key into the `official` key. (get the values of `others` from [step 3](#3-in-the-modid-manifest), sub-step 4; if `alternativeNames` was empty, mark others as null: `others: ~`)

Example: `/manifests/F/fabricskyboxes/AMereBagatelle/fabricskyboxes.AMereBagatelle.yaml`

Starting with:
```yaml
# yaml-language-server: $schema=../../../../doc/validation-schemas/4.0/main-manifest.json

manifestSpecVersion: "5.0-alpha.1"
publisher: AMereBagatelle
iconUrls:
  - https://cdn.modrinth.com/data/YBz7DOs8/icon.png
  - https://media.forgecdn.net/avatars/thumbnails/300/360/64/64/637357278762496871.png
status: active
updatedAlternatives: ~
name: Fabric Skyboxes
description: Adds custom skybox support to MC
authors:
  - name: AMereBagatelle
home: https://modrinth.com/mod/fabricskyboxes
source: https://github.com/AMereBagatelle/fabricskyboxes
issues: https://github.com/AMereBagatelle/fabricskyboxes/issues
support: https://discord.gg/quvzkaV
wiki: https://github.com/AMereBagatelle/fabricskyboxes/tree/1.17.x-dev/docs
chats:
  discord: https://discord.gg/quvzkaV
  irc: ~
  others: ~
versions:
  - version: "0.5.4"
  - version: "0.5.3"
  - version: "0.5.0"
```

Final result:
```yaml
# yaml-language-server: $schema=../../../../doc/validation-schemas/5.0-alpha.2/publisher-manifest.json

manifestSpecVersion: "5.0-alpha.2"
publisher: AMereBagatelle
iconUrls:
  - https://cdn.modrinth.com/data/YBz7DOs8/icon.png
  - https://media.forgecdn.net/avatars/thumbnails/300/360/64/64/637357278762496871.png
status: active
updatedAlternatives: ~
loaders:
  - fabric
names: 
  official: Fabric Skyboxes
  others:
    - fabric-skyboxes
description: Adds custom skybox support to MC
authors:
  - name: AMereBagatelle
home: https://modrinth.com/mod/fabricskyboxes
source: https://github.com/AMereBagatelle/fabricskyboxes
issues: https://github.com/AMereBagatelle/fabricskyboxes/issues
support: https://discord.gg/quvzkaV
wiki: https://github.com/AMereBagatelle/fabricskyboxes/tree/1.17.x-dev/docs
chats:
  discord: https://discord.gg/quvzkaV
  irc: ~
  others: ~
versions:
  - version: "0.5.4"
  - version: "0.5.3"
  - version: "0.5.0"
```

### 3. In the modId manifest
1. Change the schema to `../../../doc/validation-schemas/5.0-alpha.2/modId-manifest.json`
2. Add `manifestSpecVersion: "5.0-alpha.2"` above `id`
3. Remove the `id` key (move to the lookup table; see [step 1](#1-re-add-the-mod-to-the-lookup-table-remember-to-order-mods-alphabetically))
4. Remove the `alternativeNames` array (move to the publisher manifest; see [step 2](#2-in-the-publisher-manifest), sub-step 4)
5. Remove the `loaders` array (under `packages`) (move to the publisher manifest; see [step 2](#2-in-the-publisher-manifest), sub-step 3)
6. Change `packageId` (under `packages`) to `publisher` and leave only the publisher, not the entire package
7. Remove the extra indentation

Example: `/manifests/F/fabricskyboxes/fabricskyboxes.yaml`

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

### 4. In the version manifest
* Change the schema to `../../../../../../doc/validation-schemas/5.0-alpha.2/version-manifest.json`
* Add `manifestSpecVersion: "5.0-alpha.2"` above `loaders`
* Put everything in a `variants` array (except for `manifestSpecVersion`)
* Add indentation for consistency

Example: `/manifests/F/fabricskyboxes/AMereBagatelle/0.x/0.5.x/0.5.0.yaml`

Starting with:
```yaml
# yaml-language-server: $schema=../../../../../../doc/validation-schemas/4.0/version-manifest.json

- loaders:
    - fabric
  minecraftVersions:
    - "1.16.5"
    - "1.16.4"
    - "1.16.3"
    - "1.16.2"
    - "1.16.1"
    - "1.16"
  environment:
    server: unsupported
    client: required
  channel: release
  depends:
    - packageId: fabric.FabricMC
      version: "*"
  bundles: ~
  breaks: ~
  conflicts: ~
  recommends: ~
  thirdPartyIds:
    modrinth: "YBz7DOs8"
    curseforge: ~
  license: MIT
  fileType: jar
  md5: d466521df989e5b9f7289c0f732980e9
  downloadPageUrls:
    modrinth: https://modrinth.com/mod/fabricskyboxes/version/VDzuPSIb
    curseforge: https://www.curseforge.com/minecraft/mc-mods/fabricskyboxes/files/3098191
    sourceControl: https://github.com/AMereBagatelle/fabricskyboxes/releases/tag/0.5.0
    others: ~
  fileUrls:
    modrinth: https://cdn.modrinth.com/data/YBz7DOs8/versions/0.5.0/fabricskyboxes-1.16-1.16.3-0.5.0.jar
    curseforge: https://www.curseforge.com/minecraft/mc-mods/fabricskyboxes/download/3098191/file
    sourceControl: https://github.com/AMereBagatelle/fabricskyboxes/releases/download/0.5.0/fabricskyboxes-1.16-1.16.3-0.5.0.jar
    others: ~
```

Final result:
```yaml
# yaml-language-server: $schema=../../../../../../doc/validation-schemas/5.0-alpha.2/version-manifest.json

manifestSpecVersion: "5.0-alpha.2"
variants:
  - loaders:
      - fabric
    minecraftVersions:
      - "1.16.5"
      - "1.16.4"
      - "1.16.3"
      - "1.16.2"
      - "1.16.1"
      - "1.16"
    environment:
      server: unsupported
      client: required
    channel: release
    depends:
      - packageId: fabric.FabricMC
        version: "*"
    bundles: ~
    breaks: ~
    conflicts: ~
    recommends: ~
    thirdPartyIds:
      modrinth: "YBz7DOs8"
      curseforge: ~
    license: MIT
    fileType: jar
    md5: d466521df989e5b9f7289c0f732980e9
    downloadPageUrls:
      modrinth: https://modrinth.com/mod/fabricskyboxes/version/VDzuPSIb
      curseforge: https://www.curseforge.com/minecraft/mc-mods/fabricskyboxes/files/3098191
      sourceControl: https://github.com/AMereBagatelle/fabricskyboxes/releases/tag/0.5.0
      others: ~
    fileUrls:
      modrinth: https://cdn.modrinth.com/data/YBz7DOs8/versions/0.5.0/fabricskyboxes-1.16-1.16.3-0.5.0.jar
      curseforge: https://www.curseforge.com/minecraft/mc-mods/fabricskyboxes/download/3098191/file
      sourceControl: https://github.com/AMereBagatelle/fabricskyboxes/releases/download/0.5.0/  fabricskyboxes-1.16-1.16.3-0.5.0.jar
      others: ~
```

__That's it! Happy contributing!__
