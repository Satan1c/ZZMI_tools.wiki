# SlotFix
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

> [!TIP]
> if mod don't have NormalMp, or don't have adapted NormalMap, you can use ZZMI included one, `Flat NormalMap - `Resource\ZZMIv1\FlatNormapMap``

## Mod example of SlotFix usage
Ususally textures replaced by hashes, that prevents any weird behaviours, but sometimes you can find mods with `ps-t3`-`6` slots.

Slots provide easy texture replacement, and removes first-load issue, when modded textures won't appear immediately, but breaks a lot more things, and may add constant stutters.

SlotFix brings slots replacement, but without slots issues, as if you were using hashes

Before
```ini
[TextureOverride Soldier0 HairA]
hash = 217ec790
match_first_index = 0
ib = ResourceSoldier0HairAIB

ps-t3 = Resource.BodyA.Diffuse
ps-t4 = Resource.BodyA.NormalMap
ps-t5 = Resource.BodyA.LightMap
ps-t6 = Resource.BodyA.MaterialMap
ps-t9 = Resource.BodyA.GlowMap
; ps-t9 = null

; Soldier0HairA
	; BackBottom
	drawindexed = . . .
```

After
```ini
[TextureOverride Soldier0 HairA]
hash = 217ec790
match_first_index = 0
ib = ResourceSoldier0HairAIB

Resource\ZZMI\Diffuse = ref Resource.BodyA.Diffuse
Resource\ZZMI\NormalMap = ref Resource.BodyA.NormalMap
Resource\ZZMI\LightMap = ref Resource.BodyA.LightMap
Resource\ZZMI\MaterialMap = ref Resource.BodyA.MaterialMap
Resource\ZZMI\GlowMap = ref Resource.BodyA.GlowMap
run = CommandList\ZZMI\SetTextures

; Soldier0HairA
	; BackBottom
	drawindexed = . . .
```

### Outlines
OG | Slots | SlotFix
![1](https://github.com/user-attachments/assets/bfa8d046-ed74-4819-8248-31b73ddd11e0)

ps-t3-6 slots, are used by 'Diffuse' shader, and as you can see textures are same fine, but 'Outline' shader using different slots order, so Diffuse texture in ps-t3 slot will breaks it.

### Textures in censorship
OG | Slots | SlotFix
![2](https://github.com/user-attachments/assets/84f7a5d4-47bb-459e-9677-e3fc9670b0b2)

ps-t3-6 slots, are used by 'Diffuse' shader, and as you can see textures are same fine, but 'Diffuse' shader in censorship using different slots order, so LightMap texture in ps-t5 slot, and MaterialMap in ps-t6, breaks it.

### Battle glow
Slots | `null`ed t9 | During swap
![3](https://github.com/user-attachments/assets/6e809011-bb5d-47a5-87bc-e298386c7c32)

By default 'Glow' shader expects to get glow texture is in t9 slot, so to hide wrongly aligned texture you can `null` it with `ps-t9 = null` to remove it completely, or place correctly aligned GloaMap, but only until you do swap since 'Glow' shader using different slots order in swap.
