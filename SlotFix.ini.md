# SlotFix.ini
[SlotFix.ini](https://github.com/Satan1c/ZZMI_tools/blob/main/Other/SlotFix.ini)

Is an [ORFix.ini](https://github.com/leotorrez/LeoTools/blob/main/releases/ORFix.ini), analog for ZZZ.
Made to not depend on hashed textures, and to not break outlines/reflections/transparency with slots usage.

## Dependency

Depends on [ZZMI Package](https://github.com/leotorrez/ZZMI-Package) `Resources.ini` with registered resources, or their aliases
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
* GlowMap
  * `Resource\ZZMI\GlowMap`
  * `Resource\ZZMI\G`

`ShaderMatch.ini` for shaders detection

`CommandList\ZZMI\SetTextures`, or `CommandList\ZZMI\SetTex`, to execute

## Usage in mod .ini

> [!CAUTION]
> Pass your resources with `ref ` flag as presented below, to avoid performance impact.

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
Resource\ZZMI\Diffuse = ref ResourcePartADiffuse
Resource\ZZMI\NormalMap = ref ResourcePartANormalMap
Resource\ZZMI\LightMap = ref ResourcePartALightMap
Resource\ZZMI\MaterialMap = ref ResourcePartAMaterialMap

; execute
run = CommandList\ZZMI\SetTextures

 . . .

[TextureOverridePartB]
hash = . . .
match_first_index = 322

 . . .
```

May be used for multiple textures changes
```ini
Resource\ZZMI\Diffuse = ref ResourcePartADiffuse
Resource\ZZMI\NormalMap = ref ResourcePartANormalMap
Resource\ZZMI\LightMap = ref ResourcePartALightMap
Resource\ZZMI\MaterialMap = ref ResourcePartAMaterialMap

run = CommandList\ZZMI\SetTextures

drawindexed = 123, 0, 0

Resource\ZZMI\Diffuse = ref ResourcePartADiffuse
Resource\ZZMI\NormalMap = ref ResourcePartANormalMap

run = CommandList\ZZMI\SetTextures

drawindexed = 246, 123, 0
```

> [!TIP]
> to prevent shaders re-match after restart, you can enable shader cache 
> in d3dx.ini, or with own d3dx overrides by `cache_shaders = 1` option

## Mod example of SlotFix usage

### Outlines
### Textures in censorship
### Battle glow