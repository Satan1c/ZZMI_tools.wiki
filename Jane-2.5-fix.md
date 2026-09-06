# Intro

> [!CAUTION]
> That way of fixing is not "easy" and require to have at least basic understanding on what is going on in `.ini` files and what `DrawIndexed` arguments are.

Source of issue that in 2.5 game version, Jane `Hair` component was splitted into `Hair` with just hair meshes and `Arms` with hands and few other accessories

Current page will explain process of Jane cope fix, proper fix is mod re-export.

## Used materials
- As example mods was taken Exce mod [jane doe regular zip](https://gamebanana.com/mods/download/550118#FileInfo_1344694)
- [hash updater](https://github.com/Satan1c/ZZMI_tools/releases/tag/2.4) with `PlayerCharacterData.json` data for [2.5](https://github.com/Satan1c/ZZMI_tools/releases/download/2.5/PlayerCharacterData.json) game version
- [Jane.remapper](https://github.com/Satan1c/ZZMI_tools/releases/tag/2.5)


# Step 1

### hashes and Blend usage
First of all, hashes should be up to date, just run hash updater as always, so it'll update hashes for `Hair` component.
After hash update, make sure Hair uses `Blend` hash instead of `Position`, if not conversion is simple

All sections like that:
```ini
[TextureOverrideJaneHairPosition]
hash = 33a09cfe
handling = skip
vb0 = ResourceJaneHairPosition
vb2 = ResourceJaneHairBlend
draw = 13372, 0
```
Should looks like that:
```ini
[TextureOverrideJaneHairBlend]
hash = e42171df
handling = skip
if DRAW_TYPE == 2 || DRAW_TYPE == 4
	vb1 = ResourceJaneHairTexcoord
	vb2 = ResourceJaneHairBlend
elif DRAW_TYPE == 1
	vb0 = ResourceJaneHairPosition
	vb2 = ResourceJaneHairBlend
	Draw = 13372, 0
endif
```

# Step 2

Since `Hair` now splitted into 2 separate components, and mod affects both then it should have both sections for `Hair` and `Arms`

## Duplicate all `Hair` related sections and rename as `Arms`
hashes can be obtained in [leotorrez](https://github.com/leotorrez/ZZ-Model-Importer-Assets/blob/main/PlayerCharacterData/Jane/hash.json) repo or in [mine](https://github.com/Satan1c/ZZ-Model-Importer-Assets/blob/main/PlayerCharacterData/Jane/hash.json)

### Blend
```ini
[TextureOverrideJaneHairBlend]
hash = e42171df
handling = skip
if DRAW_TYPE == 2 || DRAW_TYPE == 4
	vb1 = ResourceJaneHairTexcoord
	vb2 = ResourceJaneHairBlend
elif DRAW_TYPE == 1
	vb0 = ResourceJaneHairPosition
	vb2 = ResourceJaneHairBlend
	Draw = 13372, 0
endif

[TextureOverrideJaneArmsBlend]
hash = d06a9206
handling = skip
if DRAW_TYPE == 2 || DRAW_TYPE == 4
	vb1 = ResourceJaneHairTexcoord
	vb2 = ResourceJaneArmsBlend
elif DRAW_TYPE == 1
	vb0 = ResourceJaneHairPosition
	vb2 = ResourceJaneArmsBlend
	Draw = 13372, 0
endif
```

### Texcoord
```ini
[TextureOverrideJaneHairTexcoord]
hash = fa617c9a
vb1 = ResourceJaneHairTexcoord

[TextureOverrideJaneArmsTexcoord]
hash = 6d482e21
vb1 = ResourceJaneHairTexcoord
```

### Draw
```ini
[TextureOverrideJaneHairVertexLimitRaise]
hash = 74bc0b7f
override_vertex_count = 13372
override_byte_stride = 40

[TextureOverrideJaneArmsVertexLimitRaise]
hash = 2b5dc947
override_vertex_count = 13372
override_byte_stride = 40
```

### Resources
Blend file should be duplicated too, to match file name in `Resource` sections
```ini
[ResourceJaneHairBlend]
type = Buffer
stride = 32
filename = JaneHairBlend.buf

[ResourceJaneArmsBlend]
type = Buffer
stride = 32
filename = JaneArmsBlend.buf
```

# Step 3

Get `Jane remapper` .cs or .exe version, and run it in same folder as Jane mod ini, so it'll remap Blend .buf files, to look properly in game

## IB sections

First I remove HairIB section and change HairA and HairB sections, to avoid possible issues and better readability

<details>
<summary>HairA and HairB sections</summary>

```ini
[TextureOverrideJaneHairA]
hash = 9268a5af
match_first_index = 0
match_index_count = 16986
handling = skip
ib = ResourceJaneHairAIB
Resource\ZZMI\Diffuse = ref ResourceJaneHairADiffuse
Resource\ZZMI\NormalMap = ref ResourceJaneHairANormalMap
Resource\ZZMI\LightMap = ref ResourceJaneHairALightMap
Resource\ZZMI\MaterialMap = ref ResourceJaneHairAMaterialMap
run = CommandList\ZZMI\SetTextures

; JaneHairA
	; Hair
	DrawIndexed = 12294, 0, 0
	; Hair.Long
	if $swapvars == 0 || $swapvars == 1
		DrawIndexed = 4638, 12294, 0
	endif

	; HandCover
	DrawIndexed = 564, 16932, 0
	; HandPart
	DrawIndexed = 432, 17496, 0
	; Hands
	if $swapvarupper == 3 || $swapvarupper == 4  
		DrawIndexed = 9768, 17928, 0
	endif
	; Jacket2
	if $swapvarupper != 3 && $swapvarupper != 4
		DrawIndexed = 15687, 27696, 0
	endif
	; Tie
	if $swapvarupper != 3 && $swapvarupper != 4 && $detail == 0
		DrawIndexed = 354, 43383, 0
	endif

[TextureOverrideJaneHairB]
hash = 9268a5af
match_first_index = 16986
match_index_count = 1572
handling = skip
ib = ResourceJaneHairBIB
Resource\ZZMI\Diffuse = ref ResourceJaneHairADiffuse
Resource\ZZMI\NormalMap = ref ResourceJaneHairANormalMap
Resource\ZZMI\LightMap = ref ResourceJaneHairALightMap
Resource\ZZMI\MaterialMap = ref ResourceJaneHairAMaterialMap
run = CommandList\ZZMI\SetTextures
DrawIndexed = 1626, 0, 0
```

</details>

### ready DrawIndexed calls

Since example mod has separated `DrawIndexed` calls, all I need is remove everything unrelated to `Hair`

<details>
<summary>HairA</summary>

```ini
[TextureOverrideJaneHairA]
hash = 9268a5af
match_first_index = 0
match_index_count = 16986
handling = skip
ib = ResourceJaneHairAIB
Resource\ZZMI\Diffuse = ref ResourceJaneHairADiffuse
Resource\ZZMI\NormalMap = ref ResourceJaneHairANormalMap
Resource\ZZMI\LightMap = ref ResourceJaneHairALightMap
Resource\ZZMI\MaterialMap = ref ResourceJaneHairAMaterialMap
run = CommandList\ZZMI\SetTextures

; JaneHairA
	; Hair
	DrawIndexed = 12294, 0, 0
	; Hair.Long
	if $swapvars == 0 || $swapvars == 1
		DrawIndexed = 4638, 12294, 0
	endif
```

</details>

And place them into separate section for `Arms`

<details>
<summary>ArmsA</summary>

```ini
[TextureOverrideJaneArmsA]
hash = 294a319a
match_first_index = 0
match_index_count = 16848
handling = skip
ib = ResourceJaneHairAIB
Resource\ZZMI\Diffuse = ref ResourceJaneHairADiffuse
Resource\ZZMI\NormalMap = ref ResourceJaneHairANormalMap
Resource\ZZMI\LightMap = ref ResourceJaneHairALightMap
Resource\ZZMI\MaterialMap = ref ResourceJaneHairAMaterialMap
run = CommandList\ZZMI\SetTextures

; JaneHairA
	; HandCover
	DrawIndexed = 564, 16932, 0
	; HandPart
	DrawIndexed = 432, 17496, 0
	; Hands
	if $swapvarupper == 3 || $swapvarupper == 4  
		DrawIndexed = 9768, 17928, 0
	endif
	; Jacket2
	if $swapvarupper != 3 && $swapvarupper != 4
		DrawIndexed = 15687, 27696, 0
	endif
	; Tie
	if $swapvarupper != 3 && $swapvarupper != 4 && $detail == 0
		DrawIndexed = 354, 43383, 0
	endif
```

</details>

### manual search of DrawIndexed calls

If mod don't have separated `DrawIndexed` calls, then you need to calculate it by yourself, there brief description on how to do that.

`DrawIndexed` = `index_count`, `first_index`, `vertex_offset`

In case of `auto` usage, `first_index` will be 0, and to get `index_count` divide "size" of .ib buffer by 4

<details>
<summary>Arguments description</summary>

`IB` - is "Index" "Buffer", buffer of indexes used to pick data from `VB`s, and represents a list/array of Int32 numbers.

Used to draw polys, aka tris, made from drawing of 3 indexes, that's why `index_count` & `first_index` values should be multiples of 3

- `index_count` - amount of indexes to draw
- `first_index` - aka index offet, represents index of first index to start draw from
- `vertex_offset` - similar to `first_index` but for vertexes, no matter there so it'll always be 0

</details>

For faster guessing I advice to use [binary search](https://en.wikipedia.org/wiki/Binary_search), where lower bound will be `first_index` and upper bound will be `index_count` divided by 3.

As an example of how to find 2 Hair draw calls from mod

1. Start from base count: `DrawIndexed = 43737, 0, 0` -> `DrawIndexed = 14579 * 3, 0, 0`
2. To find just Hair count
   1. `14579 / 2   = 7289`
   2. ` 7289 / 2   = 3644`
   3. ` 3644 * 1.5 = 5466`, then after micro adjustments by looking at ingame result it'll be `DrawIndexed = 5644 * 3, 0, 0` 
3. Hair base
   1. `5644 / 2    = 2822`
   2. `2822 * 1.5  = 4233`, then after micro adjustments again it'll be `DrawIndexed = 4098 * 3, 0, 0`
4. Long toggle
   1. since we know that to draw base hair we need 4098 polys, we use that as first index `DrawIndexed = , 4098 * 3, 0`
   2. there only 2 toggles, so to get index_count we simply `5644 - 4098 = 1546`, so `DrawIndexed = 1546 * 3, 4098 * 3, 0`

as result it'll be 2 calls
1. `DrawIndexed = 4098 * 3, 0, 0` -> `DrawIndexed = 12294, 0, 0`
2. `DrawIndexed = 1546 * 3, 4098 * 3, 0` -> `DrawIndexed = 4638, 12294, 0`