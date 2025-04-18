# SlotsFix.ini
[SlotsFix.ini](https://github.com/Satan1c/ZZMI_tools/blob/main/Other/SlotsFix.ini)

Is an [ORFix.ini](https://github.com/leotorrez/LeoTools/blob/main/releases/ORFix.ini), analog for ZZZ.
Made to not depend on hashed textures, and to not break outlines/reflections/transparency with slots usage.

## Dependency

Depends on [ZZMI Package](https://github.com/leotorrez/ZZMI-Package) library registered resources, or their aliases
* Diffuse
  * `Resource\ZZMI\Diffuse`
  * `Resource\ZZMI\D`
* NormalMap
  * `Resource\ZZMI\NormalMap`
  * `Resource\ZZMI\N`
* LightMap
  * `Resource\ZZMI\LightMap`
  * `Resource\ZZMI\L`
* MaterialMap
  * `Resource\ZZMI\MaterialMap`
  * `Resource\ZZMI\M`

and `CommandList\ZZMI\SetTextures`, to execute

## Usage in mod .ini

Should be placed in IB section
```ini
[TextureOverridePartIB]
hash = . . .
handling = skip

 . . .

[TextureOverridePartA]
hash = . . .
match_first_index = 0

; optional, and needed only to place some textures by hash
run = CommandListSkinTexture

ib = ResourcePartAIB

; place any Textures to replace
Resource\ZZMI\Diffuse = ResourcePartADiffuse
Resource\ZZMI\NormalMap = ResourcePartANormalMap
Resource\ZZMI\LightMap = ResourcePartALightMap
Resource\ZZMI\MaterialMap = ResourcePartAMaterialMap

; execute
run = CommandList\ZZMI\SetTextures

 . . .

[TextureOverridePartB]
hash = . . .
match_first_index = 322
run = CommandListSkinTexture
ib = ResourcePartAIB

 . . .
```

May be used for multiple textures changes
```ini
Resource\ZZMI\Diffuse = ResourcePartADiffuse
Resource\ZZMI\NormalMap = ResourcePartANormalMap
Resource\ZZMI\LightMap = ResourcePartALightMap
Resource\ZZMI\MaterialMap = ResourcePartAMaterialMap

run = CommandList\ZZMI\SetTextures

drawindexed = 123, 0, 0

Resource\ZZMI\Diffuse = ResourcePartADiffuse
Resource\ZZMI\NormalMap = ResourcePartANormalMap

run = CommandList\ZZMI\SetTextures

drawindexed = 246, 123, 0
```